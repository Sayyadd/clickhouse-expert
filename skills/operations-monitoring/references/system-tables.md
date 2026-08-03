# System Tables Catalog

Contents:
1. General behavior
2. Parts and storage: parts, detached_parts, disks, storage_policies, dropped_tables
3. Query activity: processes, query_log, query_thread_log
4. Merges and mutations: merges, mutations, part_log
5. Replication and clustering: replicas, replication_queue, distribution_queue, clusters, zookeeper, distributed_ddl_queue
6. Metrics: metrics, events, asynchronous_metrics
7. Errors and logs: errors, text_log, trace_log, crash_log
8. Settings: settings, server_settings
9. Miscellaneous: dictionaries, backups, filesystem cache

## 1. General behavior

"Most of the system tables store their data in RAM. A ClickHouse server creates such system
tables at the start." Exception: system LOG tables (`metric_log`, `query_log`,
`query_thread_log`, `trace_log`, `part_log`, `crash_log`, `text_log`, `backup_log`) use MergeTree
and persist to the filesystem; if removed on disk they are recreated empty. Configure via
`/etc/clickhouse-server/config.d/`. In ClickHouse Cloud, many tables hold node-local data — use
`clusterAllReplicas('default', system.<table>)` for cluster-wide views.

## 2. Parts and storage

### system.parts — one row per MergeTree data part
Answers: how many parts, how big, where, compression ratio, TTL state.
Key columns: `partition`, `name`, `part_type` (`Wide`/`Compact`), `active`, `marks`, `rows`,
`bytes_on_disk`, `data_compressed_bytes`, `data_uncompressed_bytes`, `primary_key_size`,
`marks_bytes`, `modification_time`, `remove_time`, `refcount`, `partition_id`, `level` (0 = made
by insert), `data_version`, `primary_key_bytes_in_memory`, `is_frozen`, `database`, `table`,
`engine`, `disk_name`, `path`, TTL info arrays (`delete_ttl_info_*`, `move_ttl_info.*`),
`default_compression_codec`, `projections`, `visible`, `has_lightweight_delete`, `removal_state`.

```sql
SELECT database, table, count() AS parts, sum(rows) AS rows,
       formatReadableSize(sum(bytes_on_disk)) AS on_disk
FROM system.parts WHERE active GROUP BY database, table ORDER BY parts DESC;
```

