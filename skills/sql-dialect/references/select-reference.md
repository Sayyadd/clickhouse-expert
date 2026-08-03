# SELECT clause reference (full grammar + examples)

Contents:
1. [WITH / CTEs](#1-with--ctes)
2. [FROM and FINAL](#2-from-and-final)
3. [SAMPLE](#3-sample)
4. [ARRAY JOIN](#4-array-join)
5. [JOIN](#5-join)
6. [PREWHERE](#6-prewhere)
7. [WHERE and HAVING](#7-where-and-having)
8. [GROUP BY and modifiers](#8-group-by-and-modifiers)
9. [QUALIFY](#9-qualify)
10. [ORDER BY, WITH FILL, COLLATE](#10-order-by-with-fill-collate)
11. [LIMIT BY](#11-limit-by)
12. [LIMIT, OFFSET/FETCH, WITH TIES](#12-limit-offsetfetch-with-ties)
13. [DISTINCT / DISTINCT ON](#13-distinct--distinct-on)
14. [UNION / INTERSECT / EXCEPT](#14-union--intersect--except)
15. [IN / GLOBAL IN details](#15-in--global-in-details)
16. [INTO OUTFILE and FORMAT](#16-into-outfile-and-format)
17. [Column matchers and modifiers](#17-column-matchers-and-modifiers)

## 1. WITH / CTEs

Four forms:

```sql
-- 1) CTE (named subquery) — inlined and re-executed at every reference point
WITH cte AS (SELECT ...) SELECT ... FROM cte JOIN cte ...;

-- 2) Materialized CTE — executed exactly once into a temporary table
WITH cte AS MATERIALIZED (SELECT ...) SELECT ...;
-- requires: enable_materialized_cte = 1 AND enable_analyzer = 1; cannot combine with RECURSIVE

-- 3) Common scalar expression (alias form)
WITH toDate('2024-01-01') AS start_date SELECT ... WHERE d >= start_date;

-- 4) Recursive CTE (24.3+, analyzer enabled; setting named allow_experimental_analyzer in 24.3-24.7)
WITH RECURSIVE r AS (
    <non-recursive term>
UNION ALL
    <recursive term>
)
SELECT ...;
```

Use MATERIALIZED when the CTE is referenced multiple times, uses non-deterministic functions
(e.g. `generateRandom`), or is expensive. Pitfall (verbatim): "CTEs do not guarantee the same
results in all places they are called because the query will be re-executed for each use case."
A trailing comma after the last WITH element is permitted. WITH is also supported in INSERT.

## 2. FROM and FINAL

FROM sources: a table, a subquery, or a table function (including `VALUES`). Multiple
comma-separated sources = CROSS JOIN. `FROM` may be written before `SELECT`.
When FROM is omitted, data comes from `system.one` (one row, no columns).

`FINAL` fully merges data before returning results. Applies to ReplacingMergeTree,
SummingMergeTree, AggregatingMergeTree, CollapsingMergeTree, VersionedCollapsingMergeTree.

```sql
SELECT x, y FROM mytable FINAL WHERE x > 1;
SELECT x, y FROM mytable WHERE x > 1 SETTINGS final = 1;
SET final = 1;                       -- session-wide
FROM table1 AS t1 FINAL ...          -- with alias, FINAL follows the table reference
```

Drawbacks: slower (merge at query time), more memory, may read unneeded primary-key columns.
Alternative: aggregation logic (argMax-style) over unmerged data. PREWHERE for FINAL queries
requires both `optimize_move_to_prewhere` and `optimize_move_to_prewhere_if_final`.

## 3. SAMPLE

Requires a MergeTree-family table created with `SAMPLE BY`.

```sql
SAMPLE 0.1                    -- fraction k in (0,1); multiply aggregates by 1/k yourself
SELECT count() * 10 AS PageViews FROM hits_distributed SAMPLE 0.1 WHERE CounterID = 34;

SAMPLE 10000000               -- at least n rows (granule granularity); use _sample_factor
SELECT sum(PageViews * _sample_factor) FROM visits SAMPLE 10000000;

SAMPLE 1/10 OFFSET 1/2        -- 10% of data starting from the middle
```

Sampling is deterministic (same query → same result) and consistent across tables sharing the
same sampling key, so sampled subqueries/joins line up.

## 4. ARRAY JOIN

```sql
SELECT <exprs> FROM <src> [LEFT] ARRAY JOIN <array> [WHERE|PREWHERE <expr>]
```

- `ARRAY JOIN` excludes rows with empty arrays; `LEFT ARRAY JOIN` keeps them with the element
  type's default (0 / '' / NULL).
- Alias the array (`ARRAY JOIN arr AS a`) to access both the element (`a`) and the original
  array (`arr`).
- Multiple arrays join element-wise (a "direct sum", not Cartesian). All must be equal length
  unless `SETTINGS enable_unaligned_array_join = 1` (shorter arrays are cycled).

```sql
ARRAY JOIN arr AS a, arrayEnumerate(arr) AS num, arrayMap(x -> x + 1, arr) AS mapped
```

- Nested structures: `ARRAY JOIN nest` unfolds all component arrays together;
  `ARRAY JOIN nest.x` unfolds one field, leaving the rest as arrays;
  `ARRAY JOIN nest AS n` gives both `n.x` and the original `nest.x`.
- Helpers: `arrayEnumerate()` (position numbering), `arrayEnumerateUniq()` (occurrence
  numbering — dedup/aggregation after unfolding).
- Although ARRAY JOIN appears before WHERE/PREWHERE syntactically, the optimizer chooses the
  actual processing order. `arrayJoin` is always executed (no short-circuit evaluation).

## 5. JOIN

```sql
FROM <left> [GLOBAL] [INNER|LEFT|RIGHT|FULL|CROSS] [OUTER|SEMI|ANTI|ANY|ALL|ASOF] JOIN <right>
(ON <expr_list>) | (USING <column_list>)
```

Type table:

| Type | Documented behavior |
|---|---|
| INNER | only matching rows |
| LEFT OUTER | + non-matching rows from left |
| RIGHT OUTER | + non-matching rows from right |
| FULL OUTER | + non-matching rows from both |
| CROSS | Cartesian product, no join keys |
| NATURAL [INNER/LEFT/RIGHT/FULL] | auto-join on identically named columns |
| LEFT/RIGHT SEMI | allowlist on join keys, no Cartesian product |
| LEFT/RIGHT ANTI | denylist on join keys |
| LEFT/RIGHT/INNER ANY | disables the Cartesian product for standard join types |
| ASOF / LEFT ASOF | sequences with non-exact match |
| PASTE | positional horizontal concatenation (truncates to shorter side) |

ON vs USING:
- ON: multiple conditions with AND/OR; join-key conditions must reference both tables and use
  equality (only equality is supported cross-table); other conditions may use other operators
  but must reference only one table.
- USING: identically named columns; each appears once in the result.

ASOF JOIN:

```sql
ASOF LEFT JOIN t2 ON t1.k = t2.k AND t1.ts >= t2.ts     -- closest-match: >, >=, <, <=
ASOF JOIN t2 USING (k1, ..., kN, asof_column)           -- last USING column is the ASOF column
```

ASOF column: ordered sequence of Int/UInt/Float/Date/DateTime/Decimal; for the hash algorithm it
cannot be the only column in the JOIN clause. Supported only by hash and full_sorting_merge.

Distributed: plain JOIN computes the right table separately on each remote server; GLOBAL JOIN
computes one side on the initiator into a temp table and ships it to every remote server (right
table for LEFT/INNER, left table for RIGHT).

NULL/type handling: NULL join keys never match; `isNotDistinctFrom()` matches NULLs. NaN matching
is an implementation detail. `join_use_nulls` chooses NULL vs type-default for unmatched cells.
Implicit key type conversion applies for INNER/LEFT/RIGHT/FULL.

Settings: `join_default_strictness`, `any_join_distinct_right_table_keys`, `join_algorithm`,
`join_use_nulls`, `join_any_take_last_row`, `max_rows_in_join`, `max_bytes_in_join`,
`join_overflow_mode`, `cross_to_inner_join_rewrite`.

Algorithms (semantics; tuning guidance lives in the query-optimization skill): hash (default;
right table in memory), parallel_hash (faster, more memory), grace_hash (spills to disk;
`grace_hash_join_initial_buckets`), full_sorting_merge (lowest memory; can skip sorting when
physical order matches join keys), partial_merge (minimal memory, slow), direct (fastest when
right side is a dictionary with matching keys and LEFT ANY JOIN semantics fit), auto (hash, then
switches to partial merge on memory-limit violation), prefer_partial_merge.

Notes: JOIN runs before WHERE filtering and aggregation. The joined subquery re-runs per query
(no caching) — for repeated joins use the Join engine or dictionaries. Put the smaller table on
the right. Multiple-JOIN limitations: `*` needs tables (not subqueries); no PREWHERE; no USING;
no arbitrary expressions in ON/WHERE/GROUP BY (use aliases in an inner SELECT).

## 6. PREWHERE

ClickHouse-specific optimization that filters at an earlier stage than WHERE: only PREWHERE
columns are read first; other columns are read only for blocks where the condition is true.
Both PREWHERE and WHERE may appear; PREWHERE executes first. \*MergeTree family only.

- `optimize_move_to_prewhere` (set 0 to disable the automatic WHERE→PREWHERE move).
- `optimize_move_to_prewhere_if_final` — needed for PREWHERE with FINAL.
- Warning (verbatim): "The PREWHERE section is executed before FINAL, so the results of
  `FROM ... FINAL` queries may be skewed when using PREWHERE with fields not in the ORDER BY
  section of a table."
- Manual PREWHERE pays off when the condition is selective and needs few columns (documented
  example: moving `C = 'x'` manually reduced processed data 168.89 MB → 158.89 MB while the
  automatic choice of `B = 0` gave little benefit).

## 7. WHERE and HAVING

- WHERE needs a UInt8 expression; rows evaluating 0 are excluded. Evaluated for index use and
  partition pruning where the engine supports it.
- NULL testing requires `IS NULL` / `isNull()` / `IS NOT NULL` / `isNotNull()` — expressions
  containing NULL never pass the filter.
- HAVING filters after aggregation; may reference SELECT aliases of aggregates and may use
  aggregate functions not present in the output. "HAVING can't be used if aggregation is not
  performed. Use WHERE instead."

## 8. GROUP BY and modifiers

All SELECT/HAVING/ORDER BY expressions must be built from key expressions or aggregates over
non-key expressions. NULL is a value: NULL==NULL, NULLs form one group. Grab an arbitrary
non-key column with `any(col)`.

```sql
GROUP BY ROLLUP(year, month, day);        -- = GROUP BY year, month, day WITH ROLLUP
GROUP BY CUBE(year, month, day);          -- = ... WITH CUBE
GROUP BY GROUPING SETS ((year, month, day), (year, month), (year), ());
GROUP BY ALL;                             -- all non-aggregate SELECT expressions
GROUP BY year, month, day WITH TOTALS;
```

- ROLLUP: subtotals removing keys right-to-left (3 keys → 4 result sets); excluded key columns
  filled with zeros/defaults. CUBE: every key combination (3 keys → 8 sets).
- WITH TOTALS adds a row with default-valued keys and aggregates over all rows. Format placement:
  separate field in XML/JSON; after the main result in TSV/CSV; separate table in Pretty.
  `totals_mode`: `before_having` (default), `after_having_exclusive`, `after_having_inclusive`,
  `after_having_auto` (threshold `totals_auto_threshold`, default 0.5).
- Performance: 40+ hash-table specializations by key type; `optimize_aggregation_in_order` when
  the table is sorted by a grouping-key prefix; `max_bytes_before_external_group_by` spills to
  disk — docs recommend `max_memory_usage` ~= 2x that value for the merge stage.

## 9. QUALIFY

Filters window-function results after they are evaluated ("WHERE is performed before window
functions evaluation, while QUALIFY is performed after it"). May reference window aliases from
SELECT or use additional window functions. Error if there are no window functions — use WHERE.

```sql
SELECT number, COUNT() OVER (PARTITION BY number % 3) AS partition_count
FROM numbers(10)
QUALIFY partition_count = 4
ORDER BY number;
```

## 10. ORDER BY, WITH FILL, COLLATE

- Accepts expressions, column numbers (`ORDER BY 2, 1` — disable with
  `enable_positional_arguments = 0`), or `ALL` (disable with `enable_order_by_all = 0`).
- Default ASC; sorting is case-sensitive; ties are returned in arbitrary order.
- NULL/NaN: default = values, NaN, NULL; `NULLS FIRST` = NULL, NaN, values.
- `COLLATE 'tr'` — locale-aware sorting; works with LowCardinality/Nullable/Array/Tuple; slow —
  "recommended only for final sorting of a small number of rows".
- External sort: `max_bytes_before_external_sort`, `max_bytes_ratio_before_external_sort`;
  temp files under /var/lib/clickhouse/tmp/. Index-ordered reads: `optimize_read_in_order`
  (MergeTree/Merge/Buffer; big win with small LIMIT).

WITH FILL:

```sql
ORDER BY expr [WITH FILL]
  [FROM const_expr] [TO const_expr] [STEP const_numeric_expr] [STALENESS const_numeric_expr],
  [INTERPOLATE (col [AS expr], ...)]
```

FROM/TO default to min/max present. STEP defaults: 1.0 (numeric), 1 day (Date), 1 second
(DateTime); INTERVAL syntax supported (`STEP toIntervalHour(1)`). STALENESS stops filling when
the gap from the previous original row exceeds the threshold. INTERPOLATE fills non-ORDER BY
columns by expression or repeats the previous value.

## 11. LIMIT BY

First n rows per distinct value of the expressions:

```sql
LIMIT [offset_value, ]n BY expressions
LIMIT n OFFSET offset_value BY expressions
```

Applied after data is ordered by sorting key (explicit ORDER BY or engine order). Unrelated to
LIMIT — combine both: LIMIT BY caps per group, trailing LIMIT caps the total. Negative n takes
from the end of each group (`LIMIT -2 BY id`). `LIMIT BY ALL` uses all non-aggregate SELECT
expressions. Positional numbers need `enable_positional_arguments`.

## 12. LIMIT, OFFSET/FETCH, WITH TIES

- `LIMIT m` / `LIMIT n, m` / `LIMIT m OFFSET n` / `SELECT TOP n ...` (MS SQL compatible).
- Negative: `LIMIT -5` = last 5 rows; `LIMIT 10 OFFSET -20` skips the last 20, returns 10.
- Fractions in (0,1) are percentages; rounded up to whole rows.
- `WITH TIES` also returns rows tying the last row's ORDER BY values (first row for negative
  limits). Without ORDER BY, returned rows are arbitrary and may vary.
- Standard form: `[OFFSET n {ROW|ROWS}] [FETCH {FIRST|NEXT} m {ROW|ROWS} {ONLY|WITH TIES}]`;
  OFFSET must precede FETCH; negative and fractional OFFSET supported.

## 13. DISTINCT / DISTINCT ON

```sql
SELECT DISTINCT ON (a, b) * FROM table;    -- one row per unique (a,b)
```

- DISTINCT executes before ORDER BY: dedup first, then sort — eliminated rows do not influence
  ordering.
- NULL == NULL for DISTINCT: multiple NULLs collapse to one.
- Can be combined with GROUP BY. With LIMIT and no ORDER BY, stops early once enough unique rows
  are found; results stream incrementally. Memory limits: `max_rows_in_distinct`,
  `max_bytes_in_distinct`.

## 14. UNION / INTERSECT / EXCEPT

UNION: `UNION ALL` (keeps duplicates), `UNION DISTINCT` (dedups), bare `UNION` — behavior set by
`union_default_mode` (`ALL`, `DISTINCT`, or empty string = exception). Columns match by index;
result names come from the first query; Nullable + non-Nullable compatible types → Nullable.
ORDER BY/LIMIT apply per leg — wrap the union in a FROM subquery to apply to the whole. Union
legs can run simultaneously.

INTERSECT: rows present in both queries; same column count/order/compatible types; default may
contain duplicates, `INTERSECT DISTINCT` dedups. INTERSECT has higher precedence than UNION and
EXCEPT; chains run left-to-right without parentheses.

EXCEPT (clause): rows of the first query absent from the second; same column requirements;
`EXCEPT DISTINCT` dedups; same precedence as UNION (lower than INTERSECT). Example: 1-10 EXCEPT
3-8 → {1, 2, 9, 10}. Do not confuse with the column modifier `SELECT * EXCEPT (col1, col2)`.

## 15. IN / GLOBAL IN details

```sql
SELECT UserID IN (123, 456) FROM ...;
SELECT (CounterID, UserID) IN ((34, 123), (101500, 456)) FROM ...;
```

- Right side: constants/tuples, a table name (= `SELECT * FROM t`), or a subquery. Indexed
  single column + constant set uses the index. For huge sets, use a temporary table / external
  data / a Set-engine table so the set isn't rebuilt per query.
- Tuple quirks: scalar-left + single tuple right → tuple elements are separate values
  (`1 IN (tuple(1,2))` → 1); tuple-left + single tuple right → set of tuples; scalar-left +
  multiple tuples → error.
- Type conversion: right side converts to the left type like `accurateCastOrNull`; failed
  conversions yield NULL, result becomes Nullable.
- NULL: operation with NULL yields 0 regardless of side; `transform_null_in = 0` gives standard
  SQL semantics.
- IN subqueries run once on a single server. IN is usable inside aggregates and lambdas:

```sql
SELECT EventDate,
       avg(UserID IN (SELECT UserID FROM test.hits WHERE EventDate = toDate('2014-03-17')))
FROM test.hits GROUP BY EventDate;
```

- GLOBAL IN: initiator runs the subquery once, collects into a temp table, broadcasts to all
  remote servers. Cautions: temp-table data is not deduplicated (add DISTINCT); it is sent to
  every remote server; no bandwidth throttling. Limits: `max_rows_in_set`, `max_bytes_in_set`,
  `set_overflow_mode` (default throw).
- Functions: `in`, `notIn`, `globalIn`, `globalNotIn` (plus `nullIn`/`notNullIn`/
  `globalNullIn`/`globalNotNullIn` NULL-aware variants).

## 16. INTO OUTFILE and FORMAT

```sql
SELECT ... INTO OUTFILE 'file_name' [AND STDOUT] [APPEND | TRUNCATE]
[COMPRESSION type [LEVEL level]] [FORMAT fmt]
```

- Command-line client and clickhouse-local only — fails over HTTP.
- Compression: none, gzip, deflate, br, xz, zstd, lz4, bz2 — auto-detected by extension or
  explicit. Levels: 1-12 gzip/deflate/lz4, 1-22 zstd.
- Fails if the file exists unless APPEND or TRUNCATE; APPEND is incompatible with compression;
  `AND STDOUT` also prints (plaintext when compressed).
- Default file format is TabSeparated; override with FORMAT.

```bash
clickhouse-client --query="SELECT 1,'ABC' INTO OUTFILE 'select.gz' FORMAT CSV;"
```

FORMAT defaults: HTTP → TabSeparated; CLI batch → TabSeparated; CLI interactive → PrettyCompact.
The CLI receives data in Native format and does the output formatting locally.

## 17. Column matchers and modifiers

- `COLUMNS('regexp')` — re2 regular expression over column names; `COLUMNS(col1, col2)` —
  explicit list; LIKE/ILIKE patterns with `%`/`_` also supported.
- Modifiers on `*` and `COLUMNS(...)` (chainable):
  - `APPLY(func)` — apply a function or lambda to each matched column.
  - `EXCEPT (cols)` — exclude columns.
  - `REPLACE(expr AS col)` — replace a column with an expression, preserving name and position.

```sql
SELECT * REPLACE(i + 1 AS i) EXCEPT (j) APPLY(sum) FROM columns_transformers;
```

Sources: https://clickhouse.com/docs/sql-reference/statements/select (all clause subpages),
https://clickhouse.com/docs/sql-reference/operators/in,
https://clickhouse.com/docs/guides/joining-tables,
https://clickhouse.com/docs/guides/developer/dynamic-column-selection
