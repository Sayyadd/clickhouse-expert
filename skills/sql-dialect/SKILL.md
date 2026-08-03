---
name: sql-dialect
description: ClickHouse SQL dialect reference - how ClickHouse SQL differs from standard SQL, the full SELECT clause set (PREWHERE, SAMPLE, FINAL, ARRAY JOIN, LIMIT BY, QUALIFY, ORDER BY WITH FILL, WITH TOTALS, GROUPING SETS), JOIN types (ANY/ALL/ASOF/SEMI/ANTI/PASTE/GLOBAL), CTEs and WITH RECURSIVE, IN vs GLOBAL IN, INSERT variants, CREATE/ALTER essentials, OPTIMIZE/KILL/SYSTEM/SHOW/EXPLAIN, and syntax fundamentals (identifiers, literals, operators, lambdas, query parameters). Use when writing or translating ClickHouse SQL, hitting dialect surprises (NULL handling, alias scoping, UNION ORDER BY), or looking up exact statement syntax.
---

# ClickHouse SQL Dialect

ClickHouse implements a rich SQL dialect with many non-standard clauses and deliberate
deviations from ANSI semantics. This skill is the statement-level reference: what differs from
standard SQL, the full SELECT clause grammar and execution order, every JOIN type, INSERT/CREATE/
ALTER essentials, and the catalog of other statements. For query performance (indexes, EXPLAIN
analysis, join tuning) use the `clickhouse-expert:query-optimization` skill. For the function
library use the `clickhouse-expert:functions-reference` skill.

## Quick differences from standard SQL

- `GROUP BY` and `DISTINCT` treat NULL as a value: `NULL == NULL`, NULLs collapse into one group.
- The `IN` operator treats any operation with NULL as 0 (rows with NULL never match). Standard
  semantics can be restored with `transform_null_in = 0`.
- `ORDER BY` default ordering: regular values, then `NaN`, then `NULL` last. `NULLS FIRST`
  reverses (NULL, NaN, values).
- `WHERE` needs a `UInt8` expression; `UInt8` columns act as booleans (`WHERE in_stock` works).
- `FROM` may precede `SELECT`: `FROM table SELECT *` is valid.
- Non-standard clauses: `PREWHERE`, `SAMPLE`, `ARRAY JOIN`, `LIMIT BY`, `WITH TOTALS`, `QUALIFY`,
  `INTO OUTFILE`, `FORMAT`, `SETTINGS`, plus `ASOF`/`ANY`/`SEMI`/`ANTI`/`PASTE` join types,
  negative and fractional `LIMIT` values, and MS-SQL-style `SELECT TOP n`.
- In `UNION`, `ORDER BY` and `LIMIT` apply per leg, not to the combined result — wrap the union
  in a subquery to sort/limit the whole thing.
- CTEs are **inlined and re-executed at each reference** by default (see WITH below).
- Aliases are global within a query/subquery and usable anywhere (including in `WHERE`).
- Keywords are unreserved; quote conflicting identifiers: `SELECT "FROM" FROM table_name`.
- SQL-standard keywords are case-insensitive; all other keywords and function names are
  case-sensitive.
- The `EXISTS` operator docs state references to outer-query tables/columns are not supported in
  its subquery; the compatibility FAQ separately claims SQL-1992 correlated subqueries. The docs
  conflict — treat correlated-subquery support as version-dependent and verify on your version.
- Claimed standards coverage (FAQ): SQL-2023 JSON, SQL-2003 window functions, SQL-1999 CTEs /
  recursive queries / ROLLUP / CUBE / GROUPING SETS / RBAC.

## SELECT: clause order and execution

