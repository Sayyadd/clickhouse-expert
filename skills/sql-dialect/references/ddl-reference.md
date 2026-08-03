# DDL reference: CREATE and ALTER details

Contents:
1. [CREATE DATABASE](#1-create-database)
2. [CREATE TABLE forms](#2-create-table-forms)
3. [Column modifiers, constraints, codecs](#3-column-modifiers-constraints-codecs)
4. [CREATE VIEW / MATERIALIZED VIEW / DICTIONARY / FUNCTION](#4-create-view--materialized-view--dictionary--function)
5. [ALTER overview and mutations](#5-alter-overview-and-mutations)
6. [ALTER COLUMN](#6-alter-column)
7. [UPDATE / DELETE: mutations vs lightweight](#7-update--delete-mutations-vs-lightweight)
8. [ALTER PARTITION](#8-alter-partition)
9. [ALTER: TTL, INDEX, PROJECTION, CONSTRAINT, SETTING, ORDER BY, COMMENT, VIEW](#9-alter-ttl-index-projection-constraint-setting-order-by-comment-view)
10. [DROP / UNDROP / TRUNCATE / RENAME / EXCHANGE](#10-drop--undrop--truncate--rename--exchange)

## 1. CREATE DATABASE

```sql
CREATE DATABASE [IF NOT EXISTS] db [ON CLUSTER cluster]
[ENGINE = engine(...)] [SETTINGS ...] [COMMENT 'text']
```

Engine defaults to `Atomic`; documented alternatives: MySQL, PostgreSQL,
MaterializedPostgreSQL, Replicated, SQLite. `lazy_load_tables = 1` loads tables on first access
(engine shows as `TableProxy` in system.tables until touched; Atomic/Ordinary only; views and
MVs always load immediately).

## 2. CREATE TABLE forms

```sql
CREATE TABLE [IF NOT EXISTS] [db.]t [ON CLUSTER cluster]
(
    name1 [type1] [NULL|NOT NULL] [DEFAULT|MATERIALIZED|EPHEMERAL|ALIAS expr1]
        [COMMENT '...'] [CODEC(...)] [STATISTICS(...)] [TTL expr] [PRIMARY KEY] [SETTINGS (...)],
    ...
    INDEX idx expr TYPE type(...) [GRANULARITY v],
    PROJECTION p (SELECT <cols> [GROUP BY] [ORDER BY])
) ENGINE = MergeTree()
ORDER BY expr                -- required for MergeTree
[PARTITION BY expr]
[PRIMARY KEY expr]           -- defaults to ORDER BY
[SAMPLE BY expr]             -- must be part of the primary key
[TTL expr [DELETE|TO DISK 'x'|TO VOLUME 'x'] [WHERE cond] [GROUP BY keys SET v = agg(v)]]
[SETTINGS name = value, ...]
[COMMENT 'text']             -- must follow storage clauses (PARTITION BY/ORDER BY/SETTINGS)
```

Other forms:

```sql
CREATE TABLE t2 AS t1 [ENGINE = e];        -- clone schema, no data
CREATE TABLE t2 CLONE AS t1 [ENGINE = e];  -- schema + attach all partitions from t1
CREATE TABLE t AS table_function();        -- schema from a table function
CREATE TABLE t [(cols)] ENGINE = e AS SELECT ...;
{CREATE [OR REPLACE] | REPLACE} TABLE t ...;   -- atomic replace; Atomic/Replicated DBs only;
                                               -- REPLACE on a non-existent table errors
CREATE [OR REPLACE] TEMPORARY TABLE [IF NOT EXISTS] t (cols) [ENGINE = e];
```

Temporary tables: session lifetime, Memory engine by default, no database qualifier, no
ON CLUSTER, shadow same-named permanent tables, are shipped to remote servers in distributed
queries.

PRIMARY KEY can be declared inside the column list or after ENGINE — not both.

## 3. Column modifiers, constraints, codecs

- `NULL` / `NOT NULL` — `INT NULL` == `Nullable(INT)`; conflicting with an already-Nullable type
  raises an exception.
- `DEFAULT expr` — computed when the column is omitted from INSERT; included in `SELECT *`.
- `MATERIALIZED expr` — always computed on insert; cannot be specified in INSERT; excluded from
  `SELECT *` (invariant: `SELECT *` output can be re-inserted); include with
  `asterisk_include_materialized_columns = 1`.
- `EPHEMERAL [expr]` — not stored, not selectable; only feeds other columns' default
  expressions; skipped by inserts without an explicit column list.
- `ALIAS expr` — not stored, cannot be inserted; computed at query time; excluded from
  `SELECT *`; include with `asterisk_include_alias_columns = 1`.

Constraints:

```sql
CONSTRAINT c1 CHECK boolean_expr,      -- validated per INSERT row; violation = exception
CONSTRAINT c2 ASSUME length(name) = name_len   -- optimizer hint only, NOT enforced
```

Many CHECK constraints can hurt INSERT throughput. Wrong ASSUME assumptions produce wrong
results.

Compression codecs (`CODEC(...)`, chainable, e.g. `CODEC(Delta, ZSTD)`):

| Codec | Notes |
|---|---|
| NONE | no compression |
| LZ4 | default in self-managed builds; fast |
| LZ4HC[(level)] | levels 1-12, default 9 |
| ZSTD[(level)] | levels 1-22, default 1 |
| ZXC[(level)] | asymmetric; levels 1-7, default 3 |
| Delta(bytes) | stores differences |
| DoubleDelta(bytes) | delta-of-deltas; time series |
| GCD() | divide by greatest common divisor |
| Gorilla(bytes) | XOR compression for float sequences |
| ALP[variant] | experimental adaptive float compression |
| FPC(level, float_size) | predictive float compression |
| T64 | strips unused high bits of integers |
| SZ3 | experimental lossy, error-bounded |
| 'AES-128-GCM-SIV', 'AES-256-GCM-SIV' | encryption; end of the pipeline only |

```sql
CREATE TABLE codec_example
(
    dt Date CODEC(ZSTD),
    ts DateTime CODEC(LZ4HC),
    float_value Float32 CODEC(NONE),
    double_value Float64 CODEC(LZ4HC(9)),
    value Float32 CODEC(Delta, ZSTD)
) ENGINE = <Engine>;
```

Column TTL can only be specified for MergeTree-family tables. Engine selection and
ORDER BY/PARTITION BY design: `clickhouse-expert:schema-design` skill.

## 4. CREATE VIEW / MATERIALIZED VIEW / DICTIONARY / FUNCTION

```sql
CREATE [OR REPLACE] VIEW [IF NOT EXISTS] [db.]v [(alias1, ...)] [ON CLUSTER c]
[DEFINER = {user | CURRENT_USER}] [SQL SECURITY {DEFINER | INVOKER | NONE}]
AS SELECT ... [COMMENT 'text'];
```

Normal views store no data — querying runs the underlying SELECT as a subquery. Parameterized
views (`WHERE Column1 = {column1:datatype1}`) are used like table functions:
`SELECT * FROM view(column1 = value1)`. `SQL SECURITY INVOKER` requires the querying user to
have SELECT on underlying tables; DEFINER moves that to the creator; NONE is deprecated.
`CREATE TEMPORARY VIEW v AS SELECT ...` — session-scoped, no OR REPLACE/ON CLUSTER/db qualifier.

```sql
CREATE MATERIALIZED VIEW [IF NOT EXISTS] [db.]mv
[TO [db.]dest [(columns)]] [ENGINE = engine] [POPULATE]
[REFRESH EVERY|AFTER interval [OFFSET interval] [RANDOMIZE FOR interval]
 [DEPENDS ON [db.]name, ...] [APPEND] [EMPTY]]
[DEFINER = ...] [SQL SECURITY DEFINER | NONE]
AS SELECT ...;
```

Inserts into the source trigger the MV transform; destination insertion maps by column **name**;
aggregation applies only to newly inserted batches. Refreshables: `REFRESH EVERY 1 DAY`
(midnight UTC), `REFRESH AFTER 30 MINUTE` (after previous completion); APPEND inserts without
replacing; DEPENDS ON chains refresh cycles. Window views are deprecated/experimental. Full MV
design: `clickhouse-expert:materialized-views` skill.

```sql
CREATE [OR REPLACE] DICTIONARY [IF NOT EXISTS] [db.]d [ON CLUSTER c]
( key1 type [DEFAULT|EXPRESSION expr] [IS_OBJECT_ID],
  attr type [DEFAULT|EXPRESSION expr] [HIERARCHICAL|INJECTIVE] )
PRIMARY KEY key1
SOURCE(SOURCE_NAME(param value ...))
LAYOUT(LAYOUT_NAME(...))
LIFETIME({MIN min MAX max | max})
SETTINGS(...) COMMENT '...';
```

Cloud supports DDL dictionaries only (no config-file dictionaries). Layouts/sources:
`clickhouse-expert:dictionaries-udfs` skill.

```sql
CREATE [OR REPLACE] FUNCTION name [ON CLUSTER c] AS (params) -> expression;
CREATE FUNCTION linear_equation AS (x, k, b) -> k*x + b;
CREATE FUNCTION parity_str AS (n) -> if(n % 2, 'odd', 'even');
```

Restrictions: name must be unique among UDFs and system functions; no recursion; all variables
must be in the parameter list.

`CREATE NAMED COLLECTION name AS key = 'value' [[NOT] OVERRIDABLE], ...` — reusable credential/
parameter bundles (not in Cloud). Access entities (`CREATE USER/ROLE/ROW POLICY/QUOTA/SETTINGS
PROFILE`): `clickhouse-expert:security-access` skill.

## 5. ALTER overview and mutations

ALTER categories: COLUMN, PARTITION, DELETE, UPDATE, ORDER BY, SAMPLE BY, INDEX, PROJECTION,
CONSTRAINT, TTL, STATISTICS, SETTING, APPLY DELETED MASK, APPLY PATCHES, MODIFY QUERY (MVs),
access entities, comments, NAMED COLLECTION. Most require \*MergeTree, Merge, or Distributed
engines.

Mutations (`UPDATE`, `DELETE`, `MATERIALIZE ...`) are asynchronous background processes that
rewrite whole data parts: ordered by creation, don't block INSERTs, tracked in
`system.mutations`, irreversible (only `KILL MUTATION` for stuck ones). Synchronization:
`mutations_sync` (mutations), `alter_sync` (metadata-only ALTERs),
`replication_wait_for_inactive_replica_timeout` (with `alter_sync = 2`).

Blocking pitfall: "The ALTER query blocks all reads and writes for the table" — it waits for
running SELECTs, and new queries wait for the ALTER.

## 6. ALTER COLUMN

```sql
ALTER TABLE [db].t [ON CLUSTER c]
  ADD COLUMN [IF NOT EXISTS] name [type] [default_expr] [codec] [AFTER col | FIRST],
  DROP COLUMN [IF EXISTS] name,
  RENAME COLUMN [IF EXISTS] name TO new_name,
  CLEAR COLUMN [IF EXISTS] name IN PARTITION p,
  COMMENT COLUMN [IF EXISTS] name 'text',
  MODIFY COLUMN [IF EXISTS] name [type] [default_expr] [codec] [TTL] [settings] [AFTER col | FIRST],
  MODIFY COLUMN name REMOVE {DEFAULT|ALIAS|MATERIALIZED|CODEC|COMMENT|TTL|SETTINGS},
  MODIFY COLUMN name MODIFY SETTING s = v | RESET SETTING s,
  MODIFY COLUMN enum_col ADD ENUM VALUES ('Name' [= number], ...),
  MATERIALIZE COLUMN col [IN PARTITION p | IN PARTITION ID 'id'];
```

- ADD only changes metadata — missing values are filled with defaults on read; on-disk data
  appears after merges. DROP deletes column files — near-instant; columns referenced by MVs
  cannot be dropped. RENAME is metadata-only; ORDER BY/PRIMARY KEY columns cannot be renamed
  (SQL Error 524).
- Type change is the only heavy action (rewrites data files; conversion is applied as if by
  toType functions). Reordering with FIRST/AFTER requires re-stating the type.
- Nullable → non-Nullable requires zero NULLs, otherwise reads fail; recover by killing the
  mutation and reverting to Nullable.
- `MATERIALIZE COLUMN` backfills DEFAULT/MATERIALIZED expressions (a mutation). Version note:
  < v24.2 rewrites all rows for both; >= v24.2 rewrites all rows for MATERIALIZED but for
  DEFAULT preserves explicitly inserted values. Sort-key columns cannot be materialized.
- Nested limitations: add/remove individual `name.nested_name Array(T)` columns, not whole
  structures; renames may change only the suffix (`a.b` → `a.c` OK, `a.b` → `b.d` not).
- Primary/sampling key columns cannot be deleted; key-column type changes are allowed only when
  data is unmodified (e.g. adding enum values, DateTime → UInt32). Fallback: new table +
  `INSERT SELECT` + `RENAME` swap.

## 7. UPDATE / DELETE: mutations vs lightweight

```sql
-- Heavy mutations (rewrite matching parts)
ALTER TABLE [db.]t [ON CLUSTER c] UPDATE col = expr, ... [IN PARTITION p] WHERE filter_expr;
ALTER TABLE [db.]t [ON CLUSTER c] DELETE WHERE filter_expr;

-- Lightweight delete: hidden _row_exists mask; SELECTs become PREWHERE _row_exists
DELETE FROM [db.]t [ON CLUSTER c] [IN PARTITION p] WHERE expr;

-- Lightweight update: patch parts holding only updated rows/columns
UPDATE [db.]t [ON CLUSTER c] SET col = expr, ... [IN PARTITION p] WHERE filter_expr;

-- Force physical removal of lightweight-deleted rows
ALTER TABLE [db].t APPLY DELETED MASK [IN PARTITION p];  -- = DELETE WHERE _row_exists = 0
```

- `filter_expr` must be UInt8; primary-key and partition-key columns cannot be updated.
- Lightweight DELETE blocks until rows are marked (`lightweight_deletes_sync` to background it);
  avoid for massive deletes (use TRUNCATE/DROP PARTITION), many parts, compact parts, expensive
  WHERE, congested mutation queues. Tables with projections need
  `lightweight_mutation_projection_mode`. Permission: `GRANT ALTER DELETE ON db.table TO user`.
- Lightweight UPDATE: values visible immediately; materialization deferred to merges; patch
  parts add ~40 bytes/row overhead; best for <= ~10% of the table; frequent tiny updates risk
  "too many parts"; skipping indexes don't apply to patched columns; projections stop working
  while patch parts exist. Requires `enable_block_number_column` + `enable_block_offset_column`.
- Choosing: lightweight DELETE for frequent targeted removals; `ALTER ... DELETE` when immediate
  physical deletion is required; `DROP PARTITION` for whole ranges.

## 8. ALTER PARTITION

```sql
ALTER TABLE t DETACH PARTITION|PART p          -- move to detached/
ALTER TABLE t DROP PARTITION|PART p            -- tag inactive; removed in ~10 min
ALTER TABLE t DROP DETACHED PARTITION|PART ALL|p
ALTER TABLE t FORGET PARTITION p               -- drop empty-partition metadata in ZooKeeper
ALTER TABLE t ATTACH PARTITION|PART p          -- restore from detached/
ALTER TABLE t2 ATTACH PARTITION p FROM t1      -- copy (source keeps data)
ALTER TABLE t2 REPLACE PARTITION p FROM t1     -- copy + replace, atomic
ALTER TABLE t1 MOVE PARTITION p TO TABLE t2    -- transfer (source loses data)
ALTER TABLE t CLEAR COLUMN c IN PARTITION p    -- reset column to defaults
ALTER TABLE t CLEAR INDEX i IN PARTITION p
ALTER TABLE t FREEZE [PARTITION p] [WITH NAME 'backup']   -- hardlink backup, online
ALTER TABLE t UNFREEZE [PARTITION p] WITH NAME 'backup'
ALTER TABLE t FETCH PARTITION|PART p FROM 'zk-path'       -- download from another server
ALTER TABLE t MOVE PARTITION|PART p TO DISK|VOLUME 'name'
```

Partition expression: values from `system.parts.partition`; keyword `ALL` (DROP/DETACH/ATTACH
only); a tuple `tuple(toYYYYMM(toDate('2019-01-25')))`; `PARTITION ID '201901'`; part names for
ATTACH/DROP DETACHED. Cross-table ops require identical structure, partition key, ORDER BY,
primary key, storage policy, and destination indices/projections superset. Most partition ops
replicate; FREEZE and MOVE do not. Operational workflows: `clickhouse-expert:data-management`
skill.

## 9. ALTER: TTL, INDEX, PROJECTION, CONSTRAINT, SETTING, ORDER BY, COMMENT, VIEW

```sql
ALTER TABLE t MODIFY TTL ttl_expression;
ALTER TABLE t REMOVE TTL;                    -- force cleanup: OPTIMIZE TABLE t FINAL

ALTER TABLE t ADD INDEX [IF NOT EXISTS] name expr TYPE type [GRANULARITY v] [FIRST|AFTER n];
ALTER TABLE t DROP INDEX [IF EXISTS] name;
ALTER TABLE t MATERIALIZE INDEX [IF EXISTS] name [IN PARTITION p];   -- mutation
ALTER TABLE t CLEAR INDEX [IF EXISTS] name [IN PARTITION p];

ALTER TABLE t ADD PROJECTION [IF NOT EXISTS] p (SELECT <cols> [WHERE e] [GROUP BY] [ORDER BY])
  [WITH SETTINGS (index_granularity = ...)];
ALTER TABLE t DROP|MATERIALIZE|CLEAR PROJECTION [IF EXISTS] p [IN PARTITION p];

ALTER TABLE t ADD CONSTRAINT [IF NOT EXISTS] c {CHECK|ASSUME} expr;
ALTER TABLE t MODIFY CONSTRAINT [IF EXISTS] c {CHECK|ASSUME} expr;   -- in-place replace
ALTER TABLE t DROP CONSTRAINT [IF EXISTS] c;
-- Pitfall: "Constraint check will not be executed on existing data if it was added or modified."

ALTER TABLE t MODIFY SETTING max_part_loading_threads = 8, max_parts_in_total = 50000;
ALTER TABLE t RESET SETTING max_part_loading_threads;

ALTER TABLE t MODIFY ORDER BY new_expression;
-- metadata-only; primary key unchanged; only columns ADDed in the SAME ALTER (no defaults)
-- may be added to the sorting key

ALTER TABLE t MODIFY COMMENT 'text';   -- 23.9+; per-replica on replicated tables; '' removes

ALTER TABLE mv MODIFY QUERY SELECT ...;   -- works with TO-clause MVs; only new inserts use it
ALTER TABLE mv MODIFY REFRESH EVERY|AFTER ... ;  -- replaces all refresh params at once
```

Projections create an internal hidden table (extra IO/disk). ADD/DROP/CLEAR of indexes and
projections are lightweight metadata operations; MATERIALIZE (and projection DROP per docs) are
mutations. MVs: `MODIFY SETTING` unsupported; APPEND cannot be added/removed; refresh status in
`system.view_refreshes`.

## 10. DROP / UNDROP / TRUNCATE / RENAME / EXCHANGE

```sql
DROP DATABASE [IF EXISTS] db [ON CLUSTER c] [SYNC];
DROP [TEMPORARY] TABLE [IF EXISTS] [IF EMPTY] [db.]t1[, t2] [ON CLUSTER c] [SYNC];
DROP USER|ROLE|DICTIONARY|VIEW|FUNCTION|QUOTA|... [IF EXISTS] name;
UNDROP TABLE [db.]t [UUID '<uuid>'] [ON CLUSTER c];
TRUNCATE TABLE [IF EXISTS] [db.]t [ON CLUSTER c] [SYNC];
TRUNCATE [ALL] TABLES FROM [IF EXISTS] db [LIKE|ILIKE|NOT LIKE '<pattern>'] [ON CLUSTER c];
TRUNCATE DATABASE [IF EXISTS] db [ON CLUSTER c];
RENAME [DATABASE|TABLE|DICTIONARY] a TO b [, c TO d] [ON CLUSTER c];
EXCHANGE TABLES [db0.]a AND [db1.]b [ON CLUSTER c];
EXCHANGE DICTIONARIES [db0.]a AND [db1.]b;
```

- Multi-table DROP is not atomic. `SYNC` = immediate deletion without delay.
- UNDROP: 23.3+, Atomic databases, within `database_atomic_delay_before_drop_table_sec`
  (default 8 minutes); dropped tables listed in `system.dropped_tables`; MVs without TO need
  their inner table undropped too.
- TRUNCATE unsupported for View/File/URL/Buffer/Null engines; TRUNCATE DATABASE removes the
  tables themselves and is not supported for Replicated databases (DROP + CREATE instead).
- RENAME can move tables between databases on the same filesystem; multi-rename is not atomic.
- EXCHANGE swaps names atomically (Atomic and Shared database engines only); multiple pairs are
  exchanged sequentially, not atomically.

Sources: https://clickhouse.com/docs/sql-reference/statements/create/table,
create/database, create/view, create/dictionary, create/function, create/named-collection,
https://clickhouse.com/docs/sql-reference/statements/alter (+ column, update, delete, partition,
ttl, skipping-index, projection, constraint, setting, order-by, comment, view,
apply-deleted-mask), https://clickhouse.com/docs/sql-reference/statements/delete, /update,
/drop, /undrop, /truncate, /rename, /exchange,
https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree
