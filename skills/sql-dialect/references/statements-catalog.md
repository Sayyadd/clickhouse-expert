# Statements catalog: OPTIMIZE, KILL, SYSTEM, SHOW, introspection, session, EXPLAIN

Contents:
1. [OPTIMIZE TABLE](#1-optimize-table)
2. [KILL QUERY / KILL MUTATION](#2-kill-query--kill-mutation)
3. [SYSTEM command catalog](#3-system-command-catalog)
4. [SHOW statements](#4-show-statements)
5. [DESCRIBE / EXISTS / USE / SET / SET ROLE / CHECK TABLE](#5-describe--exists--use--set--set-role--check-table)
6. [ATTACH and DETACH](#6-attach-and-detach)
7. [EXPLAIN](#7-explain)
8. [GRANT / REVOKE grammar](#8-grant--revoke-grammar)
9. [Distributed DDL (ON CLUSTER)](#9-distributed-ddl-on-cluster)

## 1. OPTIMIZE TABLE

```sql
OPTIMIZE TABLE [db.]t [ON CLUSTER c] [PARTITION p | PARTITION ID 'id'] [FINAL | FORCE]
[DEDUPLICATE [BY expression]]
```

- Unscheduled merge. Engines: MergeTree family (including MVs) and Buffer.
- FINAL/FORCE merges even a single part (interacts with `optimize_skip_merged_partitions`).
- DEDUPLICATE forms: bare (all columns identical), `BY *` (all except MATERIALIZED/ALIAS),
  `BY col_list`, `BY * EXCEPT cols`, `BY COLUMNS('regex')`.
- Settings: `optimize_throw_if_noop`, `alter_sync` (1 = current replica, 2 = all replicas),
  `replication_wait_for_inactive_replica_timeout`.
- Warnings: "OPTIMIZE can't fix the Too many parts error"; docs recommend against routine
  `OPTIMIZE TABLE ... FINAL`. DRY RUN mode merges to a temporary location, validates, and
  discards.

## 2. KILL QUERY / KILL MUTATION

```sql
KILL QUERY [ON CLUSTER c] WHERE <cond over system.processes> [SYNC|ASYNC|TEST] [FORMAT fmt];
KILL MUTATION WHERE <cond over system.mutations> [TEST] [FORMAT fmt];
```

- ASYNC (default) returns immediately; SYNC waits and reports a `kill_status` per process
  (`finished`, `waiting`, ...); TEST validates permissions and shows what would be killed.
- Read-only users can only stop their own queries. Use ON CLUSTER to kill on all replicas.
- KILL MUTATION: "Changes already made by the mutation are not rolled back." `is_killed = 1`
  does not guarantee finalization — a mutation may stay in limbo behind other long mutations.

## 3. SYSTEM command catalog

Dictionaries and functions:
```
SYSTEM RELOAD EMBEDDED DICTIONARIES
SYSTEM RELOAD DICTIONARIES [ON CLUSTER c] | SYSTEM RELOAD DICTIONARY [ON CLUSTER c] name
SYSTEM UNLOAD DICTIONARY name | SYSTEM UNLOAD DICTIONARIES
SYSTEM RELOAD MODELS [ON CLUSTER c] | SYSTEM RELOAD MODEL [ON CLUSTER c] <path>
SYSTEM RELOAD FUNCTIONS [ON CLUSTER c] | SYSTEM RELOAD FUNCTION [ON CLUSTER c] name
```

Config and users:
```
SYSTEM RELOAD ASYNCHRONOUS METRICS [ON CLUSTER c]
SYSTEM RELOAD CONFIG [ON CLUSTER c]
SYSTEM RELOAD USERS [ON CLUSTER c]
```

Caches (`CLEAR` and `DROP` are interchangeable where shown):
```
SYSTEM CLEAR|DROP DNS CACHE | MARK CACHE | PRIMARY INDEX CACHE | ICEBERG METADATA CACHE
  | AVRO SCHEMA CACHE | PAIMON METADATA CACHE | POINT IN POLYGON CACHE | TEXT INDEX CACHES
  | INDEX MARK CACHE | INDEX UNCOMPRESSED CACHE | MMAP CACHE | PAGE CACHE
  | VECTOR SIMILARITY INDEX CACHE | CONNECTIONS CACHE | S3 CLIENT CACHE | UNCOMPRESSED CACHE
  | COMPILED EXPRESSION CACHE | QUERY CONDITION CACHE | ENCRYPTION HEADERS CACHE
SYSTEM DROP PARQUET METADATA CACHE
SYSTEM CLEAR QUERY CACHE [TAG '<tag>']
SYSTEM CLEAR|DROP FORMAT SCHEMA CACHE [FOR Protobuf/Files]
SYSTEM CLEAR|DROP FILESYSTEM CACHE [ON CLUSTER c]
SYSTEM CLEAR|DROP DISK METADATA CACHE <disk>
SYSTEM CLEAR|DROP DISTRIBUTED CACHE [CONNECTIONS | 'server_id']
SYSTEM PREWARM MARK CACHE [ON CLUSTER c] [db.]t
SYSTEM PREWARM PRIMARY INDEX CACHE [ON CLUSTER c] [db.]t
```

Logs, server, listeners:
```
SYSTEM FLUSH LOGS [ON CLUSTER c] [log_name|[db.table]] [, ...]
SYSTEM SYNC FILESYSTEM CACHE ['<cache_name>']
SYSTEM SHUTDOWN | SYSTEM KILL
SYSTEM STOP|START LISTEN [ON CLUSTER c] [protocol_specification]
```

Distributed tables:
```
SYSTEM STOP DISTRIBUTED SENDS [db.]dist_table [ON CLUSTER c]
SYSTEM FLUSH DISTRIBUTED [db.]dist_table [ON CLUSTER c] [SETTINGS ...]
SYSTEM START DISTRIBUTED SENDS [db.]dist_table [ON CLUSTER c]
```

MergeTree management:
```
SYSTEM STOP|START MERGES [ON CLUSTER c] [ON VOLUME <vol> | [db.]t]
SYSTEM STOP|START TTL MERGES [ON CLUSTER c] [[db.]t]
SYSTEM STOP|START MOVES [ON CLUSTER c] [[db.]t]
SYSTEM UNFREEZE WITH NAME <backup_name>
SYSTEM WAIT LOADING PARTS [ON CLUSTER c] [db.]t
SYSTEM LOAD|UNLOAD PRIMARY KEY [[db.]t]
```

Replication (details in the `clickhouse-expert:replication-sharding` skill):
```
SYSTEM STOP|START FETCHES [ON CLUSTER c] [[db.]t]
SYSTEM STOP|START REPLICATED SENDS [ON CLUSTER c] [[db.]t]
SYSTEM STOP|START REPLICATION QUEUES [ON CLUSTER c] [[db.]t]
SYSTEM STOP|START PULLING REPLICATION LOG [ON CLUSTER c] [[db.]t]
SYSTEM SYNC REPLICA [ON CLUSTER c] [db.]t [IF EXISTS] [STRICT | LIGHTWEIGHT | PULL]
SYSTEM SYNC DATABASE REPLICA repl_db
SYSTEM RESTART REPLICA [ON CLUSTER c] [db.]t | SYSTEM RESTART REPLICAS
SYSTEM RESTORE REPLICA [db.]t [ON CLUSTER c] | SYSTEM RESTORE DATABASE REPLICA repl_db
SYSTEM DROP REPLICA 'name' [FROM TABLE db.t | FROM DATABASE db | FROM ZKPATH '/path']
SYSTEM DROP DATABASE REPLICA 'name' [FROM SHARD 'shard'] [FROM DATABASE db | FROM ZKPATH '/path']
SYSTEM SYNC FILE CACHE [ON CLUSTER c]
```

Refreshable materialized views:
```
SYSTEM STOP|START|PAUSE VIEW [db.]v      SYSTEM STOP|START|PAUSE VIEWS
SYSTEM STOP|START REPLICATED VIEW [db.]v
SYSTEM REFRESH|WAIT|CANCEL VIEW [db.]v
```

Other: `SYSTEM FLUSH OBJECT STORAGE QUEUE [db.]t PATH 'path'`; instrumentation
`SYSTEM INSTRUMENT ADD 'func' LOG|SLEEP|PROFILE ...` / `SYSTEM INSTRUMENT REMOVE ...`.

## 4. SHOW statements

```sql
SHOW [CREATE] TABLE|TEMPORARY TABLE|DICTIONARY|VIEW|DATABASE [db.]name [INTO OUTFILE f] [FORMAT fmt];
SHOW DATABASES [[NOT] LIKE|ILIKE '<pattern>'] [LIMIT N];
SHOW [FULL] [TEMPORARY] TABLES [{FROM|IN} db] [[NOT] LIKE|ILIKE '<pattern>'] [LIMIT N];
SHOW [EXTENDED] [FULL] COLUMNS {FROM|IN} t [{FROM|IN} db]
  [{[NOT] {LIKE|ILIKE} '<pattern>' | WHERE <expr>}] [LIMIT N];
SHOW DICTIONARIES [FROM db] [LIKE '<pattern>'] [LIMIT N];
SHOW [EXTENDED] {INDEX|INDEXES|INDICES|KEYS} {FROM|IN} t [{FROM|IN} db] [WHERE <expr>];
SHOW PROCESSLIST;
SHOW GRANTS [FOR user1 [, user2]] [WITH IMPLICIT] [FINAL];
SHOW CLUSTER '<name>';   SHOW CLUSTERS [[NOT] LIKE|ILIKE '<pattern>'] [LIMIT N];
SHOW [CHANGED] SETTINGS LIKE|ILIKE <name>;
SHOW MERGES [[NOT] LIKE|ILIKE '<table_pattern>'] [LIMIT N];
SHOW FUNCTIONS [LIKE|ILIKE '<pattern>'];
SHOW ENGINES;
```

Also documented: `SHOW CREATE USER|ROLE|ROW POLICY|QUOTA|SETTINGS PROFILE`, `SHOW USERS`,
`SHOW ROLES`, `SHOW PROFILES`, `SHOW POLICIES`, `SHOW QUOTAS`, `SHOW ACCESS`,
`SHOW [CURRENT] QUOTA`, `SHOW SETTING <name>`, `SHOW FILESYSTEM CACHES`. Secrets in
`SHOW CREATE` require `display_secrets_in_show_and_select` plus the matching privilege.

## 5. DESCRIBE / EXISTS / USE / SET / SET ROLE / CHECK TABLE

```sql
DESC|DESCRIBE TABLE [db.]t [INTO OUTFILE f] [FORMAT fmt];
```

Returns per column: `name`, `type`, `default_type` (DEFAULT/MATERIALIZED/ALIAS or empty),
`default_expression`, `comment`, `codec_expression`, `ttl_expression`, `is_subcolumn`.
Nested structures appear as dot-prefixed columns; `describe_include_subcolumns` shows internal
subcolumns. Works on subqueries and table functions: `DESCRIBE SELECT 1 FORMAT TSV;`

```sql
EXISTS [TEMPORARY] [TABLE|DICTIONARY|DATABASE] [db.]name;   -- UInt8 0/1
USE [DATABASE] db;    -- session concept; unavailable over HTTP
SET param = value;    -- session-scoped; cannot change server settings
SET profile = 'profile-name-from-the-settings-file';
SET force_index_by_date;              -- boolean shorthand = 1
SET TIME ZONE 'UTC';                  -- PostgreSQL-compatible alias for session_timezone
SET param_id = 42;  SELECT * FROM users WHERE id = {id: UInt32};   -- query parameters

SET ROLE {DEFAULT | NONE | role [,...] | ALL | ALL EXCEPT role [,...]};
SET DEFAULT ROLE {NONE | role [,...] | ALL | ALL EXCEPT role [,...]} TO {user|CURRENT_USER} [,...];

CHECK TABLE t [PARTITION p | PART name] [FORMAT fmt]
[SETTINGS check_query_single_value_result = (0|1)];
```

CHECK TABLE: with `check_query_single_value_result = 0` returns per-part `part_path` /
`is_passed` / `message`; with 1 a single `result` column. Engines: Log family and MergeTree
family. Warning: may read all table data (resource-intensive); missing checksum files are
recalculated.

## 6. ATTACH and DETACH

```sql
ATTACH TABLE|DICTIONARY|DATABASE [IF NOT EXISTS] [db.]name [ON CLUSTER c];
ATTACH TABLE name FROM 'path/to/data/' (col1 Type1, ...) ENGINE = File(TSV);
ATTACH TABLE name UUID '<uuid>' (col1 Type1, ...);      -- Atomic databases
ATTACH TABLE [db.]name AS [NOT] REPLICATED;             -- engine conversion; may need
                                                        -- SYSTEM RESTORE REPLICA / DROP REPLICA
DETACH TABLE|VIEW|DICTIONARY|DATABASE [IF EXISTS] [db.]name [ON CLUSTER c] [PERMANENTLY] [SYNC];
```

ATTACH assumes data is already in place — it only registers metadata. After DETACH the structure
is remembered, so plain `ATTACH TABLE name` works without repeating the schema. Without
PERMANENTLY, detached entities come back on server restart; permanently detached tables cannot
be DROPped, re-CREATEd under the same name, or replaced via RENAME until re-ATTACHed.
Cloud tip: use PERMANENTLY, otherwise tables reattach on cluster restart (e.g. upgrades).

## 7. EXPLAIN

```sql
EXPLAIN [AST | SYNTAX | QUERY TREE | PLAN | PIPELINE | ANALYZE | ESTIMATE | TABLE OVERRIDE | WHATIF]
    [setting = value, ...]
    [SELECT ... | tableFunction(...) [COLUMNS (...)] [ORDER BY ...] [PARTITION BY ...]]
    [FORMAT ...]
```

| Type | Purpose |
|---|---|
| AST | abstract syntax tree (any query type) |
| SYNTAX | query text after AST-level optimizations |
| QUERY TREE | query tree after Query Tree optimizations |
| PLAN | execution plan with step details |
| PIPELINE | execution pipeline (processors) |
| ANALYZE | executes the query, annotates the plan with runtime metrics |
| ESTIMATE | estimated rows, marks, parts to be read |
| TABLE OVERRIDE | validates table overrides on table-function schemas |
| WHATIF | estimates benefit of hypothetical skip indexes |

Per-type settings: PLAN (`header`, `description`, `indexes`, `projections`, `actions`,
`sorting`, `json`, `distributed`, `optimize`, ...), ANALYZE (adds `processors`), PIPELINE
(`header`, `graph`, `compact`), AST (`graph`), SYNTAX (`oneline`, `run_query_tree_passes`),
QUERY TREE (`run_passes`, `dump_tree`, `dump_ast`), WHATIF (`empirical`).
Interpreting plans and using EXPLAIN for tuning: `clickhouse-expert:query-optimization` skill.

## 8. GRANT / REVOKE grammar

```sql
GRANT [ON CLUSTER c] privilege[(column, ...)] [,...]
ON {db.table[*]|db[*].*|*.*|table[*]|*}
TO {user | role | CURRENT_USER} [,...]
[WITH GRANT OPTION] [WITH REPLACE OPTION];

GRANT [ON CLUSTER c] role [,...] TO {user | another_role | CURRENT_USER} [,...]
[WITH ADMIN OPTION] [WITH REPLACE OPTION];

REVOKE [ON CLUSTER c] privilege[(column, ...)] [,...]
ON {db.table|db.*|*.*|table|*}
FROM {user | CURRENT_USER} [,...] | ALL | ALL EXCEPT {user | CURRENT_USER} [,...];
```

WITH GRANT OPTION lets the recipient grant equal-or-narrower privileges; WITH ADMIN OPTION lets
them assign the role; WITH REPLACE OPTION replaces instead of appending. Revocation may use a
broader scope than the grant (partial revocation supported). Privilege model and RBAC design:
`clickhouse-expert:security-access` skill.

## 9. Distributed DDL (ON CLUSTER)

By default CREATE/DROP/ALTER/RENAME affect only the current server. `ON CLUSTER cluster` runs
them on every host in the cluster:

```sql
CREATE TABLE IF NOT EXISTS all_hits ON CLUSTER cluster
(p Date, i Int32) ENGINE = Distributed(cluster, default, hits);
```

Requires consistent cluster definitions on all hosts and ZooKeeper/Keeper connectivity.
"The local version of the query will eventually be executed on each host in the cluster, even if
some hosts are currently not available"; per-host execution order is preserved. Related
settings referenced by the docs: `distributed_ddl_task_timeout`, `distributed_ddl_output_mode`.

Sources: https://clickhouse.com/docs/sql-reference/statements/optimize, /kill, /system, /show,
/describe-table, /exists, /use, /set, /set-role, /check-table, /attach, /detach, /explain,
/grant, /revoke, https://clickhouse.com/docs/sql-reference/distributed-ddl
