# Distributed Engine and Distributed-Query Settings

Contents:
1. Distributed CREATE syntax and parameters
2. Per-table SETTINGS of the Distributed engine
3. INSERT behavior (async path, monitoring, SYSTEM commands)
4. Session/query-level distributed settings (defaults)
5. load_balancing values
6. GLOBAL IN / GLOBAL JOIN
7. Parallel replicas settings and limitations
8. Distributed DDL settings and output modes
9. cluster()/clusterAllReplicas() table functions
10. Replication/dedup MergeTree settings

## 1. Distributed CREATE syntax and parameters

```sql
CREATE TABLE [IF NOT EXISTS] [db.]table_name [ON CLUSTER cluster]
(
    name1 [type1] [DEFAULT|MATERIALIZED|ALIAS expr1],
    ...
) ENGINE = Distributed(cluster, database, table[, sharding_key[, policy_name]])
[SETTINGS name=value, ...]

-- or copy a schema:
CREATE TABLE [db.]table_name [ON CLUSTER cluster] AS [db2.]name2
ENGINE = Distributed(cluster, database, table[, sharding_key[, policy_name]])
```

| Parameter | Description |
|---|---|
| `cluster` | Cluster name from server configuration |
| `database` | Remote database name |
| `table` | Remote table name |
| `sharding_key` | Optional; required for INSERTs (unless `insert_distributed_one_random_shard` — type/default not confirmed in docs) and for `optimize_skip_unused_shards` |
| `policy_name` | Optional; storage policy for temporary background-send files |

Virtual column `_shard_num` (UInt32) contains `shard_num` from `system.clusters`; related
functions `shardNum()`, `shardCount()`.

## 2. Per-table SETTINGS of the Distributed engine

| Setting | Purpose | Default |
|---|---|---|
| `fsync_after_insert` | fsync file data after background insert (initiator node) | `false` |
| `fsync_directories` | fsync directories after background insert ops | `false` |
| `skip_unavailable_shards` | Silently skip unreachable shards | `false` |
| `skip_unavailable_shards_mode` | `unavailable`, `unavailable_or_table_missing`, `unavailable_or_exception_before_processing` | `unavailable_or_table_missing` |
| `bytes_to_throw_insert` | Throw if pending compressed bytes exceed (0 = off); checked before delay | `0` |
| `bytes_to_delay_insert` | Delay the query if pending bytes exceed (0 = off) | `0` |
| `max_delay_to_insert` | Max insert delay (seconds) with many pending bytes | `60` |
| `background_insert_batch` | Batch background inserts | `0` |
| `background_insert_split_batch_on_failure` | Split a batch on failure | `0` |
| `background_insert_sleep_time_ms` | Sleep between background sends | `0` |
| `background_insert_max_sleep_time_ms` | Max sleep interval | `0` |
| `flush_on_detach` | Flush to remote nodes on DETACH/DROP/shutdown | `true` |

Notes: the `fsync_*` durability settings apply only to background inserts and can significantly
impact performance; they affect data on the initiator, not the underlying MergeTree tables. The
per-table `background_insert_*` defaults of 0 vs the session-level
`distributed_background_insert_*` defaults (100/30000 ms) are not explicitly reconciled in docs —
treat per-table 0 as "use the session/server value" only after verifying on your version.

## 3. INSERT behavior

Two paths: (1) insert directly into per-shard local tables — "maximum flexibility and optimal
performance"; (2) insert into the Distributed table — requires `sharding_key` (unless one shard),
rows route by `hash % total_weight`, and data is written to the initiator's local filesystem
first, then sent in background (`background_distributed_schedule_pool_size` threads; check
`/var/lib/clickhouse/data/database/table/` for unsent files).

```sql
SYSTEM STOP DISTRIBUTED SENDS [db.]dist_table [ON CLUSTER cluster];
SYSTEM START DISTRIBUTED SENDS [db.]dist_table [ON CLUSTER cluster];
SYSTEM FLUSH DISTRIBUTED [db.]dist_table [ON CLUSTER cluster];  -- force synchronous delivery
```