```sql
[WITH expr_list(subquery)]
SELECT [DISTINCT [ON (col1, col2, ...)]] expr_list
[FROM [db.]table | (subquery) | table_function] [FINAL]
[SAMPLE sample_coeff]
[ARRAY JOIN ...]
[GLOBAL] [ANY|ALL|ASOF] [INNER|LEFT|RIGHT|FULL|CROSS] [OUTER|SEMI|ANTI] JOIN ... (ON ...)|(USING ...)
[PREWHERE expr]
[WHERE expr]
[GROUP BY expr_list] [WITH ROLLUP|WITH CUBE] [WITH TOTALS]
[HAVING expr]
[WINDOW window_expr_list]
[QUALIFY expr]
[ORDER BY expr_list] [WITH FILL] [FROM expr] [TO expr] [STEP expr] [INTERPOLATE [(expr_list)]]
[LIMIT [offset_value, ]n BY columns]
[LIMIT [n, ]m] [WITH TIES]
[SETTINGS ...]
[UNION ...]
[INTO OUTFILE filename [TRUNCATE] [COMPRESSION type [LEVEL level]]]
[FORMAT format]
```

Execution facts:

- All clauses are optional except the expression list after `SELECT`. Clauses execute in the
  order listed; `SELECT`/`DISTINCT` expressions are evaluated after all preceding clauses.
- `PREWHERE` runs before `WHERE`; JOIN runs before `WHERE` filtering and before aggregation;
  `DISTINCT` executes before `ORDER BY`; `QUALIFY` runs after window functions.
- Queries without `DISTINCT`/`GROUP BY`/`ORDER BY`/certain subqueries stream in O(1) RAM.
- Per-query settings: `SELECT ... SETTINGS optimize_read_in_order = 1` — applies to this query
  only. Boolean settings can be written bare (name alone = true).

### Clause cheat sheet

| Clause | What it does | Key facts |
|---|---|---|
| `WITH x AS (subquery)` | CTE | Inlined + re-executed per reference; results may differ between references |
| `WITH x AS MATERIALIZED (...)` | Materialized CTE | Executes once into a temp table; needs `enable_materialized_cte = 1` and `enable_analyzer = 1`; cannot combine with RECURSIVE |
| `WITH expr AS name` | Scalar alias | Reusable named expression |
| `WITH RECURSIVE` | Recursive CTE | Requires 24.3+ with analyzer enabled (`allow_experimental_analyzer` in 24.3-24.7) |
| `FINAL` | Merge-on-read | ReplacingMergeTree/Summing/Aggregating/Collapsing/VersionedCollapsing; slower, more memory; alternative: `SETTINGS final = 1` or argMax-style aggregation |
| `SAMPLE k` / `SAMPLE n` / `SAMPLE k OFFSET m` | Approximate reads | Needs MergeTree + `SAMPLE BY`; deterministic; extrapolate with `1/k` or `_sample_factor` |
| `ARRAY JOIN` / `LEFT ARRAY JOIN` | Expand arrays to rows | ARRAY JOIN drops empty-array rows; LEFT keeps them with defaults; multiple arrays = element-wise, not Cartesian |
| `PREWHERE` | Early column-pruning filter | \*MergeTree only; automatic via `optimize_move_to_prewhere`; runs before FINAL (can skew FINAL results) |
| `GROUP BY ... WITH ROLLUP/CUBE` | Subtotals | Also standard `ROLLUP(...)`/`CUBE(...)`/`GROUPING SETS (...)`; `GROUP BY ALL` groups by all non-aggregate SELECT expressions |
| `WITH TOTALS` | Extra totals row | Interaction with HAVING via `totals_mode` (default `before_having`) |
| `QUALIFY` | Filter window-function results | Runs after window evaluation; error if no window functions — use WHERE |
| `ORDER BY ... WITH FILL` | Gap filling | `FROM/TO/STEP/STALENESS` + `INTERPOLATE`; STEP defaults: 1.0 numeric, 1 day Date, 1 second DateTime |
| `ORDER BY col COLLATE 'tr'` | Locale-aware sort | Slow; recommended only for final sorting of few rows |
| `LIMIT n BY cols` | Top-n per group | Unrelated to LIMIT; both can appear; negative n takes from end; `LIMIT BY ALL` |
| `LIMIT` | Row cap | Negative = from end; fraction in (0,1) = percentage; `WITH TIES`; `OFFSET ... FETCH` also supported |
| `DISTINCT ON (a,b)` | One row per key combo | Dedup happens before ORDER BY |
| `INTO OUTFILE` | Client-side file export | clickhouse-client/clickhouse-local only, fails over HTTP; `APPEND`/`TRUNCATE`; compression by extension |
| `FORMAT name` | Output format | Defaults: HTTP + batch CLI = TabSeparated, interactive CLI = PrettyCompact |

