---
name: performance-tuning
description: Server-side and workload-level ClickHouse performance tuning. Covers memory limits (max_memory_usage, max_server_memory_usage, memory overcommit, spill-to-disk with max_bytes_before_external_group_by/sort), background merge pools (background_pool_size), preventing too-many-parts errors, sizing the mark cache, uncompressed cache and query condition cache, concurrency limits (max_concurrent_queries, max_threads, thread pool), settings profiles and constraints, and OS/hardware tuning (CPU governor, transparent huge pages, filesystem, RAID). Use when tuning a ClickHouse server, hitting MEMORY_LIMIT_EXCEEDED or TOO_MANY_PARTS, sizing caches or thread pools, configuring settings profiles, or preparing Linux hosts for ClickHouse.
---

# ClickHouse Performance Tuning

Server- and workload-level tuning: set memory budgets that prevent OOM without starving queries, keep background merges ahead of inserts, size caches, cap concurrency, and deliver all of it safely through settings profiles and constraints. Every change should be verified against `system.settings` / `system.server_settings` / `system.merge_tree_settings` and measured via `system.metrics`, `system.events`, and `system.asynchronous_metrics`.

## Where a setting lives (decision guide)

| Level | Mechanism | Examples | Verify in |
|---|---|---|---|
| Server (config.xml / config.d/) | XML, some hot-reloadable | `max_server_memory_usage`, `background_pool_size`, `mark_cache_size`, `max_concurrent_queries` | `system.server_settings` (`changeable_without_restart`: No / IncreaseOnly / DecreaseOnly / Yes) |
| MergeTree table family | `<merge_tree>` server section or per-table `SETTINGS` | `parts_to_throw_insert`, `max_suspicious_broken_parts`, `storage_policy` | `system.merge_tree_settings` |
| User / profile | `CREATE SETTINGS PROFILE`, users.xml | `max_memory_usage_for_user`, `readonly` | `system.settings` (per session) |
| Session / query | `SET x = y` / `SETTINGS x = y` | `max_memory_usage`, `max_threads`, `max_bytes_before_external_group_by` | `system.settings` |

Precedence (highest → lowest): query-level `SETTINGS` → session `SET` → user/profile → global server defaults. A special `background` profile can override settings for background operations (merges, mutations).

Best practice: keep the default `config.xml` unmodified; put customization in `config.d/` (files are merged in alphabetical order; `replace="replace"` / `remove="remove"` attributes control node merging). ClickHouse monitors config files and reloads user and cluster settings dynamically; `SYSTEM RELOAD CONFIG` forces it. ClickHouse Cloud does not support XML configuration — use SQL.

Verification pattern for any setting whose default you are unsure of (many defaults are version-dependent):
```sql
SELECT name, value, default, description FROM system.settings WHERE name = 'max_bytes_before_external_group_by';
SELECT name, value, default, changeable_without_restart FROM system.server_settings WHERE name = 'uncompressed_cache_size';
SELECT * FROM system.merge_tree_settings WHERE name IN ('parts_to_throw_insert', 'max_parts_in_total');
```

## Memory tuning

Server-wide ceiling (config.xml):
- `max_server_memory_usage` (default `0`) — max bytes the server may use; `0` = all available memory, subject to the ratio below. Changeable without restart.
- `max_server_memory_usage_to_ram_ratio` (default `0.9`) — cap as a fraction of RAM. Operates twice: at startup/reload it caps the limit at that fraction of physical RAM, and at runtime a background worker recalculates the limit as `(resident memory + system available memory) x ratio`. Setting `0` disables both. The **lower** of the two limits wins. Requires restart to change.

Per-query / per-user (session settings, both default `0` = unlimited):
```sql
SET max_memory_usage = 10000000000;                       -- one query, one server
ALTER USER clickhouse_read SETTINGS max_memory_usage_for_user = 1000;  -- all of a user's queries
```
These work together with `max_server_memory_usage`. Caveat: memory tracking is incomplete for `min`, `max`, `any`, `anyLast`, `argMin`, `argMax` with String/Array arguments.

**Spill to disk** — the documented fix for `MEMORY_LIMIT_EXCEEDED` from large joins, high-cardinality aggregations, and big sorts:
- `max_bytes_before_external_group_by` — GROUP BY spills to external memory past the threshold.
- `max_bytes_before_external_sort` — ORDER BY spills; particularly useful on distributed coordinators receiving sorted shard responses.
- Ratio variants: `max_bytes_ratio_before_external_group_by` / `max_bytes_ratio_before_external_sort`.
- Defaults for these are version-dependent — check `system.settings` before relying on them.
- External processing reduces performance but prevents query failure. Temporary data goes to `tmp_path` (default `/var/lib/clickhouse/tmp/`, trailing slash required); only one of `tmp_path` / `tmp_policy` / `temporary_data_in_cache` may be active. Per-query/user disk caps: `max_temporary_data_on_disk_size_for_query` / `_for_user`.
- For joins specifically: pick a spilling `join_algorithm` (`grace_hash`, `partial_merge`, `full_sorting_merge`) and put the smaller table on the right — see the `clickhouse-expert:query-optimization` skill.