Monitor `system.distribution_queue`: `database`, `table`, `data_path`, `is_blocked`,
`error_count`, `data_files`, `data_compressed_bytes`, `broken_data_files`,
`broken_data_compressed_bytes`, `last_exception`, `last_exception_time`.

## 4. Session/query-level distributed settings (defaults as documented)

| Setting | Default | Notes |
|---|---|---|
| `distributed_foreground_insert` (alias `insert_distributed_sync`) | `0` (Cloud `1`) | Synchronous insert into Distributed: completes only after data reaches all shards |
| `distributed_background_insert_batch` | `0` | Batch background sends |
| `distributed_background_insert_sleep_time_ms` | `100` | |
| `distributed_background_insert_max_sleep_time_ms` | `30000` | |
| `distributed_background_insert_split_batch_on_failure` | `0` | |
| `distributed_product_mode` | `deny` | Distributed subquery behavior: `deny`/`local`/`global`/`allow` |
| `distributed_group_by_no_merge` | `0` | 1 = skip merging shard aggregation states; 2 = also apply ORDER BY/LIMIT on initiator |
| `distributed_push_down_limit` | `1` | Apply LIMIT on each shard separately |
| `distributed_aggregation_memory_efficient` | `1` | Memory-saving distributed aggregation |
| `distributed_connections_pool_size` | `1024` | Max connections for ALL queries to one Distributed table |
| `max_distributed_connections` | `1024` | Max connections for a SINGLE query |
| `max_distributed_depth` | `5` | Recursive Distributed depth limit (0 = unlimited) |
| `distributed_insert_skip_read_only_replicas` | `0` | Skip read-only replicas for Distributed INSERT |
| `prefer_localhost_replica` | `1` | Prefer the local replica on the initiator |
| `prefer_global_in_and_join` | `0` | Rewrite IN/JOIN to GLOBAL IN/GLOBAL JOIN |
| `skip_unavailable_shards` | `0` | 1 = partial results, 0 = throw |
| `optimize_skip_unused_shards` | `0` | Prune shards from WHERE/PREWHERE on sharding key; wrong results if data isn't distributed by that key |
| `optimize_skip_unused_shards_limit` | `1000` | Max sharding-key values before disabling |
| `optimize_skip_unused_shards_nesting` | `0` | 0 = all levels, 1 = first, 2 = up to second |
| `optimize_skip_unused_shards_rewrite_in` | `1` | Rewrite IN to exclude non-shard values |
| `optimize_distributed_group_by_sharding_key` | `1` | Avoid initiator-side aggregation for GROUP BY sharding_key |
| `use_hedged_requests` | `1` (Cloud `0`) | Open extra replica connections when slow (`hedged_connection_timeout`, `receive_data_timeout`) |
| `use_compact_format_in_distributed_parts_names` | `1` | Directory naming for pending blocks |
| `parallel_distributed_insert_select` | `2` | 0 off; 1 SELECT per shard; 2 SELECT+INSERT per shard. Since v25.4 also parallelizes across replicas with `enable_parallel_replicas = 1` |
| `max_replica_delay_for_distributed_queries` | `300` | Exclude replicas lagging >= this many seconds (1 = no lagging replica, 0 = skip checks) |
| `fallback_to_stale_replicas_for_distributed_queries` | — | Companion setting; default not confirmed in docs — verify with `SELECT value, description FROM system.settings WHERE name = 'fallback_to_stale_replicas_for_distributed_queries'` |

## 5. load_balancing values

`load_balancing` — type `LoadBalancing`, default `random`. Determines replica selection for
distributed queries (one replica per shard):

1. `random` — fewest errors; ties broken randomly.
2. `nearest_hostname` — fewest errors (exponentially smoothed), then hostname similarity by
   differing characters in matching positions.
