---
name: functions-reference
description: Expert map of the ClickHouse function library - date/time functions (toStartOfInterval, dateDiff vs age, formatDateTime, parseDateTime), array functions and lambdas (arrayMap, arrayFilter, arrayJoin, groupArray), JSON extraction (JSONExtract vs simpleJSON), type conversion (toX/OrZero/OrNull, CAST vs accurateCast, reinterpret), conditionals (if, multiIf, coalesce), aggregate functions (count, uniq accuracy tradeoffs, quantile variants, argMax, topK, sumMap), aggregate combinators (-If, -Array, -State, -Merge, -Map), parametric aggregates (windowFunnel, retention, sequenceMatch), window functions (OVER, frames), and dictGet. Use when picking or debugging any ClickHouse function, aggregation, combinator, or window expression.
---

# ClickHouse Functions Reference

A navigable map of the ClickHouse function library: which family a capability lives in, the
marquee functions per family, and deep guidance for the highest-value areas (date/time, arrays,
JSON, type conversion, aggregates + combinators, window functions). Statement-level syntax
(SELECT clauses, operators, lambdas as syntax) is in the `clickhouse-expert:sql-dialect` skill.

## Family index

| Family | Covers | Marquee functions |
|---|---|---|
| Arithmetic | +,-,*,/ semantics, safe variants | plus, minus, divide (always Float64), intDiv, modulo, abs, gcd, intDivOrZero |
| Comparison | =,<,> as functions; NULL-safe | equals, less, greater, isNotDistinctFrom, like/ilike |
| Logical | 3-valued logic, short-circuit | and, or, not, xor |
| Conditional | branching | if, multiIf, CASE, greatest, least, clamp |
| NULL handling | wrap/unwrap Nullable | coalesce, ifNull, nullIf, assumeNotNull, isNull, toNullable, isZeroOrNull |
| Type conversion | toX + OrZero/OrNull/OrDefault, casts, parse | toInt32, toDate, toDateTime64, CAST, accurateCast, reinterpret, parseDateTimeBestEffort |
| Date & time | now/rounding/arith/format | now, toStartOfInterval, dateDiff, age, formatDateTime, addDays, toYYYYMMDD, toUnixTimestamp |
| Time windows | tumbling/hopping windows | tumble, tumbleStart, tumbleEnd, hop, windowID |
| String | byte + UTF-8 ops | length/lengthUTF8, lower/upperUTF8, substring, trimBoth, concat, leftPad, splitByChar (see splitting) |
| String search | substrings, regex (RE2), tokens | position, match, multiSearchAny, extract, extractAll, like, hasToken, countMatches |
| String replace | substitution | replaceOne, replaceAll, replaceRegexpAll, format, translate, overlay |
| Splitting/merging | string <-> array | splitByChar, splitByString, splitByRegexp, alphaTokens, arrayStringConcat, ngrams, tokens |
| Arrays | transform/filter/aggregate arrays | arrayMap, arrayFilter, arrayReduce, has/hasAll/hasAny, arraySort, arrayZip, range, indexOf |
| arrayJoin | unfold arrays to rows (special) | arrayJoin + ARRAY JOIN clause |
| Maps | Map(K,V) ops | map, mapKeys, mapValues, mapApply, mapFilter, mapContainsKey, extractKeyValuePairs |
| Tuples | tuple access/math | tuple, tupleElement, untuple, tuplePlus, tupleToNameValuePairs |
| JSON | parse/extract | JSONExtract, JSONExtractString, simpleJSONExtractUInt, JSON_VALUE, toJSONString, isValidJSON |
| URL | URL parsing | domain, path, queryString, extractURLParameter, cutToFirstSignificantSubdomain, netloc |
| IP | IPv4/IPv6 codecs, ranges | toIPv4, IPv4NumToString, IPv6StringToNum, isIPAddressInRange, IPv4CIDRToRange |
| Hash | crypto + fast hashes | cityHash64, sipHash64, xxHash64, halfMD5, MD5, SHA256, murmurHash3_64 |
| Encoding | hex/bin/space curves | hex, unhex, bin, unbin, char, mortonEncode, hilbertEncode, bitmaskToArray |
| UUID/ID | UUIDs + Snowflake IDs | generateUUIDv4, generateUUIDv7, UUIDv7ToDateTime, generateSnowflakeID, snowflakeIDToDateTime |
| Random | uniform + distributions | rand, rand64, randCanonical, randNormal, randUniform, randomString, randConstant |
| Rounding | rounding modes | round, roundBankers, floor, ceiling, truncate, roundToExp2, roundDown |
| Math | scalar math | exp, log, sqrt, pow, sin/cos/tan, sign, degrees, widthBucket, factorial |
| Bit | bitwise ops | bitAnd, bitOr, bitXor, bitShiftLeft, bitTest, bitCount, bitHammingDistance |
| Bitmap | roaring-bitmap set algebra | bitmapBuild, bitmapToArray, bitmapAnd/Or/Xor, bitmapCardinality, bitmapContains |
| Geo | coordinates, geohash, H3 | greatCircleDistance, geoDistance, pointInPolygon, geohashEncode, geoToH3, h3ToGeo, h3kRing |
| Distance/vector | norms and distances | L2Distance, cosineDistance, L1Norm, L2Normalize, dotProduct |
| Introspection | symbolization (needs allow_introspection_functions=1) | addressToLine, addressToSymbol, demangle, tid |
| Other/misc | server info, formatting, control | hostName, currentDatabase, formatReadableSize, bar, transform, materialize, throwIf, getSetting, sleep |
| Aggregates | across-row accumulation | count, sum, avg, uniq family, quantile family, argMin/argMax, groupArray, topK, sumMap, any |
| Combinators | aggregate suffixes | -If, -Array, -Map, -State, -Merge, -SimpleState, -ForEach, -Distinct, -OrNull, -OrDefault, -Resample, -ArgMin/-ArgMax |
| Parametric aggregates | two-arg-list analytics | windowFunnel, retention, sequenceMatch, sequenceCount, histogram, uniqUpTo, sumMapFiltered |
| Window functions | OVER computations | row_number, rank, dense_rank, lag/lead, lagInFrame/leadInFrame, first_value/last_value, ntile |
| Dictionary | dictionary lookups | dictGet, dictGetOrDefault, dictGetOrNull, dictHas, dictGetHierarchy, dictGetDescendants |