**Memory overcommit** (experimental) — flexible limits instead of hard kills: when the limit is hit, an allocating query waits up to `memory_usage_overcommit_max_wait_microseconds`; if memory is not freed, the most overcommitted query is terminated. Victim selection: user tracker ratio = allocated bytes / `memory_overcommit_ratio_denominator_for_user`; global tracker uses `memory_overcommit_ratio_denominator`. A query whose denominator setting is `0` is protected from termination. Defaults not documented — verify in `system.settings`.

Overflow behavior for all `max_*` complexity limits: `*_overflow_mode = throw` (default) or `break` (return partial result); `group_by_overflow_mode` also accepts `any` (keep aggregating existing keys only). `0` means unrestricted for "amount of something" settings. Full tables: `references/memory-settings.md`.

## Background pools and merge tuning

| Setting | Default | Governs | Runtime change |
|---|---|---|---|
| `background_pool_size` | `16` | MergeTree merges and mutations | see `system.server_settings` |
| `background_common_pool_size` | `8` | garbage collection / MergeTree housekeeping | restart required |
| `background_fetches_pool_size` | `16` | replication fetches | restart to reduce |
| `background_move_pool_size` | `8` | part moves between disks/volumes | restart to decrease |
| `background_distributed_schedule_pool_size` | `16` | distributed sends | increase-only |
| `background_buffer_flush_schedule_pool_size` | `16` | Buffer table flushes | increase-only |
| `background_message_broker_schedule_pool_size` | `16` | Kafka/etc. streaming | increase-only |
| `background_schedule_pool_size` | (see `system.server_settings`) | periodic tasks | — |

Documented warning on `background_pool_size`: "Smaller pool size utilizes less CPU and disk resources, but background processes advance slower which might eventually impact query performance." If merges fall behind inserts (rising part counts), this pool — and disk throughput — is where to look.

`merge_workload` (default `default`) tags all background merges for workload scheduling; overridable per table. Server-level MergeTree overrides go in the `<merge_tree>` section of config.xml. Merge safety: ClickHouse normally refuses to merge parts beyond ~150 GB (`max_bytes_to_merge_at_max_space_in_pool`). **Never run `OPTIMIZE TABLE ... FINAL` routinely** — it bypasses that limit, decompresses/recompresses everything, and can produce giant unmergeable parts and OOM. Rely on automatic background merges.

Monitor: `system.merges` (running merges: `progress`, `memory_usage`, `is_mutation`), `system.part_log` (event types `NewPart`, `MergeParts`, `MutatePart`, ...), `BackgroundMergesAndMutationsPoolTask` in `system.metrics`.

## Too-many-parts prevention

`TOO_MANY_PARTS` ("Merges are processing significantly slower than inserts") is thrown when an INSERT would exceed the active-part limits: `parts_to_throw_insert` (active parts per partition) or `max_parts_in_total` (table-wide). Their defaults are not stated in the fetched docs — verify:
```sql
SELECT * FROM system.merge_tree_settings WHERE name IN ('parts_to_throw_insert', 'max_parts_in_total');
```

Documented root causes: frequent small synchronous inserts; a high-cardinality partitioning key; inserts spanning many partition values; resource constraints starving merges.

Remedies (documented):
- Batch inserts client-side: at least 1,000 rows, ideally 10,000-100,000 rows per INSERT, roughly one INSERT per second — or use server-side batching with `SETTINGS async_insert = 1, wait_for_async_insert = 1`. Details: the `clickhouse-expert:data-ingestion` skill.
- Use a low-cardinality partitioning key (fewer than 100-1,000 distinct values); never partition by user/request IDs. Parts are never merged across partitions. "Partitioning is primarily a data management technique and not a query optimization tool."

Early-warning metrics (`system.asynchronous_metrics`): `MaxPartCountForPartition` — "Values larger than 300 indicates misconfiguration, overload, or massive data loading"; `TotalPartsOfMergeTreeTables` — "Numbers larger than 10,000 will negatively affect server startup time". Also the `max_part_num_to_warn` server setting. Diagnosis query:
```sql
SELECT database, table, partition_id, count() AS active_parts,
       sum(rows) AS rows, formatReadableSize(sum(bytes_on_disk)) AS size_on_disk
FROM system.parts
WHERE active AND database = '<db>' AND table = '<table>'
GROUP BY database, table, partition_id
ORDER BY active_parts DESC;
```

## Caches

| Cache | Server setting | Documented default | Notes |
|---|---|---|---|
| Mark cache | `mark_cache_size` | `5368709120` (5 GiB), changeable at runtime | marks (index) of MergeTree tables. `mark_cache_policy` = `SLRU`, `mark_cache_size_ratio` = `0.5` (protected queue share), `mark_cache_prewarm_ratio` = `0.95`. On <16 GB hosts reduce to a 500 MB minimum. |
| Uncompressed cache | `uncompressed_cache_size` | default not confirmed in fetched docs — check `system.server_settings` | cache of uncompressed MergeTree blocks; used only when session setting `use_uncompressed_cache = 1` (default `0`). |
| Query cache | `query_cache` section | `max_size_in_bytes` 1 GiB, `max_entries` 1024, `max_entry_size_in_bytes` 1 MiB, `max_entry_size_in_rows` 30M | takes effect immediately; uses DRAM — shrink on memory-constrained hosts. Per-query opt-in via `use_query_cache`. |
| Query condition cache | `query_condition_cache_size` | 100 MB ("approximately 838 million entries or 6.8 trillion rows for a single column") | one bit per (filter condition, granule); opt-in per session/query via `use_query_condition_cache`; requires `enable_analyzer` (default since 24.3); not persisted across restarts. |

Other documented cache types: OS page cache, filesystem cache for object storage (`enable_filesystem_cache`, default true), userspace page cache, compiled expressions cache, and more. Clear any with `SYSTEM CLEAR <name> CACHE` (e.g. `SYSTEM CLEAR MARK CACHE`, `SYSTEM CLEAR QUERY CACHE`, `SYSTEM CLEAR FILESYSTEM CACHE`). Watch sizes via `system.metrics`: `MarkCacheBytes`, `UncompressedCacheBytes`, `QueryCacheBytes`, `FilesystemCacheSize`; hit/miss counters in `system.events` (`QueryCacheHits/Misses`, `QueryConditionCacheHits/Misses`). Query-cache semantics and per-query knobs: the `clickhouse-expert:query-optimization` skill.

## Concurrency limits

- `max_concurrent_queries`, `max_concurrent_insert_queries`, `max_concurrent_select_queries` — server settings, all default `0` = unlimited, changeable at runtime; changes do not affect in-flight queries. Related: `max_waiting_queries`, `concurrent_threads_soft_limit_num` / `_ratio_to_cores`.
- `max_threads` — per-query thread count; by default ClickHouse uses as many threads as CPU cores (shown as `auto(N)` in `system.settings`). `SET max_threads = 4` to bound a heavy query.
- Global thread pool (config.xml): `max_thread_pool_size` defaults to 10,000; `thread_pool_queue_size` should match it; `max_thread_pool_free_size` defaults to 1,000 idle threads kept warm.
```xml
<max_thread_pool_size>20000</max_thread_pool_size>
<thread_pool_queue_size>20000</thread_pool_queue_size>
<max_thread_pool_free_size>2000</max_thread_pool_free_size>
```
- `max_connections` server setting (reported default 4096 — confirm in `system.server_settings`); `keep_alive_timeout` default 30 s for HTTP.
- Overload protection: `min/max_os_cpu_wait_time_ratio_to_drop_connection` (server, runtime-changeable) reject new connections with probability linearly interpolated between the two thresholds; `min/max_os_cpu_wait_time_ratio_to_throw` do the same for queries; `os_cpu_busy_time_threshold` sets the minimum busy time before overload is considered.
- Per-user session cap: `max_sessions_for_user`. For time-window resource limits (queries/hour, read_bytes/day), use quotas — see the `clickhouse-expert:security-access` skill.

## Delivering tuning via settings profiles and constraints

```sql
CREATE SETTINGS PROFILE etl SETTINGS max_memory_usage = 20000000000, max_threads = 8;
CREATE USER ingester IDENTIFIED WITH sha256_hash BY '<hash>' SETTINGS PROFILE etl;
```
XML profiles (users.xml) still work for self-managed (not in Cloud); profile inheritance lists parent `profile` entries first; the most recently defined value wins. The `default` profile is always present; `background` overrides background operations.

