# Aggregate functions, combinators, and parametric aggregates (deep reference)

Version-source note: some per-function details below were sourced from pinned official repo docs
(marked "as of v24.8 docs" etc.) because the live pages were truncated during research.

Contents:
1. [count](#1-count)
2. [uniq family: accuracy and memory](#2-uniq-family-accuracy-and-memory)
3. [quantile family: accuracy and memory](#3-quantile-family-accuracy-and-memory)
4. [any / anyLast / argMin / argMax](#4-any--anylast--argmin--argmax)
5. [sum / avg / min / max and statistics](#5-sum--avg--min--max-and-statistics)
6. [groupArray family](#6-grouparray-family)
7. [topK / sumMap / deltaSum / groupBitmap / sparkbar](#7-topk--summap--deltasum--groupbitmap--sparkbar)
8. [Combinators (full reference)](#8-combinators-full-reference)
9. [The AggregatingMergeTree -State/-Merge pattern](#9-the-aggregatingmergetree--state-merge-pattern)
10. [Parametric aggregates](#10-parametric-aggregates)

## 1. count

- `count()` / `COUNT(*)` — total rows; optimized via MergeTree metadata (near-free).
  `optimize_trivial_count_query = 0` disables that (needed for row-level security correctness).
- `count(expr)` — non-NULL values; `count(nullable_col)` misses the metadata optimization unless
  `optimize_functions_to_subcolumns = 1` (reads only the null subcolumn).
- `count(DISTINCT expr)` — implementation chosen by `count_distinct_implementation`
  (default `uniqExact`). For slow COUNT(DISTINCT), add a GROUP BY for parallelization or build a
  projection/index on the column.
- Returns UInt64.

## 2. uniq family: accuracy and memory

| Function | Algorithm | Memory | Deterministic | Notes |
|---|---|---|---|---|
| `uniq` | adaptive sampling, up to 65536 element hashes | moderate | (not stated) | very accurate, CPU-efficient; near-free when several appear in one query |
| `uniqCombined([p])` | array → hash table → HyperLogLog | default precision 17 = ~96 KiB fixed at the HLL stage | yes | several times less memory + higher accuracy than uniq; usually slightly slower; can win on distributed queries (smaller states over the network) |
| `uniqCombined64` | as above, 64-bit hashing | same | yes | required beyond ~UINT_MAX cardinality — 32-bit hashing "will raise [error] quickly after a few tens of billions of distinct values" |
| `uniqHLL12` | HyperLogLog, 2^12 5-bit cells | ~2.5 KB | yes | ~10% error under 10K; up to ~1.6% for 10K-100M; worse beyond; docs: "We do not recommend using this function" |
| `uniqExact` | exact set | **unbounded growth** | yes | use when exactness required |
| `uniqTheta` | Theta Sketch | — | — | sketch framework |

`uniqCombined(HLL_precision)(x...)`: precision is log2 of HLL cells, range [12, 20], default 17.
Hashing: 64-bit for String, 32-bit for other types (hence the `uniqCombined64` escape hatch).

## 3. quantile family: accuracy and memory

| Function | Mechanism | Determinism / accuracy |
|---|---|---|
| `quantile(level)(x)` (alias `median` at 0.5) | reservoir sampling, reservoir up to 8192, random sampling | **non-deterministic**; approximate |
| `quantiles(l1, l2, ...)(x)` | same engine, one pass for all levels | non-deterministic; cheaper than repeated `quantile` |
| `quantileExact` | full sort | exact; **O(n) memory** |
| `quantileExactLow` / `High` | full sort, O(N log N) | exact; lower/higher median for even counts |
| `quantileExactExclusive` / `Inclusive` | Excel `PERCENTILE.EXC` / `PERCENTILE.INC` equivalents | exact; level bounds (0,1) exclusive / [0,1] inclusive |
| `quantileTiming` | fixed-precision histogram for timing data | **deterministic**; exact up to ~5670 values, or when values < 1024; otherwise rounded to a multiple of 16 ms; values > 30,000 clamped to 30,000; negative input undefined; returns Float32, NaN when empty |
| `quantileTDigest` | t-digest | non-deterministic; **log(n) memory**; slower than quantile/quantileTiming but better state-size-to-precision ratio |
| `quantileTDigestWeighted`, `quantileExactWeighted`, `quantileInterpolatedWeighted` | weighted variants | — |
| `quantileBFloat16` | bfloat16 histogram (keep top 16 bits of Float32) | max relative error 0.78125%, average ~0.27% |
| `quantileGK` | Greenwald-Khanna | — |
| `quantileDD` | relative-error guarantees | — |
| `quantileDeterministic` | — | deterministic variant |

`level` defaults to 0.5; recommended range [0.01, 0.99]. Rule of thumb from the docs: use
`quantileExact` for determinism/exactness, `quantileTiming` for latency distributions,
`quantile`/`quantileTDigest` for cheap approximations.

## 4. any / anyLast / argMin / argMax

```sql
any(col) [RESPECT NULLS]      -- aliases any_value, first_value; first encountered value
anyLast(col) [RESPECT NULLS]  -- alias last_value; last encountered value
```

Both are **non-deterministic** (execution order is arbitrary) — prefer min/max for determinism.
Default is to skip NULLs; `RESPECT NULLS` (or `anyRespectNulls`/`anyLastRespectNulls`) returns
the first/last value including NULL. With no rows, `any` returns the type's default value.
The docs note order can be relied on when selecting from a subquery that uses ORDER BY — but
that is stated as circumstance, not a guarantee.

```sql
argMin(arg, val)   -- alias min_by;  argMax(arg, val)
SELECT argMin(user, salary) FROM salary;
```

Returns `arg` at the minimal/maximal `val` (val types: (U)Int, Float, Date, DateTime, Tuple).
Ties → non-deterministic choice. NULLs skipped; all-NULL → NULL. Pass a **Tuple** as `val` for
multi-key comparison/tiebreaks. `argAndMin`/`argAndMax` return the (arg, value) pair.

## 5. sum / avg / min / max and statistics

- `sum(num)` — result stays in the input type family. (`sumWithOverflow` and `sumKahan` exist
  per the index — "sum with overflow-preserving type" and Kahan compensated summation;
  `sumCount` returns sum and count in one pass.)
- `avg(x)` → Float64; returns **NaN** on empty input (use `avgOrDefault`/`avgOrNull`).
- `min`/`max` — same type as input. For comparing two scalars use `least()`/`greatest()`.
- `corr(x, y)`, `covarPop`, `covarSamp`, `varPop`, `varSamp`, `stddevPop` (= sqrt varPop),
  `stddevSamp` (= sqrt varSamp) → Float64. All use numerically unstable algorithms — the docs
  direct you to `corrStable`, `covarPopStable`, `covarSampStable`, `varPopStable`,
  `varSampStable`, `stddevPopStable`, `stddevSampStable` ("works slower but provides a lower
  computational error"). `covarSamp` returns nan for n <= 1.
- Others in the index: `avgWeighted`, `skewPop/Samp`, `kurtPop/Samp`, `entropy` (Shannon),
  `exponentialMovingAverage`, `largestTriangleThreeBuckets` (LTTB downsampling),
  `simpleLinearRegression`, `stochasticLinearRegression`, statistical tests (`studentTTest`,
  `welchTTest`, `mannWhitneyUTest`, `kolmogorovSmirnovTest`, `meanZTest`).

## 6. groupArray family

```sql
groupArray(x)             -- all values into an array
groupArray(max_size)(x)   -- capped length
```

- **Order is indeterminate** ("values can be added to the array in any (indeterminate) order").
  Deterministic ordering patterns: `arraySort(groupArray(x))`;
  `arrayMap(t -> t.2, arraySort(groupArray((ts, x))))`; or `groupArraySorted` (first N
  ascending).
- NULL values are removed. Alias: `array_agg`.
- Relatives: `groupUniqArray` (distinct), `groupArrayLast`, `groupArrayInsertAt`,
  `groupArraySample`, `groupArrayMovingSum`, `groupArrayMovingAvg`, `groupArrayIntersect`,
  `groupConcat` (string concat with optional delimiter/limit).

## 7. topK / sumMap / deltaSum / groupBitmap / sparkbar

```sql
topK(N)(col)                       -- N default 10, max 65536
topK(N, load_factor)(col)          -- load_factor default 3
topK(N, load_factor, 'counts')(col)  -- include approximate counts + error
```

Filtered Space-Saving algorithm; approximate once `uniq(col) > N * load_factor` — "it might
return frequent values that aren't the most frequent values". Sorted by descending approximate
frequency. Related: `topKWeighted`, `approx_top_k`, `approx_top_sum`.

```sql
sumMap(keys_arr, values_arr [, values2 ...])   -- or sumMap(Tuple(keys, values))
-- returns (sorted_keys_array, per-key sums); arrays must align per row
minMap / maxMap                                -- per-key min/max
sumMapFiltered([1,4,8])(statusMap.status, statusMap.requests)  -- ([1,4,8],[10,20,10])
```

```sql
deltaSum(x)   -- sums positive consecutive differences; negatives ignored
SELECT deltaSum(arrayJoin([1, 2, 3, 0, 3, 4, 2, 3]));   -- 7
```

Data must be sorted; in materialized views use `deltaSumTimestamp` instead (handles the
non-ordered insert case for monotonic counters).

```sql
groupBitmap(expr)        -- cardinality (UInt64) of a roaring bitmap over UInt* values
groupBitmapState(expr)   -- the bitmap object itself, type AggregateFunction(groupBitmap, T)
```

`groupBitmapState(x)` and `bitmapBuild(groupArray(x))` are interchangeable entry points into the
`bitmap*` set-algebra functions (bitmapAnd/Or/Xor/Andnot, bitmapCardinality, bitmapContains).
Also `groupBitmapAnd/Or/Xor` merge bitmap columns directly.

```sql
sparkbar(buckets[, min_x, max_x])(x, y)   -- unicode histogram string, e.g. ▂▅▂▃▆█
```

## 8. Combinators (full reference)

Suffixes appended to any aggregate function name:

| Combinator | Signature | Semantics |
|---|---|---|
| `-If` | `aggIf(col, cond)` / `countIf(cond)` | aggregate only rows where cond (UInt8) is true; segment comparisons without subqueries: `sumIf(x, region = 'EU')` |
| `-Array` | `aggArray(arr)` | aggregate across all elements of array arguments: `sumArray(arr)`, `uniqArray(arr)` |
| `-Map` | `aggMap(map_col)` | apply the aggregate per key of a Map, returning a Map: `sumMap(status)`, `avgMap(status)`, `minMap(status)` |
| `-SimpleState` | `aggSimpleState(x)` | result typed `SimpleAggregateFunction(...)` for AggregatingMergeTree storage |
| `-State` | `aggState(x)` | returns the intermediate aggregation state instead of the final value |
| `-Merge` | `aggMerge(state)` | merges states → final value |
| `-MergeState` | `aggMergeState(state)` | merges states → still a state (cascading aggregation) |
| `-ForEach` | `aggForEach(arrs)` | element-wise aggregation across rows of arrays: `sumForEach` over [1,2],[3,4,5],[6,7] → [10,13,5] |
| `-Tuple` | `aggTuple(tup)` | aggregates each tuple position independently, returns a Tuple; names of the first tuple preserved |
| `-Distinct` | `aggDistinct(x)` = `agg(DISTINCT x)` | unique argument combinations only |
| `-OrDefault` | `aggOrDefault(x)` | type default when input is empty: `avgOrDefault` → 0 not NaN |
| `-OrNull` | `aggOrNull(x)` | Nullable result, NULL when nothing aggregated |
| `-Resample` | `aggResample(start, end, step)(args, key)` | split rows into key intervals, aggregate each: `countResample(30,75,30)(name, age)` → [3,2]; `groupArrayResample(30,75,30)(name, age)` → [['Alice','Mary','Evelyn'],['David','Brian']] |
| `-ArgMin` / `-ArgMax` | `aggArgMin(col, expr)` | aggregate only rows where expr is minimal/maximal: `sumArgMin(x, price)`, `countArgMin(expr)` |

Combination rules:

- `-If` and `-Array` combine as `-ArrayIf` (**Array before If**); the condition is a scalar,
  not an array: `uniqArrayIf(arr, cond)`.
- `-Tuple` combines: `sumTupleIf(tuple_col, cond)`.
- `-OrDefault` / `-OrNull` chain with other suffixes: `avgOrNullIf(x, cond)`,
  `quantilesTimingIf(l1, l2)(x, cond)`.
- Caveat: "MapState is not an invariant for the same data" — intermediate-state ordering can
  differ.

## 9. The AggregatingMergeTree -State/-Merge pattern

Store intermediate states in `AggregateFunction(f, T)` columns — typically written by a
materialized view calling `fState(...)` — then finalize at read time with `fMerge(...)`:

```sql
-- storage / MV side
uniqState(user_id)   -- -> column of type AggregateFunction(uniq, UInt64)
-- read side
SELECT dt, uniqMerge(users_state) FROM agg_table GROUP BY dt;
```

For functions whose state is just a value (any, min, max, sum), use `-SimpleState` with
`SimpleAggregateFunction(...)` columns:

```sql
WITH anySimpleState(number) AS c SELECT toTypeName(c), c FROM numbers(1);
-- SimpleAggregateFunction(any, UInt64) | 0
```

Helpers: `finalizeAggregation(state)` converts a state to its final value;
`initializeAggregation('agg', vals...)` builds a state from ordinary values; `-MergeState`
merges without finalizing for multi-level rollups. Table/MV design:
`clickhouse-expert:materialized-views` and `clickhouse-expert:schema-design` skills.

## 10. Parametric aggregates

Two argument lists: `func(parameters)(arguments)`.

### windowFunnel

```sql
windowFunnel(window, [mode, ...])(timestamp, cond1, ..., condN)
```

Returns the maximum number of consecutive triggered conditions within `window` (same unit as the
timestamp column type: Date, DateTime, or unsigned integer). Modes: `strict_deduplication`
(repeat of a matched condition stops the chain), `strict_order` (no intervening events),
`strict_increase` (strictly increasing timestamps), `strict_once` (count each event once),
`allow_reentry`. Pattern — per-user level, then histogram of levels:

```sql
SELECT level FROM (
  SELECT user_id,
         windowFunnel(6048000000000000)(timestamp,
             eventID = 1003, eventID = 1009, eventID = 1007, eventID = 1010) AS level
  FROM trend WHERE event_date BETWEEN '2019-01-01' AND '2019-02-02'
  GROUP BY user_id
) GROUP BY level;
```

### retention

```sql
retention(cond1, cond2, ..., cond32)   -- returns Array of UInt8 1/0
```

`cond1` is the base cohort condition; positions 2+ are 1 only if cond1 also held. Build the
curve with `sum(r[1]), sum(r[2]), ...` or `sumForEach(r)`:

```sql
SELECT uid, retention(date = '2020-01-01', date = '2020-01-02', date = '2020-01-03') AS r
FROM retention_test
WHERE date IN ('2020-01-01','2020-01-02','2020-01-03')
GROUP BY uid;
```

### sequenceMatch / sequenceCount

```sql
sequenceMatch(pattern)(timestamp, cond1, ..., condN)   -- UInt8 matched or not
sequenceCount(pattern)(timestamp, cond1, ..., condN)   -- UInt64 non-overlapping chains
```

Up to 32 UInt8 conditions; timestamp is Date/DateTime/UInt. Pattern syntax: `(?N)` = condition
N; `.*` = any number of events; `(?t OP seconds)` = time constraint between events with
operators `>=, >, <, <=, ==`.

```sql
SELECT sequenceMatch('(?1)(?2)')(time, number = 1, number = 2) FROM t;
SELECT sequenceCount('(?1).*(?2)')(time, number = 1, number = 2) FROM t;
```

Related: `sequenceMatchEvents`, `sequenceNextNode`.

### histogram / uniqUpTo / sumMapFiltered

```sql
histogram(number_of_bins)(values)   -- adaptive bins → [(lower, upper, height), ...]
uniqUpTo(N)(x)                      -- exact distinct count up to N; N+1 if exceeded (N 1-100)
SELECT SearchPhrase FROM SearchLog GROUP BY SearchPhrase HAVING uniqUpTo(4)(UserID) >= 5;
sumMapFiltered(keys_to_keep)(keys, values)   -- sumMap restricted to given keys
```

Aggregate index extras: `RESPECT NULLS` / `IGNORE NULLS` modifiers exist at the index level;
`any` aliases `first_value`, `anyLast` aliases `last_value`.

Sources: https://clickhouse.com/docs/sql-reference/aggregate-functions/reference (+ per-function
pages count, uniq, uniqcombined, uniqexact, uniqhll12, quantile, quantiles, quantileexact,
quantiletiming, quantiletdigest, quantilebfloat16, topk, grouparray, argmin, summap, any,
anylast, sum, avg, min, max, corr, covarpop, covarsamp, stddevpop, stddevsamp, varPop, varSamp,
deltasum, groupbitmap, sparkbar),
https://clickhouse.com/docs/sql-reference/aggregate-functions/combinators,
https://clickhouse.com/docs/sql-reference/aggregate-functions/parametric-functions