## Date and time

Current time: `now([tz])` is evaluated once at query analysis (constant within the query);
`now64(scale = 3[, tz])` for sub-seconds; `nowInBlock([tz])` re-evaluates per block for
long-running queries; `today()`, `yesterday()`, `UTCTimestamp()` (= `now('UTC')`).

Rounding (`toStartOf*`): `toStartOfYear/Quarter/Month/Week/Day` return Date/DateTime;
`toStartOfHour/FifteenMinutes/TenMinutes/FiveMinutes/Minute` require DateTime/DateTime64
(as of v24.8 docs — Date is not an accepted input for the sub-hour ones). `toMonday`,
`toLastDayOfMonth`, `toLastDayOfWeek` also exist. The generalized form:

```sql
toStartOfInterval(time, INTERVAL 4 HOUR)                 -- emulates time_bucket()/date_bin()
toStartOfInterval(time, INTERVAL 1 MINUTE, origin_ts)    -- align buckets to a custom origin
toStartOfInterval(timestamp, toIntervalMillisecond(100)) -- 100 ms buckets
```

Buckets align to fixed epochs per unit (e.g. DAY -> 1970-01-01, MONTH -> 1900-01); hour
intervals compute relative to midnight, so only 1-23 hour values are useful (as of v24.12 docs).

`dateDiff` vs `age` — the classic trap:

```sql
SELECT dateDiff('hour', toDateTime('2018-01-01 22:00:00'), toDateTime('2018-01-02 23:00:00')); -- 25
SELECT age('hour',      toDateTime('2018-01-01 22:30:00'), toDateTime('2018-01-02 23:00:00')); -- 24
```