### Dynamic column selection

`*` and `COLUMNS('re2_regexp')` / `COLUMNS(col1, col2)` matchers accept chained modifiers
`APPLY(func_or_lambda)`, `EXCEPT (cols)`, `REPLACE(expr AS col)`:

```sql
SELECT COLUMNS('.*_amount|fee|tax') EXCEPT(tolls_amount)
  REPLACE(total_amount*2 AS total_amount, mta_tax/1.1 AS mta_tax)
  APPLY(avg)
  APPLY(col -> round(col, 2));
```

## JOIN reference

```sql
FROM <left> [GLOBAL] [INNER|LEFT|RIGHT|FULL|CROSS] [OUTER|SEMI|ANTI|ANY|ALL|ASOF] JOIN <right>
(ON <expr_list>) | (USING <column_list>)
```

Omitted type = `INNER`. `NATURAL JOIN` (INNER/LEFT/RIGHT/FULL) joins on identically named columns.

| Type | Semantics |
|---|---|
| `INNER` / `LEFT` / `RIGHT` / `FULL [OUTER]` / `CROSS` | Standard semantics; comma-separated FROM sources = CROSS JOIN |
| `LEFT/RIGHT SEMI JOIN` | Allowlist on join keys — a filter, no Cartesian product |
| `LEFT/RIGHT ANTI JOIN` | Denylist on join keys |
| `LEFT/RIGHT/INNER ANY JOIN` | Disables the Cartesian product for standard types (at most one match per key on the relevant side); behavior depends on `any_join_distinct_right_table_keys` |
| `ASOF JOIN` / `LEFT ASOF JOIN` | Non-exact match on an ordered column (Int/UInt/Float/Date/DateTime/Decimal); closest-match operators `>`, `>=`, `<`, `<=`; hash and full_sorting_merge algorithms only; for hash join the ASOF column cannot be the only join column |
| `PASTE JOIN` | Positional horizontal concatenation; truncates to the shorter side |

Key semantics:

- `ON` join-key conditions must reference both tables with equality; extra conditions may use
  other operators but must reference only one side. `USING` columns appear once in the result.
- NULL join keys never match (`NULL != NULL`); use `isNotDistinctFrom()` to match NULLs.
- `join_use_nulls` decides whether unmatched cells become NULL or type defaults.
- Implicit join-key type conversion applies for INNER/LEFT/RIGHT/FULL.
- Distributed: plain `JOIN` computes the right table on each remote server; `GLOBAL JOIN`
  computes it once on the initiator and ships a temp table to every remote server (for RIGHT
  joins the left table is shipped instead).
- Multiple-JOIN limitations: `*` requires tables (not subqueries), no `PREWHERE`, no `USING`,
  no arbitrary expressions in ON/WHERE/GROUP BY — use aliases in an inner SELECT.
- Put the smaller table on the right. Join results are not cached between queries; for repeated
  dimension joins prefer dictionaries or the Join engine. Algorithm choice (`join_algorithm`:
  hash, parallel_hash, grace_hash, full_sorting_merge, partial_merge, direct, auto,
  prefer_partial_merge) and memory limits: see the `clickhouse-expert:query-optimization` skill.

## IN, GLOBAL IN, EXISTS

- Left side: column or tuple. Right side: constants, tuples, a table name (= `SELECT * FROM t`),
  or a subquery. Single indexed column + constant set uses the index.
- An IN subquery runs exactly once on a single server. For huge sets use a temp table or a
  `Set`-engine table instead of inline literals.
- Distributed: plain `IN` runs the subquery per shard against local data; `GLOBAL IN` runs it
  once and broadcasts a temp table to all remote servers. Add `DISTINCT` in the GLOBAL IN
  subquery — the temp table is not deduplicated. Limits: `max_rows_in_set`, `max_bytes_in_set`,
  `set_overflow_mode`.
