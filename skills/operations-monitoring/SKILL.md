---
name: operations-monitoring
description: ClickHouse operations and monitoring - configuration system (config.xml, config.d/users.d merge rules, replace/remove attributes, from_env/from_zk substitutions), key server settings (memory limits, background pools, caches, max_concurrent_queries), settings profiles/constraints/readonly, system log tables (query_log, metric_log, part_log), the system tables catalog, monitoring endpoints (/ping, /replicas_status, /dashboard, Prometheus /metrics), troubleshooting playbooks (TOO_MANY_PARTS, MEMORY_LIMIT_EXCEEDED, read-only replicas, detached parts), storage policies and tiered/S3 storage, SYSTEM statements, rolling upgrades, and clickhouse-client/HTTP usage. Use when configuring a server, diagnosing errors or slow queries, setting up monitoring/alerting, managing disks and TTL tiering, or upgrading ClickHouse.
---

# ClickHouse Operations and Monitoring

This skill covers day-2 operation of self-managed ClickHouse: how configuration files merge and
reload, which server settings matter (with verified defaults), the settings hierarchy and
constraints, enabling and querying system log tables, monitoring endpoints and metrics tables,
storage policies (multi-disk, TTL tiering, S3 + cache), SYSTEM maintenance statements, documented
troubleshooting playbooks, and the rolling-upgrade procedure.

## Decision guide: which system table answers your question

| Question | Table |
|---|---|
| What is running right now / how much memory? | `system.processes` (`SHOW PROCESSLIST`) |
| What ran, how long, what failed? | `system.query_log` (`type`, `query_duration_ms`, `exception`) |
| Part counts, sizes, locations | `system.parts` (filter `active`) |
| Why is a part detached? | `system.detached_parts` (`reason`) |
| Merge/mutation progress | `system.merges`, `system.mutations` (`is_done`, `latest_fail_reason`) |
| Replica health/lag | `system.replicas` (`is_readonly`, `absolute_delay`, `queue_size`) |
| Replication task failures | `system.replication_queue` (`num_tries`, `last_exception`, `postpone_reason`) |
| Pending Distributed sends | `system.distribution_queue` |
| Current gauges / cumulative counters / background metrics | `system.metrics` / `system.events` / `system.asynchronous_metrics` |
| Error counts by code | `system.errors` (caveat: counters can increment on successful queries) |
| Server log lines as SQL | `system.text_log` |
| Effective settings + defaults | `system.settings`, `system.server_settings` |
| Disks/policies | `system.disks`, `system.storage_policies` |

Full catalog with key columns: `references/system-tables.md`.

## Configuration system

- `config.xml` (`/etc/clickhouse-server/config.xml`; override with `--config-file`/`-C`) and
  `users.xml` (path via the `users_config` element). Best practice: "keep the default `config.xml`
  file unmodified and place additional customization into `config.d/`". Files in `config.d/` and
  `users.d/` are "merged in alphabetical order". XML and YAML may be mixed across files, not
  within one file. ClickHouse Cloud does not support XML config — SQL only.

Merge rules:
1. No attribute → children from both nodes merge recursively.
2. `replace="replace"` → only children of the replacing node survive.
3. `remove="remove"` → the node is dropped from the merged config.

```xml
<!-- config.d/other_config.xml -->
<clickhouse>
    <config_a><setting_4>4</setting_4></config_a>                 <!-- merged in -->
    <config_b replace="replace"><setting_5>5</setting_5></config_b> <!-- fully replaces -->
    <config_c remove="remove"><setting_6>6</setting_6></config_c>   <!-- removed -->
</clickhouse>
```

Substitutions:

```xml
<max_query_size from_env="MAX_QUERY_SIZE"/>
<postgresql_port from_zk="/zk_configs/postgresql_port"/>
<!-- fallback default: replace="1" must precede from_env/from_zk -->
<max_query_size replace="1" from_env="MAX_QUERY_SIZE">150000</max_query_size>
```