3. `hostname_levenshtein_distance` — like nearest_hostname with Levenshtein distance.
4. `hostname_longest_common_prefix` — longest common hostname prefix with local host.
5. `hostname_longest_common_suffix` — longest common suffix (useful when DC identity is a suffix).
6. `in_order` — config order among replicas with equal error counts.
7. `first_or_random` — first replica, else a random available one (cross-replication topologies).
8. `round_robin` — round-robin among replicas with equal error counts.

`load_balancing_first_offset` (default 0) — which replica to prefer with FIRST_OR_RANDOM.

## 6. GLOBAL IN / GLOBAL JOIN

- Plain `IN`/`JOIN`: the query is sent to remote servers and each runs the subquery against its
  LOCAL table — correct only if the key is colocated by the sharding key.
- `GLOBAL IN`/`GLOBAL JOIN`: the initiator runs the subquery once, stores the result in a
  temporary table, and ships that table to every remote server.

Best practices from the docs: use `DISTINCT` in GLOBAL IN subqueries to shrink the temp table;
avoid large datasets (temp table transmitted to every server); "try to distribute data across
servers so that you do not need to use GLOBAL IN on a regular basis."
`parallel_replicas_prefer_local_join` (default 1) prefers local JOIN with parallel replicas.

## 7. Parallel replicas settings and limitations

Coordinator analyzes indexes, splits work into granule sets, assigns dynamically (replicas request
tasks as they finish; faster replicas steal tasks; announcements prevent assignment to replicas
lacking parts).

Core settings:

| Setting | Default | Notes |
|---|---|---|
| `enable_parallel_replicas` (alias `allow_experimental_parallel_reading_from_replicas`) | `0` | 1 = enable, silently disable on failure; 2 = enable, throw on failure |
| `max_parallel_replicas` | `1000` | Max replicas per shard for a query |
| `cluster_for_parallel_replicas` | Cloud `default` (OSS default not documented) | Cluster containing this server's shard |
| `parallel_replicas_min_number_of_rows_per_replica` | `0` | Limits replica count by estimated rows |
| `parallel_replicas_for_non_replicated_merge_tree` | `0` | Enable for plain MergeTree |
| `parallel_replicas_custom_key` | — | Integer expression to split work (Beta) |
| `parallel_replicas_mode` | `read_tasks` | Custom-key filter type (modulo vs range) |
| `parallel_replicas_local_plan` | `1` | Build local plan for local replica |
| `parallel_replicas_prefer_local_replica` | `1` | Include local replica in the read set |
| `parallel_replicas_prefer_local_join` | `1` | Prefer local JOIN over GLOBAL JOIN |
| `parallel_replicas_allow_in_with_subquery` | `1` | IN subquery executes on every follower |
| `parallel_replicas_allow_materialized_views` | `1` | |
| `parallel_replicas_connect_timeout_ms` | `300` | |
| `parallel_replicas_index_analysis_only_on_coordinator` | `1` | |
| `parallel_replicas_only_with_analyzer` | `1` | Analyzer required |
| `parallel_replicas_support_projection` | `1` | Projection optimization with local plans |

Documented limitations: disabled with `FINAL`; not compatible with projections; complex queries
(CTEs, subqueries, JOINs) reduce performance; small queries lose to coordination overhead;
high-cardinality aggregation slows significantly; analyzer interaction may speed up or slow down
specific scenarios.

Monitoring: `system.query_log`; `system.events` metrics `ParallelReplicasUsedCount`,
`ParallelReplicasAvailableCount`, `ParallelReplicasHandleRequestMicroseconds`,
`ParallelReplicasHandleAnnouncementMicroseconds`; `EXPLAIN PIPELINE` to compare plans.

## 8. Distributed DDL settings and output modes

Server `distributed_ddl` section defaults: `path` `/clickhouse/task_queue/ddl/`, `profile` `""`,
`pool_size` `1`, `task_max_lifetime` `604800`, `cleanup_delay_period` `60`, `max_tasks_in_queue`
`1000`, `replicas_path` `/clickhouse/task_queue/replicas/`.

