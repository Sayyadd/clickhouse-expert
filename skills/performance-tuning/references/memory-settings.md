# Memory settings — server, session, overcommit, spill-to-disk

Contents:
1. Server-wide memory limits
2. Session/query memory limits
3. Query-complexity restrictions (full list) and overflow modes
4. Memory overcommit
5. Spill-to-disk and temporary data
6. MEMORY_LIMIT_EXCEEDED playbook
7. Low-memory host checklist (<16 GB)
8. Memory-debugging queries
9. Hardware memory sizing guidance

## 1. Server-wide memory limits

| Setting | Type | Default | Changeable w/o restart |
|---|---|---|---|
| `max_server_memory_usage` | UInt64 | `0` | Yes |
| `max_server_memory_usage_to_ram_ratio` | Double | `0.9` | No |

- `max_server_memory_usage`: "the maximum amount of memory the server is allowed to use, expressed in bytes." `0` permits all available memory, subject to the ratio restriction.
- `max_server_memory_usage_to_ram_ratio`: cap as a ratio of all available memory. Default `0.9` = up to 90% of total RAM. The ratio operates **twice**:
  1. At startup/reload it caps the server memory limit at that fraction of physical RAM.
  2. At runtime a background worker dynamically recalculates the limit as `(resident memory + system available memory) x ratio`, adapting as other processes consume resources.
- Setting the ratio to `0` disables both mechanisms. Actual consumption is restricted by whichever of the two limits is **lower**.

Related server settings (existence confirmed; consult `system.server_settings` for values): `merges_mutations_memory_usage_soft_limit`, `merges_mutations_memory_usage_to_ram_ratio`, `max_per_cpu_untracked_memory`, `min_allocation_size_to_throw_on_memory_limit`, the `memory_worker_*` family (incl. `memory_worker_period_ms`, `memory_worker_use_cgroup`, `memory_worker_dynamic_hard_limit`), `allow_use_jemalloc_memory`.

## 2. Session/query memory limits

| Setting | Type | Default | Description |
|---|---|---|---|
| `max_memory_usage` | UInt64 | `0` (unlimited) | "the maximum amount of RAM to use for running a query on a single server" |
| `max_memory_usage_for_user` | UInt64 | `0` (unlimited) | "the maximum amount of RAM to use for running a user's queries on a single server" |

```sql
SET max_memory_usage = 20000000000;
ALTER USER clickhouse_read SETTINGS max_memory_usage_for_user = 1000;
```

Notes (documented):
- Memory tracking is incomplete for `min`, `max`, `any`, `anyLast`, `argMin`, `argMax` with String or Array arguments.
- Cloud deployments adjust `max_memory_usage` based on replica RAM.
- Query memory consumption is visible via `SHOW PROCESSLIST` and logged at peak usage.
- Both settings work together with `max_server_memory_usage`.

## 3. Query-complexity restrictions and overflow modes

Semantics: restrictions primarily apply to SELECT queries; in distributed processing each server evaluates them independently; checks generally happen after data parts are fully processed, not per row; `0` = unrestricted for "maximum amount of something" settings.

Overflow modes: `throw` — exception (default); `break` — stop and return the partial result as if source data ran out; `any` (only `group_by_overflow_mode`) — continue aggregating existing keys, accept no new keys.

Most-used restriction settings (descriptions documented; defaults are version-dependent — read them from `system.settings`):

| Setting | Limits |
|---|---|
| `max_rows_to_read` / `max_bytes_to_read` | rows / uncompressed bytes read from tables per query |
| `max_rows_to_read_leaf` / `max_bytes_to_read_leaf` | reads on leaf nodes in distributed queries |
| `max_rows_to_group_by` + `group_by_overflow_mode` | unique aggregation keys |
| `max_bytes_before_external_group_by` / `max_bytes_ratio_before_external_group_by` | GROUP BY external-memory threshold |
| `max_rows_to_sort` / `max_bytes_to_sort` + `sort_overflow_mode` | pre-sort input size |
| `max_bytes_before_external_sort` / `max_bytes_ratio_before_external_sort` | ORDER BY external-memory threshold |
| `max_result_rows` / `max_result_bytes` + `result_overflow_mode` | result size |
| `max_execution_time` + `timeout_overflow_mode` | execution duration (seconds) |
| `min_execution_speed` / `max_execution_speed` (+ `_bytes`, `timeout_before_checking_execution_speed`) | rows-or-bytes/sec floor and ceiling |
| `max_columns_to_read`, `max_temporary_columns`, `max_temporary_non_const_columns` | column counts in flight |
| `max_subquery_depth`, `max_ast_depth`, `max_ast_elements` | query complexity |
| `max_rows_in_set` / `max_bytes_in_set` + `set_overflow_mode` | IN-subquery set size |
| `max_rows_in_distinct` / `max_bytes_in_distinct` + `distinct_overflow_mode` | DISTINCT hash table |
| `max_rows_in_join` / `max_bytes_in_join` + `join_overflow_mode` | join hash table |
| `max_rows_to_transfer` / `max_bytes_to_transfer` + `transfer_overflow_mode` | GLOBAL IN/JOIN temporary-table transfer |
| `max_partitions_per_insert_block` (+ `throw_on_max_partitions_per_insert_block`) | partitions touched per inserted block |
| `max_partitions_to_read` | partitions accessible in one query |
| `max_temporary_data_on_disk_size_for_query` / `_for_user` | disk space for temporary files |
| `max_sessions_for_user` | simultaneous sessions per authenticated user |