Also: `incl` attribute pulls values from `include_from` (default `/etc/metrika.xml`); `<include
from_zk="/path"/>` replaces whole elements (`merge="true"` merges instead). Secrets: encrypt with
`encrypted_by="AES_128_GCM_SIV"` (keys via `encryption_codecs`, may come `from_env`/`from_zk`),
or hide with `hide_in_preprocessed="true"`. The server writes `*-preprocessed.xml` with completed
substitutions; if ZooKeeper substitutions exist but ZK is down at startup, the server loads from
the preprocessed file. Config files are monitored and user/cluster settings reload dynamically
without restart (`config_reload_interval_ms` default 2000); force with `SYSTEM RELOAD CONFIG`
(does not reload USER config from ZooKeeper — use `SYSTEM RELOAD USERS`).

## Key server settings (verified defaults)

| Setting | Default | Role |
|---|---|---|
| `max_server_memory_usage` | `0` | Server-wide memory cap in bytes; 0 = derive from ratio |
| `max_server_memory_usage_to_ram_ratio` | `0.9` | Cap as fraction of RAM; recalculated at runtime; 0 disables both mechanisms; effective limit = lower of the two |
| `background_pool_size` | `16` | MergeTree merges & mutations threads |
| `background_common_pool_size` | `8` | MergeTree garbage collection/ops (restart to change) |
| `background_fetches_pool_size` | `16` | Replicated fetches (restart to reduce) |
| `background_move_pool_size` | `8` | Part moves between disks/volumes |
| `background_distributed_schedule_pool_size` | `16` | Distributed background sends |
| `background_schedule_pool_size` | — | Replicated-table background tasks |
| `max_concurrent_queries` / `_insert_queries` / `_select_queries` | `0` | 0 = unlimited; runtime-changeable; no effect on in-flight queries |
| `max_connections` | `4096` | Max simultaneous client connections |
| `keep_alive_timeout` | `30` s | HTTP keep-alive |
| `mark_cache_size` | `5368709120` (5 GiB) | Mark (index) cache; runtime-changeable |
| `mark_cache_policy` | `SLRU` | |
| `tmp_path` | `/var/lib/clickhouse/tmp/` | Temp data for large queries (trailing slash required); only ONE of `tmp_path`/`tmp_policy`/`temporary_data_in_cache` may be active |
| `user_files_path` | `/var/lib/clickhouse/user_files/` | `file()` table function root |
| `user_scripts_path` | `/var/lib/clickhouse/user_scripts/` | Executable UDF scripts |
| `default_profile` / `default_database` | `default` | |
| `max_thread_pool_size` | `10000` | |
| `merge_workload` | `default` | workload value for background merges |

Server-level MergeTree overrides go under `<merge_tree>` (e.g.
`<max_suspicious_broken_parts>5</max_suspicious_broken_parts>`, `<storage_policy>s3</storage_policy>`).
Compression: `<compression>` with `<case>` blocks (`min_part_size`, `min_part_size_ratio`,
`method` zstd/lz4 — default lz4). Guardrails exist as `max_*_to_warn`/`_to_throw` families
(`max_part_num_to_warn`, `max_table_size_to_drop`, `max_partition_size_to_drop`, ...). Verify any
default on your version: `SELECT name, value, default, changed FROM system.server_settings WHERE
name = '...'` (`changeable_without_restart`: No/IncreaseOnly/DecreaseOnly/Yes).

For deep memory/merge/cache tuning, use the `clickhouse-expert:performance-tuning` skill.

## Settings hierarchy, profiles, constraints

Precedence (highest first): query `SETTINGS` clause → session `SET` → user/profile settings →
global defaults. Reset: `SET setting_name = DEFAULT`. Inspect:
`SELECT name, value FROM system.settings WHERE changed`.

```sql
CREATE SETTINGS PROFILE log_ingest SETTINGS async_insert = 1;
CREATE USER ingester IDENTIFIED WITH sha256_hash BY '[hash]' SETTINGS PROFILE log_ingest;
```

