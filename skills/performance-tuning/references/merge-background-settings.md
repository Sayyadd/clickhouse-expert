# Background pools, merge tuning, parts management, caches, concurrency

Contents:
1. Background thread pools (full table)
2. Merge tuning and the merge_tree server section
3. OPTIMIZE FINAL — why to avoid it
4. Too-many-parts: causes, limits, remedies, diagnostics
5. Monitoring merges and parts
6. Cache server settings
7. Concurrency and thread-pool server settings
8. Bandwidth throttling and guardrail settings
9. Useful SYSTEM statements

## 1. Background thread pools

| Setting | Type | Default | Governs | Runtime change |
|---|---|---|---|---|
| `background_pool_size` | UInt64 | `16` | MergeTree merges and mutations | see `system.server_settings` |
| `background_common_pool_size` | UInt64 | `8` | garbage collection and MergeTree housekeeping | cannot change without restart |
| `background_buffer_flush_schedule_pool_size` | UInt64 | `16` | Buffer flushes | increase-only at runtime |
| `background_distributed_schedule_pool_size` | UInt64 | `16` | distributed sends | increase-only at runtime |
| `background_fetches_pool_size` | UInt64 | `16` | replication fetches | restart required to reduce |
| `background_move_pool_size` | UInt64 | `8` | part movement between disks/volumes | restart required to decrease |
| `background_message_broker_schedule_pool_size` | UInt64 | `16` | message-broker (Kafka etc.) scheduling | increase-only |
| `background_streaming_schedule_pool_size` | UInt64 | `16` | streaming tasks | increasable without restart |

Configuration form: `<background_pool_size>16</background_pool_size>` in config.xml (prefer config.d/).

Documented warning: "Smaller pool size utilizes less CPU and disk resources, but background processes advance slower which might eventually impact query performance."

Related settings on the index (values via `system.server_settings`): `background_merges_mutations_concurrency_ratio`, `background_merges_mutations_scheduling_policy`, `background_schedule_pool_size`, `background_schedule_pool_max_parallel_tasks_per_type_ratio`.

Check runtime changeability for any of them:
```sql
SELECT name, value, default, changeable_without_restart
FROM system.server_settings
WHERE name LIKE 'background%';
-- changeable_without_restart: No (0), IncreaseOnly (1), DecreaseOnly (2), Yes (3)
```

## 2. Merge tuning and the merge_tree server section

Server-level overrides for all MergeTree tables (options from `MergeTreeSettings.h`):
```xml
<merge_tree>
    <max_suspicious_broken_parts>5</max_suspicious_broken_parts>
</merge_tree>
```

`merge_workload` — String, default `default`, changeable without restart: "Specified value is used as `workload` setting value for all background merges. Can be overridden by a merge tree setting."

Merge size safety: ClickHouse normally prevents merging parts exceeding **~150 GB**, controlled by `max_bytes_to_merge_at_max_space_in_pool` (a MergeTree setting — read the current value from `system.merge_tree_settings`).

Storage-policy note: `prefer_not_to_merge` on a volume disables merging there and is documented as "harmful and leads to performance degradation" — do not use it as a tuning lever.

## 3. OPTIMIZE FINAL — why to avoid it

`OPTIMIZE TABLE <table> FINAL` triggers a complete merge of all active parts into one: decompress all parts → merge → recompress → write. Documented consequences:
- CPU- and I/O-intensive; can strain systems significantly with large datasets.
- **Bypasses the ~150 GB safety limit** — may attempt to merge multiple 150 GB parts simultaneously.
- Cascading effects: massive parts that are difficult to merge further, extended merge times, memory pressure and OOM, accumulating duplicates in ReplacingMergeTree, degraded query performance.
- Recommended: rely on automatic background merges (incremental, threshold-respecting, resource-aware). Manual optimization only for specialized scenarios such as preparing data before table freezing or export.
- Distinct from the `FINAL` keyword in SELECT, which "is often necessary and generally acceptable when filtering on primary key columns."

## 4. Too-many-parts: causes, limits, remedies, diagnostics

Error: `TOO_MANY_PARTS`, message includes "Merges are processing significantly slower than inserts". Thrown when an INSERT would surpass limits on **active** parts.

Governing MergeTree settings:
- `parts_to_throw_insert` — limits active parts **per partition**.
- `max_parts_in_total` — limits total table-wide active parts.
- Defaults are not stated in the fetched docs (a common claim of 300 for `parts_to_throw_insert` is unverified) — read them:
```sql
SELECT * FROM system.merge_tree_settings
WHERE name IN ('parts_to_throw_insert', 'max_parts_in_total');
```

Documented root causes:
1. Frequent, small synchronous inserts.
2. A high-cardinality partitioning key.
3. Inserts that contain rows for many partition values.
4. Resource constraints preventing background merges from keeping pace.

Documented remedies:
- Batch client-side: "at least 1,000 rows and ideally 10,000-100,000 rows" per insert, roughly one INSERT per second.
- Or server-side batching:
```sql
INSERT INTO <table_name>
SETTINGS async_insert = 1, wait_for_async_insert = 1
VALUES (...);
```
- "Use a low-cardinality partitioning key and avoid partitioning by values such as user or request identifiers." Optimal: fewer than 100-1,000 distinct partition values. Parts are never merged across partitions. "Partitioning is primarily a data management technique and not a query optimization tool."
- Ensure merge capacity: `background_pool_size` and disk throughput (section 1).

Diagnostics:
```sql
-- parts per partition (which partition is hot?)
SELECT database, table, partition_id, count() AS active_parts,
       sum(rows) AS rows, formatReadableSize(sum(bytes_on_disk)) AS size_on_disk
FROM system.parts
WHERE active AND database = '<database_name>' AND table = '<table_name>'
GROUP BY database, table, partition_id
ORDER BY active_parts DESC;

-- table-wide totals
SELECT database, table, count() AS active_parts,
       sum(rows) AS rows, formatReadableSize(sum(bytes_on_disk)) AS size_on_disk
FROM system.parts
WHERE active AND database = '<database_name>' AND table = '<table_name>'
GROUP BY database, table;
```
Also monitor `system.merges` and server logs during load.

Early warning: server setting `max_part_num_to_warn`; asynchronous metrics `MaxPartCountForPartition` ("Values larger than 300 indicates misconfiguration, overload, or massive data loading") and `TotalPartsOfMergeTreeTables` ("Numbers larger than 10,000 will negatively affect server startup time").

For insert batching strategy and async inserts in depth, use the `clickhouse-expert:data-ingestion` skill.

## 5. Monitoring merges and parts

- `system.merges` — merges/mutations in progress: `elapsed`, `progress` (0..1), `num_parts`, `is_mutation`, `total_size_bytes_compressed`, `rows_read`/`rows_written`, `memory_usage`, `merge_type`, `merge_algorithm`. Node-local in Cloud — use `clusterAllReplicas`.
- `system.part_log` — one row per part event; `event_type`: `NewPart`, `MergePartsStart`, `MergeParts`, `DownloadPart`, `RemovePart`, `MutatePartStart`, `MutatePart`, `MovePart`; includes `duration_ms`, `rows`, `size_in_bytes`, `merged_from`, `peak_memory_usage`, `error`/`exception`. Created only when the `part_log` server section is configured.
- `system.parts` — one row per part: `active`, `part_type` (`Wide`/`Compact`), `rows`, `bytes_on_disk`, `data_compressed_bytes`/`data_uncompressed_bytes`, `level` (0 = created by insert), `disk_name`, `path`, `projections`.
- `system.mutations` — mutation progress: `parts_to_do`, `is_done`, `latest_fail_reason`, `parts_postpone_reasons`.
- `system.metrics` — `Merge`, `PartMutation`, `PartsActive`, `BackgroundMergesAndMutationsPoolTask`.

## 6. Cache server settings

| Setting | Type | Default | Changeable w/o restart |
|---|---|---|---|
| `mark_cache_size` | UInt64 | `5368709120` (5 GiB) | Yes (only this one in the group) |
| `mark_cache_policy` | String | `SLRU` | No |
| `mark_cache_size_ratio` | Double | `0.5` | No |
| `mark_cache_prewarm_ratio` | Double | `0.95` | No |
| `uncompressed_cache_size` | UInt64 | 0 (disabled) | used only when `use_uncompressed_cache = 1` |