`dateDiff` counts unit **boundaries crossed**; `age` counts **full elapsed units**. Both accept
units nanosecond..year (with abbreviations: `ss`, `mi`, `hh`, `dd`, `wk`, `mm`, `qq`, `yy`).
`dateTrunc(unit, dt)` truncates instead of counting.

Formatting/parsing: `formatDateTime(dt, format[, tz])` uses MySQL-style specifiers — beware
`%M` is the full **month name** and minutes are `%i`; `formatDateTimeInJodaSyntax` uses Joda
patterns. Full specifier tables: `references/datetime-functions.md`. Parsing lives on the
type-conversion page: `parseDateTime` (MySQL format), `parseDateTimeInJodaSyntax`,
`parseDateTimeBestEffort` (ISO 8601 / RFC 1123 / heuristic; `US` variants prefer MM/DD/YYYY),
each with `OrNull` / `OrZero` and `64` (sub-second) variants.

Timezones: most functions take an optional trailing timezone argument. `toTimezone(dt, tz)`
changes only the display timezone attribute, never the stored Unix seconds. `timeZoneOf(dt)`
returns the name, `timeZoneOffset(dt)` the UTC offset in seconds (DST-aware).
`toUnixTimestamp64Milli/Micro/Nano` output UTC timestamps regardless of the DateTime64 timezone
(as of v23.3 docs); `fromUnixTimestamp64*` treat input as UTC.
Arithmetic: `addDays/addMonths/...` preserve the input type; `addHours/addMinutes/addSeconds`
on a Date promote to DateTime/DateTime64(3). `date_add(unit, n, d)`, `addDate(d, INTERVAL ...)`.

Week numbering: `toWeek`/`toStartOfWeek`/`toDayOfWeek` take a `mode` argument that changes the
first day of week and the week-1 rule (mode tables in the reference). The **default mode value
is not confirmed in docs** — pass the mode explicitly. `toISOWeek(d)` == `toWeek(d, 3)`.

## Arrays and lambdas

Lambda syntax `x -> expr`, `(x, y) -> expr`; higher-order functions take the lambda first, then
one or more equal-length arrays:

```sql
SELECT arrayMap(x -> x + 2, [1, 2, 3]);                        -- [3,4,5]
SELECT arrayFilter(x -> x LIKE '%World%', ['Hello','abc World']); -- ['abc World']
SELECT arrayExists(x, y -> x = y, [1,2,3], [0,0,0]);           -- 0
SELECT arrayCount(x -> (x % 2), groupArray(number)) FROM numbers(10);  -- 5
SELECT arraySort((x) -> -x, [5,9,1,3]);                        -- [9,5,3,1]
SELECT arrayCumSum([1,1,1,1]);                                 -- [1,2,3,4]
```

`arrayReduce('agg_name', arr)` bridges to aggregate functions inside a single row:
`arrayReduce('max', [1,2,3])` → 3, `arrayReduce('uniqUpTo(3)', [...])`. Combined with
`groupArray` (builds arrays across rows) this enables ordered/positional per-group logic that
plain aggregates cannot express: `arrayReduce('avg', groupArray(x))` ≡ `avg(x)`.

Membership: `has(arr, x)`, `hasAll(arr, subset)`, `hasAny(arr, other)`, `indexOf(arr, x)`
(1-based, 0 if absent). Access: `arr[n]` (negative n counts from the end), `arraySlice`.
Structure: `arrayZip`, `arrayConcat`, `arrayFlatten`, `arrayDistinct`, `arrayCompact`
(collapses consecutive duplicates), `arrayReverse`, `range(start, end, step)`.
Enumeration: `arrayEnumerate` (positions), `arrayEnumerateUniq` (occurrence index among equals —
the standard dedup/rank trick after ARRAY JOIN), `arrayDifference` (first element 0).

`arrayJoin(arr)` unfolds one row into N rows (empty arrays produce **no** rows — wrap with
`emptyArrayToSingle()` to keep them). It affects all query sections including WHERE. Identical
repeated `arrayJoin` expressions are collapsed by common-subexpression elimination — perturb one
(`arrayJoin(arrayConcat(arr, []))`) or use the `ARRAY JOIN` clause, which unfolds multiple
same-length arrays synchronously without that issue (see `clickhouse-expert:sql-dialect`).