XML profiles: `default` profile always exists and is required; optional `background` profile
overrides background-operation settings; when a setting appears in multiple inherited profiles,
the most recently defined value wins. XML profiles are not supported in ClickHouse Cloud.

Constraints (in `users.xml` profiles): `min`/`max`, `disallowed` (repeatable), `readonly` (alias
`const`), `changeable_in_readonly`. Violation throws Code 452 and the setting is unchanged.
MergeTree-setting constraints use the `merge_tree_` prefix.

Query permissions: `readonly` = 0 (all), 1 (reads only; cannot change `readonly`/`allow_ddl`),
2 (reads + `SET` + `CREATE TEMPORARY TABLE`); `allow_ddl` = 0/1 (default 1; cannot re-enable in
session once 0). `KILL QUERY` works under any combination. The HTTP interface applies
`readonly = 1` automatically for GET requests. For users/RBAC depth, use the
`clickhouse-expert:security-access` skill.

## System log tables setup

Log tables (`query_log`, `query_thread_log`, `part_log`, `trace_log`, `text_log`, `metric_log`,
`error_log`, `crash_log`, `blob_storage_log`, ...) use MergeTree and persist to disk (most other
system tables live in RAM); they auto-create on first use and auto-upgrade schema. Shared config
sub-elements: `database`, `table`, `engine` (conflicts with `partition_by`/`ttl`), `partition_by`,
`order_by`, `ttl`, `storage_policy`, `flush_interval_milliseconds` (query_log default 7.5 s),
`max_size_rows` (1048576), `flush_on_crash`, and `collect_interval_milliseconds` for periodic
collectors. ClickHouse never auto-deletes query_log rows — set a TTL. Force flush:
`SYSTEM FLUSH LOGS`.

`metric_log` and `error_log` are disabled by default; enable:

```xml
<clickhouse>
    <metric_log>
        <database>system</database>
        <table>metric_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <collect_interval_milliseconds>1000</collect_interval_milliseconds>
        <max_size_rows>1048576</max_size_rows>
        <reserved_size_rows>8192</reserved_size_rows>
        <buffer_size_rows_flush_threshold>524288</buffer_size_rows_flush_threshold>
        <flush_on_crash>false</flush_on_crash>
    </metric_log>
</clickhouse>
```

(`error_log` uses the identical structure.) `part_log` is created only when its server section is
specified. `query_thread_log` additionally needs session setting `log_query_threads = 1`;
`query_views_log` needs `log_query_views = 1`. Text server logs: `<logger>` with `level`
(`none`..`test`), `log`, `errorlog`, `size`, `count`, `stream_compress`. Sensitive-data
redaction: `query_masking_rules` (RE2 `regexp` + `replace`).

## Monitoring

- Health: `GET /ping` → 200 OK; `GET /replicas_status` → 200 when current, 503 on replication
  delay (tied to `max_replica_delay_for_distributed_queries`).
- Built-in advanced dashboard: `$HOST:$PORT/dashboard` (authentication required) — QPS, CPU,
  active queries/merges, memory, MergeTree parts.
- Metrics tables: `system.metrics` (instant gauges), `system.events` (counters since start),
  `system.asynchronous_metrics` (periodic background; history in
  `system.asynchronous_metric_log`).
- Documented numeric thresholds: `MaxPartCountForPartition` — "Values larger than 300 indicates
  misconfiguration, overload, or massive data loading"; `TotalPartsOfMergeTreeTables` — ">10,000
  will negatively affect server startup time". Also watch `ReplicasMaxAbsoluteDelay`,
  `ReplicasMaxQueueSize`, `ReadonlyReplica` (in system.metrics).
- Prometheus: `<prometheus>` server section; verify with `curl 127.0.0.1:9363/metrics`.

```xml
<prometheus>
  <port>9363</port>
  <endpoint>/metrics</endpoint>
  <metrics>true</metrics>
  <asynchronous_metrics>true</asynchronous_metrics>
  <events>true</events>
  <errors>true</errors>
</prometheus>
```

Note: docs also list `histograms` and `dimensional_metrics` elements, but the full 8-element XML
block is partially unverified in the notes (SERP-derived) — verify against
https://clickhouse.com/docs/interfaces/prometheus before shipping. Handler-based config supports
`expose_metrics`, `remote_write`, `remote_read` (TimeSeries tables) on different URL paths.
Graphite export is also available. Warning from docs: direct system-table polling "prevents
instances from idling and impacts cost optimization."

## SYSTEM statements (operational catalog)

```sql
SYSTEM RELOAD CONFIG | RELOAD USERS | RELOAD DICTIONARY d | RELOAD DICTIONARIES
SYSTEM FLUSH LOGS [log_name|db.table, ...]
SYSTEM CLEAR|DROP MARK CACHE | UNCOMPRESSED CACHE | COMPILED EXPRESSION CACHE
SYSTEM CLEAR QUERY CACHE [TAG '<tag>'] | CLEAR FILESYSTEM CACHE | DROP DNS CACHE
SYSTEM CLEAR|DROP PRIMARY INDEX CACHE | PAGE CACHE
SYSTEM STOP|START MERGES [ON VOLUME v | db.table]
SYSTEM STOP|START TTL MERGES [db.table] | STOP|START MOVES [db.table]
SYSTEM WAIT LOADING PARTS db.table
SYSTEM STOP|START FETCHES [db.table] | STOP|START REPLICATED SENDS [db.table]
SYSTEM STOP|START DISTRIBUTED SENDS db.dist | FLUSH DISTRIBUTED db.dist
SYSTEM SYNC REPLICA db.table [STRICT | LIGHTWEIGHT | PULL]
SYSTEM RESTART REPLICA db.table | RESTORE REPLICA db.table | RESTART REPLICAS
SYSTEM DROP REPLICA 'name' FROM TABLE|DATABASE|ZKPATH ...
SYSTEM SYNC DATABASE REPLICA repl_db
SYSTEM SHUTDOWN | KILL | STOP|START LISTEN [protocol]
```

## Upgrades (self-managed)

1. Keep custom settings in `/etc/clickhouse-server/config.d/` (default config may be overwritten
   on upgrade). 2. Read changelogs for breaking changes back from target to current release.