- NULL: `IN` with NULL yields 0 (`transform_null_in = 0` restores standard semantics).
- Type conversion: right side converts to the left type like `accurateCastOrNull`
  (`'1' IN (SELECT 1)` works).
- `EXISTS(subquery)` returns 1/0; the operator page states outer-query references are not
  supported in the subquery.
- Quantified forms: `a = ANY (subquery)` → `in`; `a != ALL (subquery)` → `notIn`;
  array forms `expr = SOME(arr)` → `has(arr, expr)`, other operators map to
  `arrayExists`/`arrayAll` lambdas (`ANY` is excluded for arrays — clashes with the `any` aggregate).

## INSERT variants

```sql
INSERT INTO [db.]t [(c1, c2)] VALUES (v11, v12), (v21, v22);
INSERT INTO t (* EXCEPT(b)) VALUES (2, 2);
INSERT INTO [db.]t [(cols)] FORMAT format_name <data>;
INSERT INTO [db.]t [(cols)] SELECT ...;              -- mapped by POSITION, not name
INSERT INTO [db.]t FROM INFILE 'file*.csv' [COMPRESSION type] [FORMAT fmt];  -- client-side, globs OK
INSERT INTO TABLE FUNCTION table_func(...) ...;
```

- Omitted columns get `DEFAULT` expressions (or zeros/empty strings). The literal `DEFAULT`
  keyword works per value. `MATERIALIZED` columns cannot be inserted; `ALIAS` columns cannot
  receive values; `EPHEMERAL` columns are skipped without an explicit column list.
- `CHECK` constraints are validated per row; a violation aborts the query.
- `SETTINGS` must be placed before `FORMAT`. CTEs (`WITH`) are supported in INSERT.
- Performance: batch 100k+ rows, or enable `async_insert` for small frequent inserts. Deeper
  ingestion guidance: `clickhouse-expert:data-ingestion` skill.

## CREATE essentials

```sql
CREATE TABLE [IF NOT EXISTS] [db.]t [ON CLUSTER cluster]
(
    c1 Type [NULL|NOT NULL] [DEFAULT|MATERIALIZED|EPHEMERAL|ALIAS expr] [CODEC(...)] [TTL expr],
    INDEX idx expr TYPE type(...) [GRANULARITY v],
    CONSTRAINT name CHECK expr,
    PROJECTION p (SELECT ... [GROUP BY] [ORDER BY])
) ENGINE = MergeTree()
ORDER BY expr [PARTITION BY expr] [PRIMARY KEY expr] [SAMPLE BY expr] [TTL ...] [SETTINGS ...]
```

Column defaults:

- `DEFAULT expr` — computed when omitted from INSERT; included in `SELECT *`.
- `MATERIALIZED expr` — always computed on insert, cannot be inserted explicitly; hidden from
  `SELECT *` (show with `asterisk_include_materialized_columns = 1`).
- `ALIAS expr` — not stored, computed at query time; hidden from `SELECT *`
  (`asterisk_include_alias_columns = 1`).
- `EPHEMERAL [expr]` — not stored, not selectable; exists only to feed other columns' defaults.

Constraints: `CHECK` enforced per INSERT row; `ASSUME` is an optimizer hint only (wrong
assumptions give wrong results).

Other forms: `CREATE TABLE t2 AS t1` (schema only), `CREATE TABLE t2 CLONE AS t1` (schema +
attach all partitions), `CREATE TABLE t AS table_function()`, `CREATE TABLE t ENGINE = E AS
SELECT ...`, `CREATE OR REPLACE TABLE` (atomic; Atomic/Replicated databases only),
`CREATE TEMPORARY TABLE` (session-scoped, Memory engine by default, no database/ON CLUSTER).

Views:

```sql
CREATE [OR REPLACE] VIEW v [DEFINER = user] [SQL SECURITY DEFINER|INVOKER|NONE] AS SELECT ...;
CREATE VIEW pv AS SELECT * FROM t WHERE x = {x:UInt32};   -- parameterized: SELECT * FROM pv(x=1)
CREATE MATERIALIZED VIEW mv [TO db.dest] [ENGINE = e] [POPULATE] AS SELECT ...;
CREATE MATERIALIZED VIEW rmv REFRESH EVERY 1 DAY [APPEND] TO db.dest AS SELECT ...;
```

MV inserts map by column **name** into the destination. Deep MV semantics:
`clickhouse-expert:materialized-views` skill. `CREATE DICTIONARY` (SOURCE/LAYOUT/LIFETIME) and
`CREATE FUNCTION name AS (args) -> expr`: see `clickhouse-expert:dictionaries-udfs` skill.
Access entities (USER/ROLE/ROW POLICY/QUOTA/SETTINGS PROFILE): `clickhouse-expert:security-access`.

## ALTER catalog

Mutation model: `ALTER ... UPDATE/DELETE`, `MATERIALIZE INDEX/PROJECTION/COLUMN` are
**asynchronous mutations** that rewrite whole data parts; track in `system.mutations`; control
with `mutations_sync`; metadata-only ALTERs use `alter_sync`. Mutations are irreversible
(`KILL MUTATION` only stops them; completed changes are not rolled back).

| Area | Operations |
|---|---|
| Columns | `ADD/DROP/RENAME/CLEAR/COMMENT/MODIFY COLUMN`, `MODIFY COLUMN REMOVE prop`, `ADD ENUM VALUES`, `MATERIALIZE COLUMN`. ADD/DROP/RENAME are near-instant; type change rewrites data. Key columns cannot be renamed or dropped |
| Data | `ALTER TABLE ... UPDATE/DELETE` (heavy mutations); lightweight `DELETE FROM t WHERE ...` (`_row_exists` mask); lightweight `UPDATE t SET ... WHERE ...` (patch parts; best for <=10% of rows) |
| Partitions | `DETACH/DROP/ATTACH/REPLACE/MOVE/FETCH/FREEZE/UNFREEZE PARTITION\|PART`, `ATTACH PARTITION FROM`, `CLEAR COLUMN/INDEX IN PARTITION` — full semantics in `clickhouse-expert:data-management` skill |
| TTL | `MODIFY TTL expr`, `REMOVE TTL` (force cleanup with `OPTIMIZE TABLE ... FINAL`) |
| Indexes/projections | `ADD/DROP/MATERIALIZE/CLEAR INDEX`, `ADD/DROP/MATERIALIZE/CLEAR PROJECTION` |
| Constraints | `ADD/MODIFY/DROP CONSTRAINT` — not checked against existing data |
| Table | `MODIFY/RESET SETTING`, `MODIFY ORDER BY` (metadata-only; only newly added columns can join the sort key), `MODIFY COMMENT` (23.9+) |
| Views | `ALTER TABLE mv MODIFY QUERY`, `MODIFY REFRESH` |

Pitfall: ALTER waits for running SELECTs and blocks new queries on the table while running.

## Other statements (one-liners)

- `OPTIMIZE TABLE t [PARTITION p] [FINAL] [DEDUPLICATE [BY cols]]` — unscheduled merge; cannot
  fix "Too many parts"; docs advise against routine `OPTIMIZE ... FINAL`.
- `KILL QUERY WHERE <cond on system.processes> [SYNC|ASYNC|TEST]`; `KILL MUTATION WHERE <cond on
  system.mutations>` — completed mutation changes are not rolled back.
- `SYSTEM ...` — RELOAD DICTIONARIES/CONFIG/USERS, DROP <various> CACHE, FLUSH LOGS,
  START/STOP MERGES|FETCHES|DISTRIBUTED SENDS, SYNC/RESTART/RESTORE/DROP REPLICA,
  REFRESH/STOP/START VIEW, SHUTDOWN. Full catalog in `references/statements-catalog.md`.