Constraints stop users from undoing your tuning:
```xml
<profiles>
  <analyst>
    <constraints>
      <max_memory_usage>
        <min>1000000000</min>
        <max>20000000000</max>
      </max_memory_usage>
      <force_index_by_date>
        <readonly/>
      </force_index_by_date>
      <merge_tree_storage_policy>
        <const/>
      </merge_tree_storage_policy>
    </constraints>
  </analyst>
</profiles>
```
Constraint types: `min`/`max`, `disallowed` (repeatable), `readonly` (alias `const`), `changeable_in_readonly`. Violations throw error 452 ("Setting max_memory_usage should not be greater than ..."), and the setting remains unchanged. MergeTree settings are constrained with the `merge_tree_` prefix. `readonly = 1` profiles allow only reads; `readonly = 2` additionally allows `SET` and `CREATE TEMPORARY TABLE`.

## OS and hardware tuning (Linux, self-managed)

- **CPU**: `echo 'performance' | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`; watch thermal throttling with `dmesg` and `turbostat` under load.
- **RAM**: 32 GB or more recommended; for interactive queries over large data use 128 GB+ (128 GB significantly outperforms 64 GB even at ~50 TB/server). `echo 0 | sudo tee /proc/sys/vm/overcommit_memory`. **Disable swap** in production.
- **Transparent huge pages**: set to `madvise` — `echo 'madvise' | sudo tee /sys/kernel/mm/transparent_hugepage/enabled`; persist via `transparent_hugepage=madvise` in `GRUB_CMDLINE_LINUX_DEFAULT` + `update-grub`.
- **Storage**: prefer SSD; HDD fallback SATA 7200 RPM. RAID for HDD with 4+ disks: RAID-6 (preferred) or RAID-50 over RAID-5; RAID-10 with `far` layout; software RAID via `mdadm`; stripe cache `echo 4096 | sudo tee /sys/block/md2/md/stripe_cache_size` (formula `2 * num_devices * chunk_size_in_bytes / 4096`); 64 KB block/stripe size for most configurations. SSD: RAID-0 acceptable when replication provides safety; enable `fstrim`. Scheduler: `mq-deadline`/CFQ for HDD, `noop` for SSD; NCQ with a long queue.
- **Filesystem**: "Ext4 is the most reliable option" — mount with `noatime`; XFS works well too. No FAT-32/exFAT (no hard links); avoid compressed filesystems ("ClickHouse does compression on its own and better"), encrypted filesystems, and NFS.
- **Network**: at least 10 Gb if possible — 1 Gb is much worse for re-replicating tens of TB or distributed queries with large intermediate data.
- **Hypervisors**: `cpu_mode=host-passthrough` (OpenStack) / `<cpu mode='host-passthrough'/>` (libvirt) to avoid "Illegal instruction" crashes.
- **Low-memory hosts (<16 GB)**: mark cache to 500 MB minimum, query threads to 1, `max_block_size` 8192 or lower, `max_download_threads = 1`, disable `input_format_parallel_parsing` / `output_format_parallel_formatting`, disable log tables (`asynchronous_metric_log`, `metric_log`, `text_log`, `trace_log`).

## Measuring the effect

- `system.metrics` — instantaneous values (`MemoryTracking`, `Query`, `Merge`, `PartsActive`, `BackgroundMergesAndMutationsPoolTask`, cache byte counters, `TCPConnection`/`HTTPConnection`).
- `system.events` — cumulative counters since start (`Query`, `SelectQuery`, `InsertQuery`, cache hit/miss counters).
- `system.asynchronous_metrics` — periodic gauges (`MemoryResident`, `OSMemoryAvailable`, `LoadAverage1/5/15`, `TotalPartsOfMergeTreeTables`, `MaxPartCountForPartition`, `ReplicasMaxAbsoluteDelay`, `DiskAvailable_<name>`, `jemalloc.*`); history in `system.asynchronous_metric_log`.
- `system.query_log` — per-query `query_duration_ms`, `read_rows`, `memory_usage`, `ProfileEvents`, `Settings` (with `log_query_settings = 1`); per-query diagnosis belongs to the `clickhouse-expert:query-optimization` skill.
- Built-in dashboard at `$HOST:$PORT/dashboard` (QPS, CPU, active queries and merges, memory, parts). Prometheus scraping via the `<prometheus>` server section (`<port>9363</port>`, endpoint `/metrics`). `metric_log`/`query_metric_log`/`error_log` tables are disabled by default and must be enabled in config. Full monitoring stack: the `clickhouse-expert:operations-monitoring` skill.

Memory debugging queries (documented): `system.processes` ordered by `peak_memory_usage DESC`; `system.asynchronous_metrics` filtered for memory/cache patterns; Memory/Set/Join-engine tables via `system.tables`; merge memory summed from `system.merges`; dictionary memory from `system.dictionaries` (`bytes_allocated`); primary-key memory from `system.parts` (`primary_key_bytes_in_memory`).