## JSON

Two extraction families with different tradeoffs:

- `simpleJSON*` (aliases `visitParam*`): fast, non-validating; field name must be a constant and
  is matched at **any nesting level** (no path awareness) — a same-named nested key can be picked
  up. `simpleJSONExtractUInt/Int/Float/Bool/Raw/String`, `simpleJSONHas`.
- `JSON*`: full parser with a path of keys/indices: `JSONExtractString(json, 'a', 'b', 1)`.
  Integer indices are 1-based, negative counts from the end. Missing values return type defaults
  (0, '', []) — not NULL. `JSONExtract(json, ..., 'Tuple(String, Array(Float64))')` extracts
  into an arbitrary type; also `JSONExtractKeys`, `JSONExtractKeysAndValues`, `JSONExtractRaw`,
  `JSONExtractArrayRaw`, `JSONHas`, `JSONLength`, `JSONType`, `isValidJSON`.
- SQL/JSON path: `JSON_VALUE(json, '$.path')` (scalar as String; empty string when absent —
  `function_json_value_return_type_allow_nullable = 1` for NULL), `JSON_QUERY`, `JSON_EXISTS`.
- Serialization: `toJSONString(value)` — note 64-bit-or-bigger integers are quoted by default.
  `JSONMergePatch(j1, j2, ...)` merges objects (later wins).

## Conditional and NULL handling

- `if(cond, then, else)`; `multiIf(c1, r1, c2, r2, ..., else)` — first match wins.
  `CASE WHEN` compiles to `multiIf`; `CASE x WHEN v` compiles to `caseWithExpression`.
- Result type is determined **before** evaluation: mixed branch types are promoted to the
  largest compatible type even for never-taken branches (notably surprising with DateTime64
  timezones). `short_circuit_function_evaluation` avoids evaluating inapplicable branches
  (`if(number = 0, 0, intDiv(42, number))` will not throw).
- `coalesce(x, y, ...)` first non-NULL; `ifNull(x, alt)`; `nullIf(x, y)` NULL when equal;
  `assumeNotNull(x)` strips Nullable (caller asserts no NULLs); `toNullable(x)`;
  `isZeroOrNull(x)`.
- `greatest`/`least` ignore NULL arguments as of v24.12+ (restore old NULL-poisoning with
  `least_greatest_legacy_null_behavior = 1`); mixed types promote (result may be Float64).

## Type conversion rules

- `toInt*/toUInt*/toFloat*` **silently overflow** (C++ semantics; negatives wrap for unsigned).
  `to<T>OrZero` / `to<T>OrNull` / `to<T>OrDefault(x[, d])` never throw on bad input.
- `CAST(x, 'T')` / `CAST(x AS T)` / `x::T` preserves value or raises; on overflow behaves like
  C++ (silent) — `accurateCast(x, 'T')` throws on precision loss; `accurateCastOrNull` /
  `accurateCastOrDefault` return NULL/default instead.
- CAST strips `LowCardinality` and `Nullable` traits; `to<type>` functions preserve them
  (`cast_keep_nullable` makes CAST keep Nullable).
- `reinterpret(x, 'T')` / `reinterpretAs*` reinterpret raw bytes with **no** value preservation
  — output is undefined if the target cannot represent the source.
- `toDate(num)`: numbers >= 65536 are treated as Unix timestamps, not day numbers.
- `toDecimal32/64/128/256(value, S)` + OrNull/OrZero/OrDefault (return NULL/0/default on input
  parsing errors — wording as of v23.3 docs). `toIntervalSecond..toIntervalYear(n)` build
  Interval values. `toBool` accepts 'true'/'false' (case-insensitive) or non-zero numbers.
- `toString(x)` (DateTime variant takes a timezone); `toFixedString(s, n)` pads with null
  bytes / truncates; `toTypeName(x)` for introspection.

## Aggregates: accuracy and behavior

- `count()` / `COUNT(*)` uses MergeTree metadata (near-free); `count(col)` counts non-NULL.
  `COUNT(DISTINCT x)` is powered by `count_distinct_implementation` (default `uniqExact`).
- uniq family: `uniq` — adaptive sampling (up to 65536 hashes), fast, approximate;
  `uniqCombined([HLL_precision])` — array → hash table → HyperLogLog (default precision 17
  ~96 KiB), deterministic, several times less memory and higher accuracy than uniq; use
  `uniqCombined64` beyond ~UINT_MAX cardinality (32-bit hashing degrades); `uniqHLL12` —
  fixed ~2.5 KB, larger error, not recommended; `uniqExact` — exact, unbounded memory;
  `uniqTheta` — Theta Sketch.
- quantile family: `quantile(level)(x)` — reservoir sampling (up to 8192), **non-deterministic**;
  `quantiles(l1, l2, ...)(x)` computes many levels in one pass; `quantileExact` — exact, O(n)
  memory (Low/High/Exclusive/Inclusive variants = Excel PERCENTILE.EXC/INC); `quantileTiming` —
  deterministic, exact up to ~5670 values or values < 1024, else rounded to 16 ms, input capped
  at 30,000; `quantileTDigest` — log(n) memory, non-deterministic; `quantileBFloat16` — 16-bit
  histogram, max relative error 0.78125%.
- `argMin(arg, val)` / `argMax(arg, val)` — value of `arg` at min/max `val`; ties are
  non-deterministic; pass a Tuple as `val` for tiebreaks; NULLs skipped.
- `any` (first encountered) / `anyLast` — non-deterministic; `RESPECT NULLS` modifier keeps
  NULLs; prefer min/max for determinism.
- `groupArray([max_size])(x)` — order is indeterminate; sort explicitly (`arraySort(groupArray(x))`
  or `groupArray(tuple(ts, x))` + arraySort, or `groupArraySorted`); NULLs removed. Alias
  `array_agg`. Related: `groupUniqArray`, `groupArrayLast`, `groupConcat`.
- `topK(N[, load_factor[, 'counts']])(x)` — Filtered Space-Saving, approximate (default N 10,
  max 65536; load_factor default 3); `topKWeighted`, `approx_top_k`.
- `sumMap(keys, values)` — per-key sums, returns (sorted keys, sums); `minMap`, `maxMap`,
  `sumMapFiltered`. `deltaSum` — sums positive consecutive differences (data must be sorted; in
  MVs use `deltaSumTimestamp`). `groupBitmap(expr)` — bitmap cardinality (`-State` gives the
  bitmap object usable with `bitmap*` functions).
- Statistics: `corr`, `covarPop/Samp`, `varPop/Samp`, `stddevPop/Samp` are numerically unstable
  — use the `*Stable` variants when stability matters.

## Combinators

Suffixes appended to any aggregate name (details + combination rules in
`references/aggregates-combinators.md`):

- `-If(col, cond)` — conditional aggregation without subqueries: `sumIf(x, cond)`, `countIf(cond)`.
- `-Array` — aggregate over array elements: `sumArray(arr)`, `uniqArray(arr)`; combine as
  `-ArrayIf` (Array must precede If; the condition is not an array).
- `-Map` — aggregate Map values per key: `sumMap(status_map)` returns a Map.
- `-State` / `-Merge` / `-MergeState` — intermediate aggregation states. The
  AggregatingMergeTree pattern: write `xState(...)` into `AggregateFunction(x, T)` columns
  (usually via an MV), read with `xMerge(...)`. `-SimpleState` /
  `SimpleAggregateFunction` for functions whose state is the value itself (any, min, max, sum).
  Helpers: `finalizeAggregation(state)`, `initializeAggregation('agg', vals...)`.
- `-ForEach` — element-wise aggregation across rows of arrays: `sumForEach` over [1,2], [3,4,5],
  [6,7] → [10, 13, 5].
- `-Distinct` — unique argument combinations only: `sumDistinct(x)` (= `sum(DISTINCT x)`).
- `-OrDefault` / `-OrNull` — empty-input handling: `avgOrDefault(x)` → 0 instead of NaN;
  `sumOrNull(x)` → NULL. Chainable: `avgOrNullIf(x, cond)`.