- `SHOW CREATE TABLE|DATABASES|TABLES|COLUMNS|DICTIONARIES|INDEXES|PROCESSLIST|GRANTS|SETTINGS|
  FUNCTIONS|ENGINES|MERGES|CLUSTERS` — most accept `LIKE/ILIKE`, `LIMIT`, `FORMAT`.
- `DESCRIBE TABLE t` — name/type/default_type/default_expression/comment/codec/ttl/is_subcolumn.
- `EXISTS [TABLE|DICTIONARY|DATABASE] name` — returns UInt8 0/1.
- `SET param = value` (session only); `SET ROLE ...`; `USE db` (not over HTTP).
- `CHECK TABLE t [PARTITION p|PART name]` — integrity check; can read all data.
- `DETACH TABLE|DATABASE ... [PERMANENTLY]` / `ATTACH ...` — forget/recall without touching data;
  in Cloud use PERMANENTLY or tables reattach on restart.
- `DROP` / `UNDROP TABLE` (23.3+, Atomic DBs, within `database_atomic_delay_before_drop_table_sec`,
  default 8 min) / `TRUNCATE TABLE|DATABASE` / `RENAME` (multi-rename not atomic) /
  `EXCHANGE TABLES a AND b` (atomic swap; Atomic/Shared DB engines).
- `EXPLAIN [AST|SYNTAX|QUERY TREE|PLAN|PIPELINE|ANALYZE|ESTIMATE|TABLE OVERRIDE|WHATIF] SELECT ...`
  — plan-reading and tuning workflow: `clickhouse-expert:query-optimization` skill.
- `GRANT`/`REVOKE` — see `clickhouse-expert:security-access` skill.
- `ON CLUSTER cluster` distributes CREATE/DROP/ALTER/RENAME across all hosts (needs consistent
  cluster config + ZooKeeper/Keeper); the query eventually executes on every host.

## Syntax fundamentals

- Comments: `--`, `#!`, `# ` to end of line; `//`; nestable `/* */`.
- Identifiers: unquoted must match `^[a-zA-Z_][0-9a-zA-Z_]*$`; quote with `"..."` or backticks.
  Avoid dots in column names (nested-structure interpretation).
- Literals: strings in single quotes (`''` or backslash escapes); numbers support `0x`, `0b`,
  `1e100`, underscores (`10_000_000`); wide integers need explicit casts (`...::Int128`);
  arrays `[1,2,3]`; tuples `(1,'a',2)`; heredoc `$tag$...$tag$` for multiline strings.
- Functions always need parentheses (`now()`); parametric aggregates take two argument lists:
  `quantile(0.9)(x)`.
- Operators become functions at parse time (`a + b` → `plus(a, b)`), left-associative.
  Precedence (high→low): array/tuple access `a[N]`, `a.N` → negation/`NOT` → `*` `/` `%` →
  `+` `-` → comparisons/`LIKE`/`BETWEEN` → `AND` → `OR` → ternary `a ? b : c`.
  NULL-safe equality: `a <=> b` (NULL==NULL is true, NULL vs value is 0, not NULL).
  `CASE x WHEN ...` → `transform`; `CASE WHEN ...` → `multiIf`. Lambda: `x -> expr`.
  String concat `||`; `EXTRACT(part FROM date)`; `INTERVAL 4 DAY`; `expr AT TIME ZONE 'UTC'`.
- Query parameters — typed, injection-safe: `{name: Type}` in the query;
  set via `SET param_name = value`, `--param_name=` in clickhouse-client, or
  `param_name=` in the HTTP URL. `{t:Identifier}` substitutes table/column names.
  Per docs, parameters are not general text substitutions and cannot be used in arbitrary
  places (DDL support is limited — verify on your version); cannot substitute arbitrary SQL
  fragments.

```sql
SET param_user_id = 12345;
SELECT * FROM events WHERE user_id = {user_id: UInt64} AND event_date >= {start_date: Date};
```

- INSERT parsing: statement by the full parser, data by the fast stream parser; only the first
  `max_query_size` bytes are parsed in RAM (docs say "by default, 1 MB"; shipped default is
  often 262144 — check `system.settings`).

