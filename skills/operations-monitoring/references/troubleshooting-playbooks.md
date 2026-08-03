# Troubleshooting Playbooks

Contents:
1. TOO_MANY_PARTS ("Merges are processing significantly slower than inserts")
2. MEMORY_LIMIT_EXCEEDED
3. Read-only replicas / replica recovery
4. Detached parts
5. Too many simultaneous queries / server overload
6. General diagnosis: where to look
7. Installation / startup / connectivity issues

## 1. TOO_MANY_PARTS

Thrown when an INSERT would exceed limits on ACTIVE parts. Exception message includes:
"Merges are processing significantly slower than inserts".

Documented root causes: frequent small synchronous inserts; a high-cardinality partitioning key;
inserts spanning many partition values; resource constraints starving background merges.
Governing MergeTree settings: `parts_to_throw_insert` (per-partition active parts limit,
default 3000) and `max_parts_in_total` (table-wide, default 100000) per the merge-tree
settings reference; ClickHouse Cloud lowers `max_parts_in_total` to 10000. Confirm on your
version with `SELECT name, value FROM system.merge_tree_settings WHERE name LIKE '%parts%'`.

Step 1 — find the hot partitions:

```sql
SELECT
    database,
    table,
    partition_id,
    count() AS active_parts,
    sum(rows) AS rows,
    formatReadableSize(sum(bytes_on_disk)) AS size_on_disk
FROM system.parts
WHERE active
  AND database = '<database_name>'
  AND table = '<table_name>'
GROUP BY database, table, partition_id
ORDER BY active_parts DESC;
```

Step 2 — check merge throughput: `SELECT * FROM system.merges;` and the server logs. Watch
asynchronous metrics `MaxPartCountForPartition` (>300 = misconfiguration/overload/massive load)
and `TotalPartsOfMergeTreeTables` (>10,000 hurts startup). Early warning: server setting
`max_part_num_to_warn`.

Step 3 — remedies (documented):
- Batch client-side: "at least 1,000 rows and ideally 10,000–100,000 rows" per insert, roughly
  one INSERT per second.
- Or server-side batching:

```sql
INSERT INTO <table_name>
SETTINGS
    async_insert = 1,
    wait_for_async_insert = 1
VALUES (...);
```

- "Use a low-cardinality partitioning key and avoid partitioning by values such as user or
  request identifiers."

## 2. MEMORY_LIMIT_EXCEEDED

Most common causes: large JOINs, aggregations on high-cardinality fields, memory-intensive sorts.

Diagnosis queries (from the debugging-memory docs):

```sql
-- 1. Current processes by peak memory
SELECT query_id, user, peak_memory_usage, memory_usage, elapsed, query
FROM system.processes ORDER BY peak_memory_usage DESC LIMIT 10;

-- 2. Memory metrics overview
SELECT metric, formatReadableSize(value) FROM system.asynchronous_metrics
WHERE metric ILIKE '%memory%' OR metric ILIKE '%cache%';

-- 3. Merge memory
SELECT database, table, sum(memory_usage) FROM system.merges GROUP BY database, table;

-- 4. Dictionary memory
SELECT name, formatReadableSize(bytes_allocated) FROM system.dictionaries;

-- 5. Primary key / index memory
SELECT database, table, sum(primary_key_bytes_in_memory) FROM system.parts
WHERE active GROUP BY database, table;
```

Remedies (documented):
- Spill to disk: `max_bytes_before_external_group_by` (external GROUP BY),
  `max_bytes_before_external_sort` (external sort — useful on distributed coordinators).
- `join_algorithm`: `hash` (default, fastest, most memory), `partial_merge` (lower memory,
  sorts right table into blocks with min-max index), `full_sorting_merge` (very large right side,
  sorts both sides to disk), `auto` (since v20.3 — switches hash → partial_merge on memory
  pressure). "To minimize memory, users should thus place the smaller table on the right side."
- Per-query/user caps: `max_memory_usage` (default 0 = unlimited), `max_memory_usage_for_user`
  (`ALTER USER u SETTINGS max_memory_usage_for_user = ...`). Both interact with
  `max_server_memory_usage`.
- Memory overcommit (experimental): queries wait `memory_usage_overcommit_max_wait_microseconds`
  at the limit; the most overcommitted query (ratio = allocated /
  `memory_overcommit_ratio_denominator[_for_user]`) is terminated; a denominator of 0 protects a
  query from termination.

Note: memory tracking is incomplete for `min`/`max`/`any`/`anyLast`/`argMin`/`argMax` with
String/Array arguments. For systematic memory tuning, use the
`clickhouse-expert:performance-tuning` skill.

## 3. Read-only replicas / replica recovery

Symptoms: INSERT fails on a replicated table; `system.replicas.is_readonly = 1`.

Step 1 — diagnose:

```sql
SELECT database, table, is_readonly, readonly_start_time, is_session_expired,
       zookeeper_exception, absolute_delay, queue_size, last_queue_update_exception
FROM system.replicas
WHERE is_readonly;
```

- `is_session_expired = 1` / `zookeeper_exception` set → Keeper connectivity problem. Replicated
  tables go read-only whenever Keeper is unreachable or not configured; the server periodically
  retries the connection.
- Check Keeper health: `echo mntr | nc keeper-host 9181` and `system.zookeeper` (with a `path =`
  condition).

Step 2 — recover:

```sql
SYSTEM RESTART REPLICA db.table;   -- reinitialize Keeper session, compare state
SYSTEM RESTORE REPLICA db.table;   -- if data exists but Keeper metadata was lost;
                                   -- works only on readonly tables; moves all parts to
                                   -- detached/ then re-attaches committed parts
SYSTEM RESTART REPLICAS;           -- all tables
```

Step 3 — if the server refuses to start because local data "differs too much" (safety mechanism —
often a mis-set macro placing a replica on the wrong shard): fix the config, or force recovery:

```bash
sudo -u clickhouse touch /var/lib/clickhouse/flags/force_restore_data
```

then restart; the server deletes the flag and syncs from replicas. Remove a dead remote replica's
metadata with `SYSTEM DROP REPLICA 'replica_name' FROM TABLE db.table` (cannot target the local
replica; removes nothing from disk). Rename gotcha: a table whose Keeper path used
`{database}`/`{table}` macros goes read-only after RENAME because the path cannot change.

## 4. Detached parts

```sql
SELECT database, table, name, reason, bytes_on_disk, modification_time
FROM system.detached_parts;
```

- `reason` empty → user-detached; reattach: `ALTER TABLE t ATTACH PARTITION|PART ...`.
- Non-empty reason (broken/unexpected/etc.) → the server moved it aside during startup checks
  (broken sizes, parts unknown to Keeper). ClickHouse never auto-deletes them. Remove invalid
  parts: `ALTER TABLE t DROP DETACHED PART '...'`.
- Corruption found only at SELECT time (checksum mismatch) queues the part for verification and
  re-copies from replicas if needed.

## 5. Too many simultaneous queries / server overload

- Limits: `max_concurrent_queries`, `max_concurrent_insert_queries`,
  `max_concurrent_select_queries` (all default 0 = unlimited; runtime-changeable; do not affect
  in-flight queries), plus `max_waiting_queries`.
- CPU overload protection: server-level `min/max_os_cpu_wait_time_ratio_to_drop_connection`
  (rejects connections with probability interpolated between the thresholds); query-level
  `min/max_os_cpu_wait_time_ratio_to_throw`; `os_cpu_busy_time_threshold`. Threshold breaches can
  log to `system.warnings`.
- Per-query resource limits: `max_execution_time`, `max_rows_to_read`, `max_result_rows`,
  `max_rows_to_group_by`, `max_rows_in_join` etc., each with `*_overflow_mode` = `throw`
  (default) or `break` (partial result); `group_by_overflow_mode` also supports `any`.
  0 = unrestricted. Defaults for most complexity limits were not verified — check
  `SELECT value, description FROM system.settings WHERE name = 'max_execution_time'`.

## 6. General diagnosis: where to look

- `system.errors` — codes + counts + `last_error_message`/`last_error_trace` (caveat: counters
  can increment during successful queries — verify before alerting).
- `system.text_log` — server log as SQL (limited by `text_log.level`).
- `system.query_log` — `exception_code`, `exception`, `stack_trace` per query.
- `system.crash_log` — crash stack traces.
- Files: `/var/log/clickhouse-server/clickhouse-server.log` and `.err.log`.
- `clickhouse-client --stack-trace` prints server stack traces on errors.
- `clickhouse-benchmark` measures QPS, rows/s, latency percentiles.

## 7. Installation / startup / connectivity issues

- `apt-key` is deprecated — use `gpg`; ensure `gnupg` is installed.
- APT metadata problems:

```bash
sudo rm /var/lib/apt/lists/packages.clickhouse.com_* /var/lib/dpkg/arch
sudo apt-get clean && sudo apt-get autoclean
```

- YUM signature errors:

```bash
sudo find /var/lib/yum/repos/ /var/cache/yum/ -name 'clickhouse-*' -type d -exec rm -rf {} +
sudo rm -f /etc/yum.repos.d/clickhouse.repo
```

- Service: `sudo service clickhouse-server status|start`; systemd logs:
  `sudo journalctl -u clickhouse-server`.
- Key log lines: `<Information> Application: starting up.` → init begun;
  `<Information> Application: Ready for connections.` → operational.
- Run in foreground to see startup errors:

```bash
sudo -u clickhouse /usr/bin/clickhouse-server --config-file /etc/clickhouse-server/config.xml
```

- Connectivity: check `listen_host` and `tcp_port`; for Docker IPv6 verify `network=host`; for
  TLS validate `tcp_port_secure` and certificates; confirm credentials. Query errors surface in
  the client console or HTTP response body (e.g. `Code: 47 ... Unknown identifier`).

Sources: https://clickhouse.com/docs/knowledgebase/exception-too-many-parts ·
https://clickhouse.com/docs/knowledgebase/memory-limit-exceeded-for-query ·
https://clickhouse.com/docs/concepts/features/performance/troubleshoot/debugging-memory-issues ·
https://clickhouse.com/docs/guides/troubleshooting ·
https://clickhouse.com/docs/operations/system-tables/replicas ·
https://clickhouse.com/docs/operations/system-tables/detached_parts ·
https://clickhouse.com/docs/concepts/features/configuration/settings/query-complexity ·
https://clickhouse.com/docs/concepts/features/configuration/settings/memory-overcommit ·
https://clickhouse.com/docs/concepts/features/configuration/settings/server-overload ·
https://clickhouse.com/docs/sql-reference/statements/system
