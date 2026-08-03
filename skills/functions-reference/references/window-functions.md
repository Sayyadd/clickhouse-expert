# Window functions (deep reference)

ClickHouse implements standard SQL window-function grammar with broad support.

Contents:

- Supported features
- Limitations vs standard SQL (documented)
- OVER clause syntax
- Frames
- Function table
- Examples
- Migrating from deprecated block-scoped functions

## Supported features

- Ad-hoc window specifications: `count(*) OVER (PARTITION BY id ORDER BY time DESC)`
- Expressions involving window functions: `(count(*) OVER ()) / 2`
- `WINDOW` clause for named window definitions
- `ROWS` frame specification
- `RANGE` frame specification (the default when unspecified)
- Aggregate functions over frames — **all standard aggregates (SUM, AVG, COUNT, MAX, MIN, ...)
  work with OVER**
- Ranking functions: `rank()`, `dense_rank()`, `row_number()`

## Limitations vs standard SQL (documented)

- `INTERVAL` syntax for DateTime `RANGE OFFSET` frames is unsupported — use numeric seconds.
- The `GROUPS` frame type is not supported.

## OVER clause syntax

```sql
aggregate_or_window_function(column)
OVER ([[PARTITION BY grouping_column]
       [ORDER BY sorting_column]
       [ROWS or RANGE frame_bounds]] | [window_name])
```

- `PARTITION BY` divides the result set into groups.
- `ORDER BY` orders rows within each partition for the calculation.
- `ROWS` / `RANGE` set the frame boundaries.

Named windows:

```sql
SELECT ... FROM table
WINDOW w AS (PARTITION BY id ORDER BY time)
-- multiple expressions can reference OVER w
```

## Frames

- Default frame when `ORDER BY` is present and no frame is specified:
  `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.
- `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` — entire partition.
- `ROWS BETWEEN 1 PRECEDING AND CURRENT ROW` — sliding window.
- `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — cumulative.
- `RANGE` works with numeric types combined with `ORDER BY` for value-based boundaries.

## Function table

| Function | Purpose |
|---|---|
| `row_number()` | sequential numbering within partition |
| `rank()` | ranking with gaps for ties |
| `dense_rank()` | ranking without gaps |
| `percent_rank()` | relative standing (0-1 scale) |
| `cume_dist()` | cumulative distribution percentage |
| `first_value(x)` | first value in the ordered frame |
| `last_value(x)` | last value in the ordered frame |
| `nth_value(x, offset)` | value of the Nth row in the frame |
| `lag(x, offset)` | value from a preceding row |
| `lead(x, offset)` | value from a following row |
| `lagInFrame(x)` | preceding value, respecting frame bounds |
| `leadInFrame(x)` | following value, respecting frame bounds |
| `ntile(buckets)` | divides the partition into N buckets |
| `nonNegativeDerivative()` | ClickHouse-specific metric derivative |

Behavioral notes:

- Aggregates and `first_value`/`last_value` **respect frame boundaries**.
- `row_number()` and the ranking functions **ignore frames** and operate on the whole partition.

## Examples

```sql
-- cumulative sum (running total)
SELECT item, ts, value,
       sum(value) OVER (PARTITION BY item ORDER BY ts) AS stock_balance
FROM warehouse;

-- 3-row moving average
SELECT metric, ts, value,
       avg(value) OVER (PARTITION BY metric ORDER BY ts
                        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS ma3
FROM sensors;

-- compare each row against its partition aggregate
SELECT employee, department, salary,
       max(salary) OVER (PARTITION BY department) AS dept_max
FROM staff;

-- filter on a window result (QUALIFY — see the sql-dialect skill)
SELECT number, COUNT() OVER (PARTITION BY number % 3) AS partition_count
FROM numbers(10)
QUALIFY partition_count = 4;
```

## Migrating from deprecated block-scoped functions

`neighbor()`, `runningDifference()`, and `runningAccumulate()` only operate within the currently
processed data block; the docs mark all three DEPRECATED with "please use proper window
functions instead" (as of v24.8 docs). Frame-aware replacements:

```sql
-- instead of runningDifference(value):
value - lagInFrame(value) OVER (ORDER BY ts
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)

-- instead of neighbor(value, -1):
lagInFrame(value) OVER (...)          -- or lag(value, 1)

-- instead of runningAccumulate(state):
sum(value) OVER (ORDER BY ts)         -- cumulative aggregates via frames
```

Note: exact argument lists for `lagInFrame`/`leadInFrame` optional offset/default parameters
were not confirmed in the docs read — check `SHOW FUNCTIONS LIKE 'lagInFrame'` output or the
current docs page on your version.

Sources: https://clickhouse.com/docs/sql-reference/window-functions,
https://clickhouse.com/docs/sql-reference/functions/other-functions (deprecated functions,
v24.8 pinned docs)