## Common pitfalls

- Raising `max_server_memory_usage` alone while `max_server_memory_usage_to_ram_ratio` still caps at 90% of RAM — the lower limit wins.
- Shrinking `background_pool_size` to save CPU: merges fall behind, part counts climb, queries slow down, and inserts eventually throw `TOO_MANY_PARTS`.
- Routine `OPTIMIZE TABLE ... FINAL`: bypasses the ~150 GB merge safety limit; CPU/I/O-intensive; can create unmergeable parts. Use only for specialized cases (e.g. preparing data before freezing/export).
- High-cardinality partition keys — parts never merge across partitions; part proliferation is guaranteed.
- Quoting setting defaults from memory: many defaults are version-dependent; always confirm with `system.settings` / `system.server_settings` / `system.merge_tree_settings` (`default` column, and `changeable_without_restart` for server settings).
- Editing config.xml directly — may be overwritten on upgrade; use `config.d/`.
- Runtime changes to `max_concurrent_*` do not affect queries already running.
- `system.errors` counters may increment during successful queries — not a reliable alerting source without verification.
- `prefer_not_to_merge` on a storage-policy volume is documented as "harmful and leads to performance degradation".

## When to read the references

Read `references/memory-settings.md` for the full memory-settings tables (server + session), memory overcommit details, spill-to-disk and temporary-data configuration, the complete query-complexity settings list with overflow modes, and memory-debugging queries.
Read `references/merge-background-settings.md` for the background pool table with runtime-changeability, merge monitoring via system.merges/part_log, too-many-parts diagnosis and remedies, and cache/concurrency server settings with XML examples.

## Sources

- https://clickhouse.com/docs/operations/server-configuration-parameters/settings
- https://clickhouse.com/docs/reference/settings/server-settings/settings/max-server-memory-usage
- https://clickhouse.com/docs/reference/settings/server-settings/settings/background
- https://clickhouse.com/docs/reference/settings/server-settings/settings/max-concurrent
- https://clickhouse.com/docs/reference/settings/server-settings/settings/mark-cache
- https://clickhouse.com/docs/reference/settings/server-settings/settings/tmp
- https://clickhouse.com/docs/reference/settings/server-settings/settings/merge
- https://clickhouse.com/docs/reference/settings/session-settings/max-memory-usage
- https://clickhouse.com/docs/concepts/features/configuration/settings/query-complexity
- https://clickhouse.com/docs/concepts/features/configuration/settings/memory-overcommit
- https://clickhouse.com/docs/concepts/features/configuration/settings/settings-profiles.md
- https://clickhouse.com/docs/concepts/features/configuration/settings/constraints-on-settings
- https://clickhouse.com/docs/concepts/features/configuration/settings/permissions-for-queries
- https://clickhouse.com/docs/concepts/features/configuration/server-config/configuration-files.md
- https://clickhouse.com/docs/knowledgebase/memory-limit-exceeded-for-query
- https://clickhouse.com/docs/knowledgebase/exception-too-many-parts
- https://clickhouse.com/docs/knowledgebase/how-to-increase-thread-pool-size
- https://clickhouse.com/docs/concepts/features/configuration/settings/server-overload
- https://clickhouse.com/docs/operations/query-cache
- https://clickhouse.com/docs/operations/query-condition-cache
- https://clickhouse.com/docs/concepts/features/performance/caches/caches
- https://clickhouse.com/docs/concepts/features/performance/troubleshoot/debugging-memory-issues.md
- https://clickhouse.com/docs/best-practices/avoid-optimize-final
- https://clickhouse.com/docs/concepts/best-practices/partitioning-keys
- https://clickhouse.com/docs/operations/monitoring
- https://clickhouse.com/docs/interfaces/prometheus
- https://clickhouse.com/docs/operations/system-tables/metrics
- https://clickhouse.com/docs/operations/system-tables/events
- https://clickhouse.com/docs/operations/system-tables/asynchronous_metrics
- https://clickhouse.com/docs/operations/system-tables/merges
- https://clickhouse.com/docs/operations/system-tables/parts
- https://clickhouse.com/docs/operations/system-tables/part_log
- https://clickhouse.com/docs/operations/system-tables/server_settings
- https://clickhouse.com/docs/operations/system-tables/settings
- https://clickhouse.com/docs/sql-reference/statements/system
- https://clickhouse.com/docs/guides/oss/best-practices/tips
- https://clickhouse.com/docs/guides/oss/best-practices/sizing-and-hardware-recommendations.md
