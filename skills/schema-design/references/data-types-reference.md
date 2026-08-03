# ClickHouse data types — reference with selection rules

Contents:
1. Integers
2. Floats and Decimal
3. String and FixedString
4. Date and time types
5. UUID, Enum, Bool, IPv4/IPv6
6. Composite types: Array, Tuple, Map, Nested
7. Nullable
8. LowCardinality
9. JSON (native type)
10. Dynamic and Variant
11. Geo types
12. AggregateFunction / SimpleAggregateFunction
13. Selection best practices
14. Type-conversion pitfalls

Introspection: `system.data_type_families` lists all types with `alias_to`, `case_insensitive`, and `introduced_in` (authoritative for version questions).

## 1. Integers

Signed `Int8/16/32/64/128/256`, unsigned `UInt8/16/32/64/128/256`.

| Type | Range |
|---|---|
| Int8 | -128 … 127 |
| Int16 | -32768 … 32767 |
| Int32 | -2147483648 … 2147483647 |
| Int64 | -9223372036854775808 … 9223372036854775807 |
| UInt8 | 0 … 255 |
| UInt16 | 0 … 65535 |
| UInt32 | 0 … 4294967295 |
| UInt64 | 0 … 18446744073709551615 |

Int128/256 and UInt128/256 extend to ±2^127/2^255 and 2^128-1/2^256-1. SQL-standard aliases exist (`TINYINT`→Int8, `SMALLINT`→Int16, `INT`/`INTEGER`→Int32, `BIGINT`→Int64, unsigned variants, etc.). Width parameters like `INT(32)` are accepted but ignored. Conversions follow C++ semantics — casting to a smaller type may silently lose data.

## 2. Floats and Decimal

- `Float32` (C `float`), `Float64` (C `double`). Rounding errors apply (`SELECT 1 - 0.9` → `0.09999999999999998`); `Inf`/`-Inf`/`NaN` supported.
- **NaN pitfall**: different operations produce NaNs with different bit patterns, so `DISTINCT`/`GROUP BY`/`uniqExact` treat them as distinct values. Canonicalize with `if(isNaN(x), CAST('nan' AS Float64), x)`.
- `BFloat16` — 16-bit ML format (8-bit exponent, 7-bit mantissa); convert via `toFloat32()`/`toBFloat16()`; "Most other operations are not supported."
- **Money/exact math → `Decimal`**, per the docs tip on the float page.

`Decimal(P, S)` — precision P in [1:76], scale S in [0:P]. `Decimal(P)` = `Decimal(P, 0)`; bare `Decimal` = `Decimal(10, 0)`.

| P range | Concrete type | Value range |
|---|---|---|
| 1–9 | Decimal32(S) | ±10^(9-S) exclusive |
| 10–18 | Decimal64(S) | ±10^(18-S) |
| 19–38 | Decimal128(S) | ±10^(38-S) |
| 39–76 | Decimal256(S) | ±10^(76-S) |

Operation scale rules: add/sub → `max(S1,S2)`; multiply → `S1+S2`; divide → `S1`. Operations mixing Decimal and Float are not defined — cast explicitly. Excess fraction digits are discarded (not rounded); excess integer digits throw. **Warning: "Overflow check is not implemented for Decimal128 and Decimal256. In case of overflow incorrect result is returned, no exception is thrown."** (`decimal_check_overflow` toggles validation for the smaller types.)

## 3. String and FixedString

- `String` — arbitrary length, arbitrary bytes (no encoding concept; store UTF-8 by convention; `length` counts bytes, `lengthUTF8` code points). Replaces `VARCHAR`, `BLOB`, `CLOB` etc.; `VARCHAR(255)`-style parameters are ignored.
- `FixedString(N)` — exactly N bytes. Efficient for binary IP forms, language/currency codes, binary hashes (`FixedString(16)` for MD5, `FixedString(32)` for SHA256).
  - Shorter values are null-padded; longer values throw `Too large value for FixedString(N)`.
  - **Pitfall**: `WHERE name = 'a'` matches (equality pads the literal) but `WHERE name LIKE 'a'` returns 0 rows (LIKE does not pad — use `LIKE 'a\0'`). `length()` always returns N; `empty()` returns 1 for all-null-bytes values.