Session settings:

| Setting | Default | Notes |
|---|---|---|
| `distributed_ddl_task_timeout` | `180` s | 0 = async mode, negative = infinite wait |
| `distributed_ddl_output_mode` | `throw` (Cloud `none_only_active`) | See values below |
| `distributed_ddl_entry_format_version` | `5` (Cloud `6`) | Compatibility version |

`distributed_ddl_output_mode` values: `throw` (result set with per-host status; rethrows first
exception; timeout exception if incomplete), `none` (like throw, no result set),
`null_status_on_timeout` (NULL instead of throwing on timeout), `never_throw`,
`none_only_active`, `null_status_on_timeout_only_active`, `throw_only_active`
(`*_only_active` variants skip waiting for inactive replicas).

`system.distributed_ddl_queue` columns: `entry`, `entry_version`, `initiator_host`,
`initiator_port`, `cluster`, `query`, `settings`, `query_create_time`, `host`, `port`, `status`
(`Inactive`/`Active`/`Finished`/`Removing`/`Unknown`), `exception_code`, `exception_text`,
`query_finish_time`, `query_duration_ms`.

## 9. cluster()/clusterAllReplicas() table functions

```sql
cluster(['cluster_name', db.table, sharding_key])
clusterAllReplicas(['cluster_name', db.table, sharding_key])
```

`cluster()` queries one replica per shard; `clusterAllReplicas()` queries every replica as a
separate shard/connection. "Less efficient than creating a Distributed table because in this
case, the server connection is re-established for every request" — for debugging, data
comparison, infrequent ad-hoc distributed queries.

## 10. Replication/dedup MergeTree settings

| Setting | Default | Note |
|---|---|---|
| `replicated_deduplication_window` | `10000` | Recent inserts kept for dedup |
| `replicated_deduplication_window_seconds` | `3600` | Time-based window |
| `replicated_deduplication_window_for_async_inserts` | `10000` | |
| `replicated_deduplication_window_seconds_for_async_inserts` | `604800` | |
| `non_replicated_deduplication_window` | `0` | Dedup for non-replicated tables |
| `replicated_can_become_leader` | `1` | Leadership election eligibility (multiple leaders can coexist) |
| `max_replicated_merges_in_queue` | `1000` | |
| `max_replicated_mutations_in_queue` | `8` | |
| `always_fetch_merged_part` | `0` | Fetch merged parts instead of merging locally |
| `execute_merges_on_single_replica_time_threshold` | `0` | Centralized merge execution threshold |
| `detach_old_local_parts_when_cloning_replica` | `1` | |
| `use_minimalistic_part_header_in_zookeeper` | `1` | Compressed part metadata in Keeper |
| `max_replicated_fetches_network_bandwidth` | `0` | Fetch rate limit |
| `max_replicated_sends_network_bandwidth` | `0` | Send rate limit |

Session-level: `insert_deduplicate` (1), `insert_deduplication_token` (String),
`insert_quorum` (0), `insert_quorum_parallel` (1), `insert_quorum_timeout` (600000 ms).
Server thread pools involved: `background_schedule_pool_size` (replicated background tasks),
`background_fetches_pool_size` (replicated fetches; tuned with restart).

Sources: https://clickhouse.com/docs/engines/table-engines/special/distributed ·
https://clickhouse.com/docs/reference/settings/session-settings/distributed ·
https://clickhouse.com/docs/reference/settings/session-settings/load-balancing ·
https://clickhouse.com/docs/sql-reference/operators/in ·
https://clickhouse.com/docs/deployment-guides/parallel-replicas ·
https://clickhouse.com/docs/reference/settings/session-settings/parallel-replicas ·
https://clickhouse.com/docs/sql-reference/distributed-ddl ·
https://clickhouse.com/docs/operations/system-tables/distributed_ddl_queue ·
https://clickhouse.com/docs/reference/functions/table-functions/cluster ·
https://clickhouse.com/docs/operations/settings/merge-tree-settings