- `-Resample(start, end, step)(args, key)` — per-interval aggregation:
  `countResample(30, 75, 30)(name, age)` → [3, 2].
- `-ArgMin` / `-ArgMax` — aggregate only rows where an expression is minimal/maximal:
  `sumArgMin(col, expr)`.

## Parametric aggregates (funnels, retention, sequences)

```sql
-- Funnel: max consecutive steps within a time window, per user
SELECT level FROM (
  SELECT user_id,
         windowFunnel(6048000000000000)(timestamp,
             eventID = 1003, eventID = 1009, eventID = 1007, eventID = 1010) AS level
  FROM trend WHERE event_date BETWEEN '2019-01-01' AND '2019-02-02'
  GROUP BY user_id
) GROUP BY level;

-- Retention: cond1 is the base cohort; later positions are 1 only if cond1 held
SELECT uid, retention(date = '2020-01-01', date = '2020-01-02', date = '2020-01-03') AS r
FROM retention_test WHERE date IN ('2020-01-01','2020-01-02','2020-01-03') GROUP BY uid;
-- then: sum(r[1]), sum(r[2]), sum(r[3])  (or sumForEach(r)) to build the curve

-- Event-sequence pattern matching: (?N) = condition N, .* = any events, (?t>3600) = time gap (s)
SELECT sequenceMatch('(?1)(?2)')(time, number = 1, number = 2) FROM t;
SELECT sequenceCount('(?1).*(?2)')(time, number = 1, number = 2) FROM t;  -- non-overlapping chains
```

`windowFunnel` modes: `strict_deduplication`, `strict_order`, `strict_increase`, `strict_once`,
`allow_reentry`. Up to 32 conditions for sequence/retention functions. Also: `histogram(bins)(x)`
(adaptive bins → (lower, upper, height) tuples), `uniqUpTo(N)(x)` (exact up to N, returns N+1
beyond), `sumMapFiltered(keys)(k, v)`, `sequenceNextNode`, `sequenceMatchEvents`.

## Window functions

```sql
agg_or_window_fn(args) OVER ([PARTITION BY cols] [ORDER BY cols] [ROWS|RANGE frame] | window_name)

SELECT item, ts, value,
       sum(value) OVER (PARTITION BY item ORDER BY ts) AS running_total,
       avg(value) OVER (PARTITION BY item ORDER BY ts
                        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS ma3
FROM warehouse
WINDOW w AS (PARTITION BY item ORDER BY ts);   -- named windows also supported
```

- All standard aggregates work with OVER. Window-specific: `row_number`, `rank`, `dense_rank`,
  `percent_rank`, `cume_dist`, `first_value`, `last_value`, `nth_value`, `lag`/`lead`,
  `lagInFrame`/`leadInFrame` (frame-respecting), `ntile`, `nonNegativeDerivative`.
- Default frame with ORDER BY: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.
- Aggregates and first_value/last_value respect frames; row_number/rank family ignore frames.
- Limitations vs standard SQL: no `INTERVAL` syntax in DateTime `RANGE OFFSET` frames (use
  numeric seconds); `GROUPS` frame type unsupported.
- Replace deprecated block-scoped `neighbor()` / `runningDifference()` / `runningAccumulate()`
  with window functions (they only work within one data block — as of v24.8 docs).

## dictGet family

`dictGet('dict', attr_or_tuple_of_attrs, key_expr)` — key is UInt64 for simple-key dictionaries
or a tuple for composite keys; a miss returns the attribute's configured `<null_value>`.
`dictGetOrDefault(..., default)`, `dictGetOrNull`, `dictHas`, typed variants
(`dictGetString`, `dictGetUInt64`, ... + `OrDefault`). Hierarchies: `dictGetHierarchy`,
`dictIsIn`, `dictGetChildren`, `dictGetDescendants(d, key, level)` (level 0 = whole subtree).
Dictionary design, layouts, and sources: `clickhouse-expert:dictionaries-udfs` skill.

## Common pitfalls (documented)

- `dateDiff` counts boundaries crossed, `age` counts full units — 22:00→23:00 next day is
  25 "hours" for dateDiff.