- `mark_cache_size`: "Maximum size of cache for marks (index of MergeTree family of tables)."
- `mark_cache_size_ratio`: "The size of the protected queue (in case of SLRU policy) in the mark cache relative to the cache's total size."
- Uncompressed cache is used only when the session setting `use_uncompressed_cache = 1` (default `0`).
- Query cache server section: `max_size_in_bytes` 1 GiB (0 disables), `max_entries` 1024, `max_entry_size_in_bytes` 1 MiB, `max_entry_size_in_rows` 30M — take effect immediately; data uses DRAM.
- Query condition cache: `query_condition_cache_size` server setting, default 100 MB.
- Other documented cache setting families (values via `system.server_settings`): `index_mark_cache_*`, `index_uncompressed_cache_*`, `primary_index_cache_*`, `page_cache_*` (incl. `page_cache_max_size`, `page_cache_free_memory_ratio`), `compiled_expression_cache_size`.

Clearing: `SYSTEM CLEAR MARK CACHE`, `SYSTEM CLEAR UNCOMPRESSED CACHE`, `SYSTEM CLEAR QUERY CACHE [TAG '<tag>']`, `SYSTEM CLEAR QUERY CONDITION CACHE`, `SYSTEM CLEAR FILESYSTEM CACHE`, `SYSTEM CLEAR COMPILED EXPRESSION CACHE`, `SYSTEM CLEAR PRIMARY INDEX CACHE`, `SYSTEM CLEAR PAGE CACHE`, `SYSTEM CLEAR DNS CACHE`.

## 7. Concurrency and thread-pool server settings

| Setting | Type | Default | Changeable w/o restart |
|---|---|---|---|
| `max_concurrent_queries` | UInt64 | `0` (unlimited) | Yes |
| `max_concurrent_insert_queries` | UInt64 | `0` (unlimited) | Yes |
| `max_concurrent_select_queries` | UInt64 | `0` (unlimited) | Yes |
| `max_connections` | — | `4096` (reported on legacy index — confirm) | — |
| `keep_alive_timeout` | Seconds | `30` | No |

- Runtime modifications do not affect already-running queries. INSERT and SELECT limits interact with the overall limit. Related: `max_waiting_queries`, `concurrent_threads_soft_limit_num`, `concurrent_threads_soft_limit_ratio_to_cores`.
- Global thread pool (KB article): `max_thread_pool_size` "defaults to 10,000"; `thread_pool_queue_size` — max jobs schedulable on the pool, recommended to match `max_thread_pool_size`; `max_thread_pool_free_size` — "The default is 1,000 ... never ... more than 1,000 idle threads."
```xml
<max_thread_pool_size>20000</max_thread_pool_size>
<thread_pool_queue_size>20000</thread_pool_queue_size>
<max_thread_pool_free_size>2000</max_thread_pool_free_size>
```
- Overload protection: server `min_os_cpu_wait_time_ratio_to_drop_connection` / `max_os_cpu_wait_time_ratio_to_drop_connection` (changeable without restart) — connection attempts are rejected with probability linearly interpolated between the thresholds; query-level `min/max_os_cpu_wait_time_ratio_to_throw`; `os_cpu_busy_time_threshold` — minimum CPU busy time before overload is considered nonzero. Threshold breaches can be logged to `system.warnings`.

## 8. Bandwidth throttling and guardrail settings

Server-wide throttlers (values via `system.server_settings`): `max_merges_bandwidth_for_server`, `max_mutations_bandwidth_for_server`, `max_local_read_bandwidth_for_server`, `max_local_write_bandwidth_for_server`, `max_remote_read_network_bandwidth_for_server`, `max_remote_write_network_bandwidth_for_server`, `max_replicated_fetches_network_bandwidth_for_server`, `max_replicated_sends_network_bandwidth_for_server`, `max_backup_bandwidth_for_server`.

Guardrails: `max_part_num_to_warn`, `max_table_num_to_warn/throw`, `max_database_num_to_warn/throw`, `max_pending_mutations_to_warn`, `max_partition_size_to_drop`, `max_table_size_to_drop`, `max_materialized_views_count_for_table`.

## 9. Useful SYSTEM statements

```sql
SYSTEM RELOAD CONFIG [ON CLUSTER cluster_name];       -- re-read configuration
SYSTEM STOP MERGES [db.table | ON VOLUME v];          -- pause merges (maintenance windows)
SYSTEM START MERGES [db.table];
SYSTEM STOP TTL MERGES [db.table];
SYSTEM START TTL MERGES [db.table];
SYSTEM STOP MOVES [db.table];
SYSTEM WAIT LOADING PARTS db.table;
SYSTEM FLUSH LOGS;                                    -- force system log tables to flush
```