## 4. Date and time types

| Type | Size | Range | Resolution |
|---|---|---|---|
| `Date` | 2 bytes | 1970-01-01 … 2149-06-06 | day |
| `Date32` | 4 bytes | 1900-01-01 … 2299-12-31 | day (0 = 1970-01-01, negative before) |
| `DateTime([tz])` | 4 bytes | 1970-01-01 00:00:00 … 2106-02-07 06:28:15 | 1 s |
| `DateTime64(precision, [tz])` | Int64 ticks | 0000-01-01 … 9999-12-31 for precision ≤ 7 | 10^-precision s |
| `Time` | Int32 seconds | -999:59:59 … 999:59:59 | 1 s (duration/clock-offset style) |
| `Time64(precision)` | Decimal64 | same, fractional digits | 10^-precision s |

- `DateTime` stores a UTC Unix timestamp; a column timezone (`DateTime('Asia/Istanbul')`) changes only text parsing/rendering, not storage.
- `DateTime64` precision 0–9 (default 3). **Ranges narrow at high precision**: precision 8 maxes ~4892-10-07; precision 9 covers only 1677-09-21 … 2262-04-11.
- `DateTime64` values are NOT auto-converted from `String` (unlike DateTime); `toDateTime64(1546300800.123, 3)` treats input as a decimal with explicit precision.
- DST behavior: ambiguous times (clocks back) resolve to the earlier occurrence; non-existent times (clocks forward) shift back to the last valid time — "+1 hour" can appear as a no-op or a 2-hour jump around transitions.
- Performance: "the Date type is generally faster and more compressible than DateTime"; prefer `DateTime` over `DateTime64` unless sub-second precision is essential.
- `Interval` types (`IntervalDay`, `IntervalMonth`, ... NANOSECOND through YEAR) combine arithmetically with Date/DateTime: `now() + INTERVAL 4 DAY`.

## 5. UUID, Enum, Bool, IPv4/IPv6

- `UUID` — 16 bytes; nil default `00000000-...-000000000000`; generate with `generateUUIDv4()` (and `generateUUIDv7()` appears in docs examples). Supports only String-type functions (min/max/count); no arithmetic/sum/avg. **Sorting pitfall**: UUIDs are "sorted by their second half" — bad for UUIDv7 in a primary index; workaround `PRIMARY KEY (UUIDv7ToDateTime(uuid))`.
- `Enum8('a' = 1, ...)` (≤256 values, [-128,127]) / `Enum16` (≤65536, [-32768,32767]); `Enum('a','b')` auto-numbers from 1. Insert validation: unknown values throw. Comparisons/ORDER BY/GROUP BY use the numeric value. Stored as Int8/Int16 in RAM. ALTER can add/remove members and convert Enum8↔Enum16, but changing an existing member's number throws. NULL requires `Nullable(Enum8(...))`.
- `Bool` — stored as UInt8; accepts `true`/`false` and `1`/`0`; renders `true`/`false`. `true == 1` yields a `UInt8` result type.
- `IPv4` — 4 bytes (UInt32); `IPv6` — 16 bytes (UInt128 big-endian). Text I/O in standard notation; IPv4 and IPv4-mapped IPv6 compare equal (`toIPv4('127.0.0.1') = toIPv6('::ffff:127.0.0.1')` → 1).

## 6. Composite types: Array, Tuple, Map, Nested

- `Array(T)` — T can be any type including arrays. Literals: `[1, 2]` or `array(1, 2)`; common supertype inferred (NULL element → `Array(Nullable(...))`; incompatible types throw). **1-indexed**; negative indexes count from the end; out-of-bounds returns the default value. Subcolumn `arr.size0` (and `size1`, ... for nested dims) reads lengths without reading data; `Array(Tuple(...))` exposes per-field subcolumns (`arr.field1`).
- `Tuple(T1, T2, ...)` — heterogeneous; named form `Tuple(s String, i Int64)` allows access by name (`a.s`) or 1-based index (`a.2` = `tupleElement(a, 2)`). Compared element-by-element left to right. `Nullable(Tuple(...))` is beta behind `enable_nullable_tuple_type = 1`.
- `Map(K, V)` — K any type except Nullable / LowCardinality-nested-Nullable. `m[k]` returns the value type's **default** for missing keys (cannot distinguish missing vs stored-zero). Internally `Array(Tuple(K, V))`; keys are NOT unique. Subcolumns `m.keys` / `m.values` avoid reading the whole column.
- `Nested(name1 T1, ...)` — "a table inside a cell": stored as parallel arrays (`Goals.ID` is `Array(UInt32)`), all arrays in a row must have the same length. Query scalars via `ARRAY JOIN`, or use `has()`/`arrayExists()`. `flatten_nested = 1` by default; multi-level nesting needs `flatten_nested = 0`.

## 7. Nullable

- `Nullable(T)` stores a separate NULL-mask file alongside the values file. "Using Nullable almost always negatively affects performance, keep this in mind when designing your databases."
- Cannot wrap Array/Map/Tuple (only their elements). "A Nullable type field can't be included in table indexes."
- `NULL` is the default value of any Nullable column. Find NULLs cheaply via the `n.null` subcolumn.
- Prefer non-nullable columns with sentinel defaults unless empty-vs-null distinction is a hard requirement.

## 8. LowCardinality

- `LowCardinality(T)` applies dictionary coding; allowed base types: "String, FixedString, Date, DateTime, and numbers excepting Decimal".
- Thresholds (documented): < 10,000 distinct values → mostly higher read/store efficiency; > 100,000 distinct values → "can perform worse in comparison with using ordinary data types".
- `LowCardinality(String)` is the standard choice for bounded string domains (towns, licenses, tags).
- Note: the interaction between codecs and LowCardinality dictionaries is not documented — measure with `system.columns` before layering codecs on LowCardinality columns.

## 9. JSON (native type)

**Production-ready in ClickHouse OSS since 25.3** — not recommended in earlier versions.

```sql
<column_name> JSON
(
    max_dynamic_paths=N,      -- default 1024: paths stored as real sub-columns
    max_dynamic_types=M,      -- default 32, range 1-255
    some.path TypeName,       -- typed path hint (dedicated typed sub-column)
    SKIP path.to.skip,        -- never stored
    SKIP REGEXP 'paths_regexp'
)
```

- Storage: typed paths → dedicated sub-columns; other paths → `Dynamic` sub-columns up to `max_dynamic_paths`; overflow → a shared data structure (readable but slower).
- Reading: `json.a.b` (Dynamic unless hinted), `json.a.b.:Float64` (typed read), `json.^a` (sub-object as JSON), `json.a[]` (arrays of objects), cast with `json.a.g::UInt64`.
- Introspection: `JSONAllPaths`, `JSONAllPathsWithTypes`, `JSONDynamicPaths`, `JSONSharedDataPaths` (+ `...WithTypes` variants).
- ALTER: "Only ALTER from a String type is supported" (`ALTER TABLE t MODIFY COLUMN json JSON`). Changing `max_dynamic_paths` triggers a full rewrite mutation. Lazy type hints (metadata-only hint addition) are experimental behind `allow_experimental_json_lazy_type_hints`.
- Official tips: hint as many typed paths as possible; SKIP paths you will never read; don't raise `max_dynamic_paths` above ~10,000 (local FS) / 1,024 (remote FS); if documents are opaque blobs, use `String` instead.
- Documented costs: slower INSERTs, slower whole-object reads vs String, storage overhead for sub-columns.

## 10. Dynamic and Variant

- `Dynamic(max_types=N)` (default 32, max 254) — single column holding values of many types; overflow types go to shared data. Read via subcolumns `d.Int64`, `dynamicType(d)`, `dynamicElement(d, 'T')`. Not allowed in GROUP BY/ORDER BY keys by default (`allow_suspicious_types_in_order_by` / `_in_group_by` to override).
- `Variant(T1, T2, ...)` — closed union; nested types cannot be Nullable/Variant. Read via `v.String`, `variantElement(v, 'String')`, `variantType(v)`. Since v26.1, functions apply per-variant automatically.
- **Comparison pitfall (both types)**: values of different underlying types compare by **type name**, lexicographically — `UInt32` vs `Int64` values are never compared numerically.

## 11. Geo types

`Point` = `Tuple(Float64, Float64)`; `Ring`/`LineString`/`MultiPoint` = `Array(Point)`; `MultiLineString` = `Array(LineString)`; `Polygon` = `Array(Ring)` (first ring = outer boundary, rest = holes); `MultiPolygon` = `Array(Polygon)`. `readWKT()` parses Well-Known Text.

## 12. AggregateFunction / SimpleAggregateFunction

- `AggregateFunction(func, arg_types...)` — serialized intermediate state, e.g. `AggregateFunction(uniq, UInt64)`, `AggregateFunction(quantiles(0.5, 0.9), UInt64)`. Write with `-State` combinators (`uniqState(UserID)`); read with `-Merge` combinators (`uniqMerge(state)`). Binary, implementation-specific representation.
- `SimpleAggregateFunction(func, arg_types...)` — stores the plain value (state = result), no combinators needed, better performance. Supported funcs: `any`, `any_respect_nulls`, `anyLast`, `anyLast_respect_nulls`, `min`, `max`, `sum`, `sumWithOverflow`, `groupBitAnd/Or/Xor`, `groupArrayArray`, `groupUniqArrayArray`, `groupUniqArrayArrayMap`, `sumMap`, `minMap`, `maxMap`.

## 13. Selection best practices

1. Use strict types (not String for numbers/dates).
2. Avoid Nullable unless required to distinguish empty vs null.
3. Minimize numeric precision — smallest bit-width that fits the observed range.
4. Coarsest date/time precision that meets requirements.
5. `LowCardinality` under ~10k distinct values.
6. `FixedString` only for strictly fixed-length codes.
7. `Enum8`/`Enum16` for closed sets (also gives insert validation).

Range/uniqueness probe:

```sql
SELECT * APPLY min, * APPLY max, * APPLY uniq FROM table FORMAT Vertical;
```

Documented worked result (Stack Overflow posts): inferred all-`Nullable(Int64)`/`Nullable(DateTime64)` Parquet schema tightened to `Enum8` for PostTypeId, `UInt32` ViewCount, `UInt16` AnswerCount, `UInt8` CommentCount/FavoriteCount, `LowCardinality(String)` ContentLicense, `DateTime` CreationDate.

## 14. Type-conversion pitfalls

- `CAST(x, T)` / `CAST(x AS T)` / `x::T` — throws if the value can't be represented. **`CAST` strips `LowCardinality` and `Nullable` traits; `to<Type>` functions preserve them** (`cast_keep_nullable = 1` preserves Nullable in CAST).
- `accurateCast(x, T)` — stricter: throws on any precision loss. `accurateCastOrNull` → NULL on failure; `accurateCastOrDefault(x, T[, default])` → default on failure.
- `toXOrZero` / `toXOrNull` / `toXOrDefault` families — non-throwing parse variants.
- **The 65536 rule**: converting `UInt32/Int32/UInt64/Int64` to `Date`, a value ≥ 65536 is treated as a Unix timestamp, below that as days-since-epoch. `toDate(17897)` and `toDate(1546300800)` both give 2019-01-01.
- DateTime ↔ number conversions use seconds since Unix epoch.