## 4. Memory overcommit (experimental)

Purpose: "allow to set more flexible memory limits for queries."

Mechanism:
1. "When memory limit is reached any query will wait some time during attempt to allocate new memory."
2. If the timeout (`memory_usage_overcommit_max_wait_microseconds`) expires without memory being freed, the query is terminated; otherwise it continues.

Victim selection:
- **User overcommit tracker** — the query with the highest overcommit ratio among that user's queries; ratio = allocated bytes / `memory_overcommit_ratio_denominator_for_user`.
- **Global overcommit tracker** — the most overcommitted query across all queries, using `memory_overcommit_ratio_denominator`.
- If the relevant denominator setting equals `0`, the query is **protected from termination**.

Defaults for the three settings are not documented on the fetched pages — verify:
```sql
SELECT name, value, default, description FROM system.settings
WHERE name LIKE 'memory_overcommit%' OR name LIKE 'memory_usage_overcommit%';
```

## 5. Spill-to-disk and temporary data

- `max_bytes_before_external_group_by` — "Enables or disables execution of GROUP BY clauses in external memory": aggregation spills to disk past the threshold.
- `max_bytes_before_external_sort` — sorting overflow to disk; particularly useful in distributed setups where the coordinating node receives sorted shard responses.
- Using external storage reduces performance but prevents query failures.

Temporary data location (server settings):

| Setting | Type | Default | Notes |
|---|---|---|---|
| `tmp_path` | String | `/var/lib/clickhouse/tmp/` | "path on the local filesystem to store temporary data for processing large queries." **Trailing slash required.** |
| `tmp_policy` | String | empty | storage policy for temporary data; policy must contain exactly one volume; `move_factor`, `keep_free_space_bytes`, `max_data_part_size_bytes` are ignored; files with `tmp` prefix removed at start. |

Only ONE temporary storage option can be active: `tmp_path`, `tmp_policy`, or `temporary_data_in_cache`. Server-level total cap: `max_temporary_data_on_disk_size`.

## 6. MEMORY_LIMIT_EXCEEDED playbook

Documented common causes: **large joins**, **aggregations on high-cardinality fields**, memory-intensive sorting.

1. Identify the offender: `system.processes` ordered by `peak_memory_usage DESC`; historical peaks in `system.query_log.memory_usage`.
2. For aggregation: set `max_bytes_before_external_group_by` (and the ratio variant) to spill.
3. For sorting: set `max_bytes_before_external_sort`.
4. For joins: choose a memory-bounded `join_algorithm` — `partial_merge` (lower memory, slower; sorts right table into blocks with a min-max index), `full_sorting_merge` (very large right side that does not fit in memory), or `auto` (since v20.3: adaptively switches from hash to partial_merge on memory-limit violation). "To minimize memory, users should thus place the smaller table on the right side."
5. Bound per user with `max_memory_usage_for_user`; per query with `max_memory_usage`.
6. Consider memory overcommit (section 4) instead of hard limits for mixed workloads.

## 7. Low-memory host checklist (<16 GB)

- Reduce mark cache to a 500 MB minimum.
- Lower query processing threads to 1.
- `max_block_size` to 8192 or lower (1024 practical).
- `max_download_threads = 1`.
- Disable `input_format_parallel_parsing` and `output_format_parallel_formatting`.
- Disable log tables: `asynchronous_metric_log`, `metric_log`, `text_log`, `trace_log`.

## 8. Memory-debugging queries

Documented inventory of where server memory goes:
1. Running queries: `SELECT * FROM system.processes ORDER BY peak_memory_usage DESC` (also `memory_usage`, `elapsed`).
2. Overall memory metrics: `system.asynchronous_metrics` filtered for memory/cache patterns (`MemoryResident`, `OSMemoryAvailable`, `TrackedMemory`, `jemalloc.*`).
3. Engine-resident tables: Memory, Set, Join engines hold data in RAM (`system.tables`).
4. Merges: sum `memory_usage` from `system.merges`.
5. Total memory of running queries: sum over `system.processes`.
6. Dictionaries: `system.dictionaries.bytes_allocated` (dictionaries store data uncompressed in memory).
7. Primary keys and index granularity: `system.parts` (`primary_key_bytes_in_memory`, `primary_key_bytes_in_memory_allocated`, `index_granularity_bytes_in_memory`).
8. Caches: `system.metrics` (`MarkCacheBytes`, `UncompressedCacheBytes`, `QueryCacheBytes`, `FilesystemCacheSize`).

## 9. Hardware memory sizing guidance

From the sizing guide: "The more memory you have, the faster your queries will run."
- Memory-to-storage ratios: low data volumes 1:1 (minimum 8 GB); high retention/volume 1:100 to 1:130; frequently accessed data 1:30 to 1:50.
- Memory-to-core ratios: general purpose 4 GB:1 core; data warehousing 8 GB:1 core; compute-optimized 2 GB:1 core.
- OSS tips: 32 GB+ recommended; up to ~200 GB compressed data — as much memory as the data volume; large data with interactive queries — 128 GB+ (significantly outperforms 64 GB even at ~50 TB per server).
- `max_bytes_before_external_group_by` / `max_bytes_before_external_sort` are the documented cost-sensitive alternative to buying RAM.