## Common pitfalls (documented)

- CTEs "do not guarantee the same results in all places they are called" — the subquery
  re-executes per reference. Use `AS MATERIALIZED` for non-deterministic or expensive CTEs.
- `PREWHERE` executes before `FINAL`: `FROM ... FINAL` results "may be skewed when using
  PREWHERE with fields not in the ORDER BY section of a table".
- `LIMIT` without `ORDER BY` returns arbitrary rows that can vary between executions.
- UNION: `ORDER BY`/`LIMIT` apply to individual legs; bare `UNION` throws unless
  `union_default_mode` is set to `ALL` or `DISTINCT`.
- `HAVING` without aggregation and `QUALIFY` without window functions are errors — use WHERE.
- `arrayJoin`/`ARRAY JOIN`: identical repeated `arrayJoin` expressions are collapsed by common
  subexpression elimination (see `clickhouse-expert:functions-reference`).
- Alias shadowing: `SELECT sum(b) AS b` — the alias shadows the column; control with
  `prefer_column_name_to_alias`.
- Multi-table `DROP`/`RENAME`/`EXCHANGE`-of-multiple-pairs are not atomic (partial execution
  possible); single-pair `EXCHANGE` is atomic.
- `ALTER TABLE ... MODIFY COLUMN` from Nullable to non-Nullable fails on existing NULLs, and
  reads break until the mutation is killed and the type reverted.
- Constraint `CHECK` added by ALTER "will not be executed on existing data".
- Row policies on Distributed tables must be defined on the underlying local tables.

## When to read the references

Read `references/select-reference.md` for the full SELECT clause grammar with worked examples
(WITH/CTE forms, FINAL, SAMPLE variants, ARRAY JOIN with Nested, JOIN details and settings,
PREWHERE, GROUP BY modifiers, WITH FILL grammar, LIMIT BY, UNION/INTERSECT/EXCEPT precedence,
IN/GLOBAL IN, INTO OUTFILE/FORMAT).
Read `references/ddl-reference.md` for CREATE (TABLE, columns, codecs, views, temporary tables)
and the complete ALTER reference (columns, mutations, lightweight UPDATE/DELETE, partitions,
TTL/INDEX/PROJECTION/CONSTRAINT), plus DROP/UNDROP/TRUNCATE/RENAME/EXCHANGE.
Read `references/statements-catalog.md` for OPTIMIZE/KILL details, the full SYSTEM command
catalog, SHOW/DESCRIBE/EXISTS/SET/CHECK TABLE/ATTACH/DETACH syntax, EXPLAIN types and settings,
GRANT/REVOKE grammar, and distributed DDL.

## Sources

- https://clickhouse.com/docs/sql-reference/statements/select (and clause subpages: with, from,
  sample, array-join, join, prewhere, where, having, group-by, qualify, order-by, limit-by,
  limit, offset, distinct, union, intersect, except, into-outfile, format, apply-modifier,
  except-modifier, replace-modifier)
- https://clickhouse.com/docs/sql-reference/operators/in and /operators/exists and /operators
- https://clickhouse.com/docs/sql-reference/statements/insert-into
- https://clickhouse.com/docs/sql-reference/statements/create/table (and create/database, view,
  dictionary, function, user, role, row-policy, quota, settings-profile, named-collection)
- https://clickhouse.com/docs/sql-reference/statements/alter (and alter/column, update, delete,
  partition, ttl, skipping-index, projection, constraint, setting, order-by, comment, view)
- https://clickhouse.com/docs/sql-reference/statements/delete and /statements/update
- https://clickhouse.com/docs/sql-reference/statements/drop, undrop, truncate, rename, exchange,
  optimize, kill, system, show, describe-table, exists, use, set, set-role, check-table, attach,
  detach, explain, grant, revoke
- https://clickhouse.com/docs/sql-reference/syntax and /sql-reference/distributed-ddl
- https://clickhouse.com/docs/guides/joining-tables and
  /guides/developer/dynamic-column-selection
- https://clickhouse.com/docs/faq/general/sql
