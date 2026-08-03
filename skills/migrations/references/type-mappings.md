# Per-source data type mappings to ClickHouse

Contents:
1. PostgreSQL
2. Snowflake
3. BigQuery
4. Redshift
5. MySQL (status)
6. Cross-source mapping advice

All tables reproduced from the official migration/appendix pages. Treat the ClickHouse column as the *default* mapping — the migration guides consistently recommend tightening types further (smaller ints, Enum, LowCardinality, non-Nullable) after profiling the data.

## 1. PostgreSQL

From `/docs/integrations/postgresql/data-type-mappings`:

| Postgres type | ClickHouse type |
|---|---|
| `DATE` | Date |
| `TIMESTAMP` | DateTime |
| `REAL` / `FLOAT4` | Float32 |
| `DOUBLE` | Float64 |
| `DECIMAL`, `NUMERIC` | Decimal |
| `SMALLINT` | Int16 |
| `INTEGER` | Int32 (Nullable(Int32) when nullable) |
| `BIGINT` | Int64 |
| `SERIAL` | UInt32 |
| `BIGSERIAL` | UInt64 |
| `TEXT`, `CHAR`, `BPCHAR`, `VARCHAR` | String |
| `BIT`, `BIT VARYING` | String |
| `BYTEA` | String |
| `BOOLEAN` | Bool |
| `GEOGRAPHY`, `GEOMETRY` | Point, Ring, Polygon, MultiPolygon |
| `INET` | IPv4, IPv6 |
| `MACADDR`, `CIDR` | String |
| `HSTORE` | Map(K, V), Map(K, Variant) |
| `UUID` | UUID |
| `ARRAY<T>` | Array(T) |
| `JSON` | String, Variant, Nested, Tuple |
| `JSONB` | String |

Special rule (PostgreSQL database engine page): `numeric(p, 0)` with `p > 76` (the `Decimal256` maximum) maps to `Int256`; values outside the `Int256` range are rejected with an error.

## 2. Snowflake

From `/docs/get-started/migrate/snowflake/sql-translation-reference`:

| Snowflake | ClickHouse | Note |
|---|---|---|
| `NUMBER` | `Decimal` | "ClickHouse supports twice the precision and scale than Snowflake - 76 digits vs. 38." |
| `FLOAT`, `FLOAT4`, `FLOAT8` | `Float32`, `Float64` | all Snowflake floats are 64-bit |
| `VARCHAR` | `String` | |
| `BINARY` | `String` | |
| `BOOLEAN` | `Bool` | |
| `DATE` | `Date`, `Date32` | "DATE in Snowflake offers a wider date range than ClickHouse" |
| `TIME(N)` | `DateTime`, `DateTime64(N)` | no direct equivalent; DateTime64 shares the precision concept |
| `TIMESTAMP` / `TIMESTAMP_LTZ` / `TIMESTAMP_NTZ` / `TIMESTAMP_TZ` | `DateTime`, `DateTime64` | both support optional timezone parameters |
| `VARIANT` | `JSON`, `Tuple`, `Nested` | exported to Parquet as JSON strings — transform with `JSONExtract` on insert (the page's "JSON type is experimental" note predates the type's production-ready status in 25.3) |
| `OBJECT` | `Tuple`, `Map`, `JSON` | ClickHouse requires strongly-typed values |
| `ARRAY` | `Array`, `Nested` | ClickHouse arrays are strongly typed; Snowflake uses VARIANT elements |
| `GEOGRAPHY`, `GEOMETRY` | `Point`, `Ring`, `Polygon`, `MultiPolygon` | ClickHouse applies coordinate systems at query time |

ClickHouse-exclusive types called out by the page: `IPv4`, `IPv6`, `FixedString`, `LowCardinality`, `Enum`, `UUID`, and `Array(Float32)` for vectors.

## 3. BigQuery

From the BigQuery migration guide:

| BigQuery | ClickHouse |
|---|---|
| ARRAY | Array(t) |
| NUMERIC | Decimal(P, S), Decimal32(S), Decimal64(S), Decimal128(S) |
| BIGNUMERIC | Decimal256(S) |
| BOOL | Bool |
| BYTES | FixedString |
| DATE | Date32 |
| DATETIME | DateTime, DateTime64 |
| FLOAT64 | Float64 |
| GEOGRAPHY | Geo Data Types |
| INT64 | UInt8..UInt256, Int8..Int256 (choose the smallest that fits) |
| INTERVAL | expression or date-time functions (no direct type) |
| JSON | JSON |
| STRING | String (bytes) |
| STRUCT | Tuple, Nested |
| TIME | DateTime64 |
| TIMESTAMP | DateTime64 |

Array function mapping: `ARRAY_CONCAT`→`arrayConcat`, `ARRAY_LENGTH`→`length`, `ARRAY_REVERSE`→`arrayReverse`, `ARRAY_TO_STRING`→`arrayStringConcat`, `GENERATE_ARRAY`→`range`. Pattern translations: `ARRAY(subquery)`→`groupArray()`, `UNNEST`→`ARRAY JOIN`, filter-via-UNNEST→`arrayFilter()`, zip→`arrayZip()`, aggregate-via-UNNEST→`arraySum()`/`arrayAvg()`/`arrayReduce()`.

## 4. Redshift

From `/docs/get-started/migrate/redshift/sql-translation-reference`:

| Redshift | ClickHouse |
|---|---|
| SMALLINT | Int8* |
| INTEGER | Int32* |
| BIGINT | Int64* |
| DECIMAL | UInt128, UInt256, Int128, Int256, Decimal(P, S), Decimal32(S), Decimal64(S), Decimal128(S), Decimal256(S) |
| REAL | Float32 |
| DOUBLE PRECISION | Float64 |
| BOOLEAN | Bool |
| CHAR | String, FixedString |
| VARCHAR** | String |
| DATE | Date32 |
| TIMESTAMP / TIMESTAMPTZ | DateTime, DateTime64 |
| TIME / TIMETZ | DateTime, DateTime64 |
| GEOMETRY / GEOGRAPHY | Geo Data Types |
| HLLSKETCH | AggregateFunction(uniqHLL12, X) |
| SUPER | Tuple, Nested, Array, JSON, Map |
| VARBYTE** | String with Bit and Encoding functions |

\* ClickHouse also offers unsigned integers (UInt8, UInt32, UInt64) with extended ranges.
\*\* ClickHouse `String` is unlimited by default; length can be constrained with Constraints.

DDL translation: Redshift `SORTKEY (col1, col2)` ⇒ MergeTree `ORDER BY (col1, col2)`. Redshift PRIMARY KEY enforces constraints and guides distribution; ClickHouse's builds a sparse index for disk ordering and compression. No VACUUM/ANALYZE needed for newly added data.

## 5. MySQL (status)

**There is no official MySQL→ClickHouse type-mapping table** in the docs equivalent to the ones above, and no standalone MySQL migration guide (`/get-started/migrate/mysql` returns 404). The `mysql_datatypes_support_level` setting governs mapping in the MySQL engine/function context. Do not fabricate a mapping table; use `DESCRIBE TABLE mysql(...)` against the live source to see what ClickHouse infers, then optimize types manually.

## 6. Cross-source mapping advice

- Inspect before creating: `DESCRIBE TABLE postgresql(...)`/`mysql(...)`/`s3(...)` with `SETTINGS describe_compact_output = 1`.
- Schema inference from Parquet yields all-`Nullable` columns — strip `Nullable` unless NULL≠default matters.
- Profile ranges to shrink integers: `SELECT * APPLY min, * APPLY max, * APPLY uniq FROM table FORMAT Vertical;`
- Prefer `Enum` (validation) or `LowCardinality(String)` (flexibility) for bounded string domains; `DateTime` over `DateTime64` unless sub-second precision is required.
- Detailed per-type ranges and pitfalls: `clickhouse-expert:schema-design` skill.