- `formatDateTime`: `%M` = month name, `%i` = minutes (anti-strftime).
- `groupArray` order and `any`/`argMax`-tie results are non-deterministic.
- `quantile`/`quantileTDigest` are non-deterministic; use `quantileExact`/`quantileTiming`.
- `toInt*` silently wrap on overflow; `divide` never throws (returns inf/nan) but
  `intDiv`/`modulo` do throw.
- CAST drops LowCardinality/Nullable; `toDate(65536)` is a Unix timestamp.
- `arrayJoin` on an empty array emits no rows; repeated identical `arrayJoin` calls collapse.
- Plain string functions are byte-oriented — use `*UTF8` variants for multi-byte text;
  `trimLeft(s, chars)` treats the second argument as a character set, not a prefix.
- `simpleJSON*` match a field name at any nesting depth; `JSONExtract*` return type defaults
  (0/''/[]) for missing values, not NULL.
- `round()` on Float uses banker's rounding at .5, but Decimal/integer round away from zero;
  `roundBankers` is half-to-even for all types.
- `match`/`extract` regex (RE2) is not anchored — add `^`/`$`.
- Hash function values are not guaranteed stable across ClickHouse versions unless stated;
  `sipHash128` differs from the reference implementation (use `sipHash128Reference`).
- Geo coordinate functions take (lon, lat) — but `geoToH3` takes (lat, lon).

## When to read the references

Read `references/datetime-functions.md` for the full toStartOf* tables, toStartOfInterval epoch
table, toWeek/toDayOfWeek mode tables, component extractors, complete formatDateTime and Joda
specifier tables, parseDateTime* signatures, add/subtract return-type rules, and time-window
(tumble/hop) functions.
Read `references/array-functions.md` for the complete array/lambda catalog with examples,
arrayReduce/groupArray patterns, arrayJoin semantics, and map/tuple functions.
Read `references/aggregates-combinators.md` for per-aggregate accuracy/memory detail (uniq and
quantile variants), argMin/argMax/sumMap/topK specifics, the full combinator reference with the
AggregatingMergeTree -State/-Merge pattern, and parametric aggregates in depth.
Read `references/window-functions.md` for OVER grammar, frame specifications, the full function
table, behavioral notes, and worked examples.

## Sources

- https://clickhouse.com/docs/sql-reference/functions (family pages: arithmetic-functions,
  comparison-functions, logical-functions, conditional-functions, functions-for-nulls,
  type-conversion-functions, date-time-functions, time-window-functions, string-functions,
  string-search-functions, string-replace-functions, splitting-merging-functions,
  array-functions, array-join, tuple-map-functions, tuple-functions, json-functions,
  url-functions, ip-address-functions, hash-functions, encoding-functions, uuid-functions,
  random-functions, rounding-functions, math-functions, bit-functions, bitmap-functions,
  geo/coordinates, geo/geohash, geo/h3, distance-functions, in-functions, introspection,
  other-functions, ext-dict-functions)
- https://clickhouse.com/docs/sql-reference/aggregate-functions/reference (and per-function
  pages: count, uniq, uniqcombined, uniqexact, uniqhll12, quantile, quantiles, quantileexact,
  quantiletiming, quantiletdigest, quantilebfloat16, topk, grouparray, argmin, summap, any,
  anylast, sum, avg, min, max, corr, covarpop, covarsamp, stddevpop, stddevsamp, varPop,
  varSamp, deltasum, groupbitmap, sparkbar)
- https://clickhouse.com/docs/sql-reference/aggregate-functions/combinators and
  /parametric-functions
- https://clickhouse.com/docs/sql-reference/window-functions
- https://clickhouse.com/docs/use-cases/time-series/basic-operations
- Pinned official repo docs for live-page truncated tails (facts so-sourced are marked with
  "as of v24.8/v24.12/v23.3 docs"):
  raw.githubusercontent.com/ClickHouse/ClickHouse/{v24.8.4.13-lts,v24.12.6.70-stable,v23.3.22.3-lts}/docs/en/sql-reference/...