### system.detached_parts
Answers: what is in `detached/` and why. Columns: `database`, `table`, `partition_id`, `name`,
`bytes_on_disk`, `modification_time`, `disk`, `path`, `reason` ("The explanation why this part
was detached"; empty = user-detached), `min_block_number`, `max_block_number`, `level`.
User-detached parts (empty reason) → `ALTER TABLE ... ATTACH PARTITION|PART`; invalid parts →
`ALTER TABLE ... DROP DETACHED PART`.

### system.disks
Columns: `name`, `path`, `free_space`, `total_space`, `unreserved_space` (free minus active
merge/insert reservations), `keep_free_space`, `type`, `object_storage_type`, `metadata_type`,
`is_encrypted`, `is_read_only`, `is_write_once`, `is_remote`, `is_broken`, `cache_path`.

### system.storage_policies
Columns: `policy_name`, `volume_name`, `volume_priority`, `disks`, `volume_type` (JBOD /
SINGLE_DISK / UNKNOWN), `max_data_part_size`, `move_factor` (default 0.1),
`prefer_not_to_merge` ("harmful and leads to performance degradation"),
`perform_ttl_move_on_insert`, `load_balancing` (ROUND_ROBIN / LEAST_USED).

### system.dropped_tables
Tables dropped but not yet cleaned up. Columns: `index`, `database`, `table`, `uuid`, `engine`,
`metadata_dropped_path`, `table_dropped_time` (typically drop time +
`database_atomic_delay_before_drop_table_sec`).

## 3. Query activity

### system.processes — backs SHOW PROCESSLIST
Key columns: `query_id`, `query`, `query_kind`, `user`, `initial_user`, `address`, `client_name`,
`elapsed` (s), `read_rows`, `read_bytes`, `memory_usage`, `peak_memory_usage`, `is_cancelled`,
`is_all_data_sent`, `thread_ids`. Node-local in Cloud.

### system.query_log — executed-query metadata (no results stored)
Never auto-deleted; disable with `log_queries = 0` (not recommended); sample with
`log_queries_probability`; `log_formatted_queries` fills `formatted_query`;
`log_query_settings=1` fills the `Settings` map. `type` values: `QueryStart`, `QueryFinish`,
`ExceptionBeforeStart`, `ExceptionWhileProcessing` (successful query = Start + Finish rows).
Notable columns: `event_time`, `query_start_time`, `query_duration_ms`, `read_rows`,
`read_bytes`, `written_rows`, `result_rows`, `memory_usage`, `current_database`, `query`,
`normalized_query_hash`, `query_kind`, `databases`/`tables`/`columns`/`partitions`,
`exception_code`, `exception`, `stack_trace`, `is_initial_query`, `user`, `query_id`,
`initial_query_id`, `interface` (1=TCP, 2=HTTP), `http_method`, `client_name`, `log_comment`,
`thread_ids`, `peak_threads_usage`, `ProfileEvents` (Map), `Settings` (Map), `used_functions`
and other `used_*` arrays, `query_cache_usage`.

```sql
SELECT * FROM system.query_log WHERE type = 'QueryFinish'
ORDER BY query_start_time DESC LIMIT 1 FORMAT Vertical;

SELECT * FROM clusterAllReplicas('default', system.query_log)
WHERE event_time >= now() - toIntervalHour(1)
LIMIT 10 SETTINGS skip_unavailable_shards = 1;
```

### system.query_thread_log
Per-thread execution; requires server section + `log_query_threads = 1`. Columns include
`thread_name`, `thread_id`, `master_thread_id`, `memory_usage`, `peak_memory_usage`,
`ProfileEvents`.

## 4. Merges and mutations

### system.merges — in-flight merges/mutations
Columns: `database`, `table`, `elapsed`, `progress` (0..1), `num_parts`, `source_part_names`,
`result_part_name`, `partition_id`, `is_mutation`, `total_size_bytes_compressed`, `rows_read`,
`rows_written`, `memory_usage`, `merge_type`, `merge_algorithm`.

### system.mutations — one row per mutation command
Columns: `database`, `table`, `mutation_id`, `command`, `create_time`,
`parts_to_do` / `parts_to_do_names`, `parts_postpone_reasons`, `is_done`, `latest_failed_part`,
`latest_fail_time`, `latest_fail_reason`, `latest_fail_error_code_name`.

```sql
SELECT * FROM clusterAllReplicas('cluster_name', 'system', 'mutations')
WHERE is_done = 0 AND table = 'tmp';
```

### system.part_log — part lifecycle events (only if `part_log` server section set)
`event_type`: NewPart, MergePartsStart, MergeParts, DownloadPart, RemovePart, MutatePartStart,
MutatePart, MovePart. Columns: `merge_reason`, `merge_algorithm`, `duration_ms`, `part_name`,
`partition_id`, `disk_name`, `rows`, `size_in_bytes`, `merged_from`, `peak_memory_usage`,
`error`, `exception`, `ProfileEvents`.

## 5. Replication and clustering

### system.replicas — one row per replicated table on this server
Key columns: `is_leader` (multiple leaders possible), `can_become_leader`, `is_readonly`,
`readonly_start_time`, `is_session_expired`, `future_parts`, `parts_to_check`, `zookeeper_path`,
`replica_name`, `replica_path`, `columns_version`, `queue_size`, `inserts_in_queue`,
`merges_in_queue`, `part_mutations_in_queue`, `log_max_index`, `log_pointer`,
`last_queue_update`, `absolute_delay` (lag seconds), `total_replicas`, `active_replicas`,
`lost_part_count`, `last_queue_update_exception`, `zookeeper_exception`, `replica_is_active`.
Documented problem indicators: large `inserts_in_queue`; `log_pointer` much smaller than
`log_max_index`; `is_readonly` (connection/session problems); growing `absolute_delay`;
`last_queue_update_exception` (broken entries).

### system.replication_queue — Keeper-stored replication tasks
Columns: `replica_name`, `position`, `node_name`, `type` (GET_PART, ATTACH_PART, MERGE_PARTS,
DROP_RANGE, CLEAR_COLUMN, CLEAR_INDEX, REPLACE_RANGE, MUTATE_PART, ALTER_METADATA),
`create_time`, `required_quorum`, `source_replica`, `new_part_name`, `is_currently_executing`,
`num_tries`, `last_exception`, `last_attempt_time`, `num_postponed`, `postpone_reason`.

### system.distribution_queue — pending Distributed sends
Columns: `data_path`, `is_blocked`, `error_count`, `data_files`, `data_compressed_bytes`,
`broken_data_files`, `last_exception`, `last_exception_time`.

### system.clusters
Columns: `cluster`, `shard_num`, `shard_weight`, `internal_replication`, `replica_num`,
`host_name`, `host_address`, `port`, `is_local`, `user`, `errors_count`, `slowdowns_count`,
`estimated_recovery_time`, `is_active`, `replication_lag`, `recovery_time`.

### system.zookeeper
Exists only when Keeper/ZooKeeper is configured; queries MUST include `path =` or `path IN`.
Columns: `name`, `path`, `value`, `zookeeperName`, `dataLength`, `numChildren`, `ctime`, `mtime`,
`version`, `cversion`, `ephemeralOwner`.

### system.distributed_ddl_queue — ON CLUSTER DDL tracking
Columns: `entry`, `initiator_host`, `cluster`, `query`, `settings`, `query_create_time`, `host`,
`port`, `status` (Inactive/Active/Finished/Removing/Unknown), `exception_code`,
`exception_text`, `query_finish_time`, `query_duration_ms`.

## 6. Metrics

### system.metrics — instant gauges ("always up to date")
Columns: `metric`, `value` (Int64), `description`. Examples by category — queries: `Query`,
`QueryThread`; memory: `MemoryTracking`; merges: `Merge`, `PartMutation`; replication:
`ReplicatedFetch`, `ReplicatedSend`, `ReadonlyReplica`, `ReplicaReady`; storage: `PartsActive`,
`AttachedTable`; connections: `TCPConnection`, `HTTPConnection`, `InterserverConnection`; pools:
`BackgroundMergesAndMutationsPoolTask`, `BackgroundFetchesPoolTask`; caches: `MarkCacheBytes`,
`FilesystemCacheSize`; distributed: `DistributedSend`, `DistributedFilesToInsert`; Keeper:
`ZooKeeperSession`, `ZooKeeperRequest`, `ZooKeeperWatch`.

### system.events — cumulative counters since server start
Columns: `event`, `value` (UInt64), `description`. Examples: `Query`, `SelectQuery`,
`InsertQuery`, `FileOpen`, `DistributedConnectionTries`, `KafkaMessagesPolled`.

### system.asynchronous_metrics — periodic background metrics
Columns: `metric`, `value` (Float64), `description`. Update cadence via
`asynchronous_metrics_update_period_s` (default 1 s). Notable: `Uptime`, `LoadAverage1/5/15`,
`MemoryResident`, `OSMemoryAvailable`, `DiskAvailable_<name>`, `TotalBytesOfMergeTreeTables`,
`TotalRowsOfMergeTreeTables`, `TotalPartsOfMergeTreeTables` (>10,000 hurts startup time),
`MaxPartCountForPartition` (>300 indicates misconfiguration/overload), `ReplicasMaxAbsoluteDelay`,
`ReplicasMaxQueueSize`, `jemalloc.*`, `NumberOfTables`, `NumberOfDatabases`. History in
`system.asynchronous_metric_log`.

## 7. Errors and logs

### system.errors — error codes + trigger counts
Columns: `name` (errorCodeToName), `code`, `value` (times triggered), `last_error_time`,
`last_error_message`, `last_error_trace`, `remote` (from distributed queries), `query_id`.
Gotcha: "Error counters may increment during successful query execution" — verify before
alerting.

### system.text_log — server log lines
Level limited by `text_log.level`. Columns: `event_time`, `thread_name`, `thread_id`, `level`
(Fatal=1 ... Test=9), `query_id`, `logger_name`, `message`, `source_file`, `source_line`,
`message_format_string`, `value1`..`value10`.

### system.trace_log — sampling profiler stack traces (needs `trace_log` section)
`trace_type`: Real, CPU, Memory, MemorySample, MemoryPeak, ProfileEvent, JemallocSample,
MemoryAllocatedWithoutCheck, Instrumentation. Related settings:
`query_profiler_real_time_period_ns`, `query_profiler_cpu_time_period_ns`,
`memory_profiler_step`, `memory_profiler_sample_probability`, `trace_profile_events`.

### system.crash_log — crash stack traces (enabled via `crash_log` config)

## 8. Settings

### system.settings — session settings for the current user
Columns: `name`, `value`, `changed`, `description`, `min`, `max`, `disallowed_values`,
`readonly` (0 = user can change, 1 = cannot — only these two values), `type`, `default`,
`alias_for`, `is_obsolete`, `tier` (Production/Beta/Experimental/Obsolete).

### system.server_settings — global config.xml settings
First-layer settings only (no nested sections). Columns: `name`, `value`, `default`, `changed`,
`description`, `type`, `changeable_without_restart` (No=0, IncreaseOnly=1, DecreaseOnly=2,
Yes=3), `is_obsolete`.

```sql
SELECT * FROM system.server_settings WHERE name LIKE '%thread_pool%';
```

## 9. Miscellaneous

### system.dictionaries
Columns: `database`, `name`, `status` (NOT_LOADED/LOADED/FAILED/LOADING/...), `origin`, `type`,
`bytes_allocated`, `query_count`, `hit_rate`, `found_rate`, `element_count`, `load_factor`,
`source`, `lifetime_min`/`_max`, `last_successful_update_time`, `last_exception`.

### system.backups
BACKUP/RESTORE operations since last restart (not persisted). Columns: `id`, `name`, `status`
(CREATING_BACKUP, BACKUP_CREATED, BACKUP_FAILED, RESTORING, RESTORED, RESTORE_FAILED,
BACKUP_CANCELLED, RESTORE_CANCELLED), `error`, `start_time`, `end_time`, `num_files`,
`total_size`, `compressed_size`, `files_read`. For the statements, use the
`clickhouse-expert:backup-restore` skill.

### Filesystem cache
`system.filesystem_cache` (current state); `system.filesystem_cache_log` (requires
`enable_filesystem_cache_log`).

Sources: https://clickhouse.com/docs/operations/system-tables and the per-table pages
(operations/system-tables/parts, detached_parts, processes, query_log, query_thread_log,
part_log, merges, mutations, replicas, replication_queue, distribution_queue, disks,
storage_policies, settings, server_settings, metrics, events, asynchronous_metrics, errors,
text_log, trace_log, clusters, zookeeper, distributed_ddl_queue, dictionaries, backups,
dropped_tables).