3. Test experimental features on a separate target-version server ("compatibility of experimental
features can be broken at any moment"). Compatibility window: ~one year (includes 2 LTS versions);
never mix versions released more than a year apart (cluster instability, irreversible downgrades).
Rolling upgrade: designate one replica per shard to stay online → upgrade the others sequentially
(stop → upgrade → restart → verify) → check Keeper/CH logs → upgrade the reserved replicas →
apply post-upgrade config. Upgrade Keeper only after all servers ("Keeper stability is required
during the upgrade process"). Checksum-mismatch errors during mixed-version operation are normal
and resolve when versions converge. Adopt minor versions often. Deb upgrade:
`sudo apt-get update && sudo apt-get install clickhouse-client clickhouse-server && sudo service
clickhouse-server restart`.

## Operational client and HTTP usage

- `clickhouse-client`: interactive (default format `PrettyCompact`) or batch
  (`clickhouse-client --query "SELECT 1"`, `cat queries.sql | clickhouse-client`). Connection:
  `-h` (localhost), `--port` (9000 / 9440 TLS), `-u`, `--password`, `-s/--secure`; env overrides
  `CLICKHOUSE_USER`/`CLICKHOUSE_PASSWORD`/`CLICKHOUSE_HOST`; DSN
  `clickhouse://user:pass@host:9000/db`. Params: `--param_name=value` with `{name:Type}`.
  Useful flags: `-t/--time`, `--progress`, `--memory-usage`, `--stacktrace`, `-E/--vertical`.
- HTTP (8123): query via URL param, POST body, or hybrid; auth via Basic, URL params, or
  `X-ClickHouse-User`/`X-ClickHouse-Key` headers (preferred). GET is read-only. Default format
  TabSeparated. Sessions via `session_id` (timeout 60 s; one query per session at a time).
  Gotcha: "HTTP 200 response code doesn't guarantee that a query was successful" — errors can
  arrive mid-stream; use `wait_end_of_query=1` to buffer until completion. Settings pass as URL
  params (`?max_rows_to_read=...`); `X-ClickHouse-Summary` returns execution stats.

## Common pitfalls

1. Editing `config.xml` directly — upgrades may overwrite it; use `config.d/`.
2. Forgetting TTL on `system.query_log` and friends — they grow forever.
3. Alerting on `system.errors` counts alone — counters may increment during successful queries.
4. `metric_log`/`error_log`/`part_log` are not enabled by default; enable before you need them.
5. Runtime changes to `max_concurrent_queries` don't affect in-flight queries.
6. Only one of `tmp_path`/`tmp_policy`/`temporary_data_in_cache` may be active; `tmp_path`
   requires a trailing slash.
7. `SYSTEM RELOAD CONFIG` does not reload USER config from ZooKeeper (`SYSTEM RELOAD USERS`).
8. HTTP 200 does not mean query success (streaming); check for mid-stream exceptions.
9. Mixing XML and YAML in a single config file is unsupported.
10. `system.settings.readonly` column has only values 0/1 — distinct from the `readonly` setting
    (0/1/2).

For BACKUP/RESTORE, use the `clickhouse-expert:backup-restore` skill. For cluster/replication
setup, use the `clickhouse-expert:replication-sharding` skill.

## When to read the references

- Read `references/system-tables.md` for the full system-tables catalog with key columns,
  documented problem indicators, and example queries per table.
- Read `references/storage-configuration.md` for multi-disk/volume/policy XML, TTL tiering,
  S3/Azure/encrypted/web disk types, filesystem cache parameters, and storage monitoring.
- Read `references/troubleshooting-playbooks.md` for step-by-step diagnosis SQL for
  TOO_MANY_PARTS, MEMORY_LIMIT_EXCEEDED, read-only replicas, detached parts, query overload,
  and installation/startup issues.

## Sources

- https://clickhouse.com/docs/concepts/features/configuration/server-config/configuration-files
- https://clickhouse.com/docs/operations/server-configuration-parameters/settings
- https://clickhouse.com/docs/reference/settings/server-settings/settings/background
- https://clickhouse.com/docs/reference/settings/server-settings/settings/max-server-memory-usage
- https://clickhouse.com/docs/reference/settings/server-settings/settings/max-concurrent
- https://clickhouse.com/docs/reference/settings/server-settings/settings/mark-cache
- https://clickhouse.com/docs/reference/settings/server-settings/settings/query
- https://clickhouse.com/docs/concepts/features/configuration/settings/overview
- https://clickhouse.com/docs/concepts/features/configuration/settings/settings-profiles
- https://clickhouse.com/docs/concepts/features/configuration/settings/constraints-on-settings
- https://clickhouse.com/docs/concepts/features/configuration/settings/permissions-for-queries
- https://clickhouse.com/docs/operations/system-tables
- https://clickhouse.com/docs/operations/monitoring
- https://clickhouse.com/docs/interfaces/prometheus
- https://clickhouse.com/docs/interfaces/http
- https://clickhouse.com/docs/sql-reference/statements/system
- https://clickhouse.com/docs/guides/oss/update
- https://clickhouse.com/docs/concepts/features/interfaces/client
- https://clickhouse.com/docs/knowledgebase/exception-too-many-parts
- https://clickhouse.com/docs/knowledgebase/memory-limit-exceeded-for-query
- https://clickhouse.com/docs/concepts/features/configuration/server-config/storing-data
