# Data skipping indexes and projections — full reference

Contents:
1. Skip index declaration and parameters
2. Skip index types (syntax, parameters, defaults)
3. Function support matrix
4. Skip-index settings
5. ALTER syntax for skip indexes
6. Worked examples with measurements
7. When skip indexes fail; best practices
8. Projections: purposes and optimizer behavior
9. Projection syntax (CREATE / ALTER)
10. Projection settings, verification, storage strategies
11. Projections vs materialized views; limitations

## 1. Skip index declaration and parameters

Exclusive to the MergeTree table family. Declared in the columns section of `CREATE TABLE`:

```
INDEX index_name expr TYPE type(...) [GRANULARITY granularity_value]
```

Four parameters:
1. **Index name** — names the index files in each part; required for dropping/materializing.
2. **Index expression** — combines columns, operators and type-specific functions.
3. **TYPE** — determines the skip logic per indexed block.
4. **GRANULARITY** — multiplies the table's `index_granularity` to define the indexed block size (GRANULARITY 4 with 8192-row granules = 32,768-row blocks).

Two files are created per data part: `skp_idx_{index_name}.idx` (ordered expression values) and `skp_idx_{index_name}.mrk2` (corresponding offsets). The index aggregates information over blocks of `granularity_value` granules so ClickHouse can skip blocks whose stored summary cannot satisfy the condition.

## 2. Skip index types

| Type | Syntax | Parameters / defaults | Behavior and fit |
|---|---|---|---|
| `minmax` | `minmax` | none | Min/max of the expression per block (per-element for tuples). "Usually the least expensive to apply during query processing." Ideal for loosely-sorted columns and range predicates; scalar/tuple expressions only. |
| `set` | `set(max_rows)` | `0` = store all unique values | Up to `max_rows` unique values per block; when cardinality exceeds it, stores an empty set (index can no longer exclude). Effective when values are clumped within blocks but dispersed overall. Does not work with ranges. |
| `bloom_filter` | `bloom_filter([false_positive_rate])` | default fp rate `0.025`, range 0-1 | Space-efficient membership testing over many discrete values. False positives cause unnecessary block reads, never missed matches. Supported types: `(U)Int*`, `Float*`, `Enum`, `Date`, `DateTime`, `String`, `FixedString`, `Array`, `LowCardinality`, `Nullable`, `UUID`, `Map`. |
| `tokenbf_v1` (deprecated) | `tokenbf_v1(size_of_bloom_filter_in_bytes, number_of_hash_functions, random_seed)` | 3 params | Splits input into alphanumeric tokens. `String`/`FixedString`/`Map`. LIKE / EQUALS / IN / `hasToken` inside longer strings. |
| `ngrambf_v1` (deprecated) | `ngrambf_v1(n, size_of_bloom_filter_in_bytes, number_of_hash_functions, random_seed)` | 4 params | Indexes character n-grams; useful for languages without word breaks. |
| `text` | `text` | — | True inverted index over tokenized strings for deterministic full-text search; optimizes `hasAnyToken`, `hasAllTokens` and other text-search functions. |
| vector similarity | — | — | Approximate nearest-neighbour search. |

Version note: `tokenbf_v1` and `ngrambf_v1` are marked deprecated for v26.2+. "For full-text search workloads, the dedicated text index is recommended" — better search performance, more predictable behavior, greater flexibility.

## 3. Function support matrix

From the MergeTree engine reference (abbreviated to the most-used functions):

| Function | Primary Key | MinMax | ngrambf_v1 | tokenbf_v1 | Bloom Filter | Text |
|----------|:-:|:-:|:-:|:-:|:-:|:-:|
| equals (=, ==) | yes | yes | yes | yes | yes | yes |
| notEquals (!=, <>) | yes | yes | yes | yes | yes | no |
| like | yes | yes | yes | yes | no | yes |
| match | no | no | yes | yes | no | yes |
| startsWith | yes | yes | yes | yes | no | yes |
| in | yes | yes | yes | yes | yes | yes |
| has | yes | yes | yes | yes | yes | yes |
| less (<) | yes | yes | no | no | no | no |
| greater (>) | yes | yes | no | no | no | no |

Rule of thumb from the skip-index guide: `minmax` works particularly well with ranges; `set` works with unordered conditions but not ranges; bloom-filter family are unordered, effective for testing large numbers of discrete values.

## 4. Skip-index settings

| Setting | Default | Description |
|---|---|---|
| `use_skip_indexes` | `1` | "If a particular filtering condition is likely to include most granules, applying the data skipping index incurs an unnecessary, and sometimes significant, cost." Set `0` per query when unlikely to benefit. |
| `force_data_skipping_indices` | empty String (comma-separated list) | "Disables query execution if [the] specified data skipping indices weren't used" — returns an exception for any query that doesn't use the listed index. |

## 5. ALTER syntax for skip indexes

```sql
ALTER TABLE [db.]table_name [ON CLUSTER cluster] ADD INDEX [IF NOT EXISTS] name expression TYPE type [GRANULARITY value] [FIRST|AFTER name]
ALTER TABLE [db.]table_name [ON CLUSTER cluster] DROP INDEX [IF EXISTS] name
ALTER TABLE [db.]table_name [ON CLUSTER cluster] MATERIALIZE INDEX [IF EXISTS] name [IN PARTITION partition_name]
ALTER TABLE [db.]table_name [ON CLUSTER cluster] CLEAR INDEX [IF EXISTS] name [IN PARTITION partition_name]
```

- `ADD INDEX` only changes metadata — it does **not** build the index for existing data.
- `MATERIALIZE INDEX` rebuilds for a partition or the whole table — implemented as a **mutation** (`mutations_sync = 1` to wait).
- `DROP INDEX` removes description + files (mutation); `CLEAR INDEX` deletes files but keeps the description (mutation).
- All replicated via Keeper/ZooKeeper; MergeTree-family engines only.

## 6. Worked examples with measurements

Set index dropping 6102/6104 blocks:
```sql
CREATE TABLE skip_table (my_key UInt64, my_value UInt64)
ENGINE MergeTree PRIMARY KEY my_key
SETTINGS index_granularity=8192;

INSERT INTO skip_table SELECT number, intDiv(number,4096) FROM numbers(100000000);

ALTER TABLE skip_table ADD INDEX vix my_value TYPE set(100) GRANULARITY 2;
ALTER TABLE skip_table MATERIALIZE INDEX vix;

SET send_logs_level='trace';
SELECT * FROM skip_table WHERE my_value IN (125, 700);
-- Index 'vix' has dropped 6102/6104 granules.
-- 100M rows (800 MB) reduced to 32,768 rows (360 KB)
```

minmax on a correlated column (Stack Overflow posts, filter `ViewCount > 10000000` correlated with `CreationDate` ordering):
```sql
ALTER TABLE stackoverflow.posts
  (ADD INDEX view_count_idx ViewCount TYPE minmax GRANULARITY 1);
ALTER TABLE stackoverflow.posts MATERIALIZE INDEX view_count_idx;
-- before: 0.720 s, 59.55M rows, granules 8513/8545
-- after:  0.012 s, 39.11K rows, granules 23/8513
```

Definition patterns from the examples page:
```sql
INDEX ts_minmax ts TYPE minmax GRANULARITY 1                      -- range filter on timestamps
INDEX value_bf value TYPE bloom_filter(0.01) GRANULARITY 3        -- IN (7, 42, 99)
INDEX msg_ngram msg TYPE ngrambf_v1(3, 10000, 3, 7) GRANULARITY 1 -- LIKE '%timeout%'
INDEX msg_token lower(msg) TYPE tokenbf_v1(10000, 7, 7) GRANULARITY 1 -- hasToken(lower(msg), 'exception')
```

## 7. When skip indexes fail; best practices

Requirement: **a strong correlation between the primary key and the targeted non-primary column/expression**. Without it, values appear across all blocks and the index adds cost without benefit.

Documented bad case: `visitor_id` randomly scattered, uncorrelated with the timestamp primary key. For `WHERE visitor_id = 1001`, "All 32,768 values in the `visitor_id` column will be tested regardless of the type of skip index" — even if only 5 rows match, the whole block is read because the value appears at least once in it. "If a value appears even once in a data block, ClickHouse must read the entire block." ClickHouse skip indexes are not row-level secondary indexes.

Ideal candidates:
- High-cardinality expressions where individual values are **sparse** in the data (e.g. rare error codes).
- Data grouped on insert by a non-primary dimension (few distinct values per block).
- Expressions where correlation to the primary key can be engineered.

Best practices (docs):
1. Order of optimization before skip indices: optimize data types → strong primary key → materialized views → then skip indices.
2. Test on real data with realistic queries; try different types and granularity values.
3. Evaluate with `send_logs_level='trace'` and `EXPLAIN indexes=1`.
4. Evaluate index size vs granularity — lower granularity improves filtering but increases index size.
5. "When used appropriately, skip indices can provide a substantial performance boost — when used blindly, they can add unnecessary cost."
6. "Data skipping index behavior isn't easily predictable" — rigorous testing required.

## 8. Projections: purposes and optimizer behavior

Projections are "additional, hidden tables" defined at the part level with consistency guarantees and automatic query integration. Three purposes:
1. Complete reordering of the dataset.
2. Subset storage with a different ordering than the original table.
3. Precomputed aggregations (similar to materialized views), ordering aligned to the aggregation.

Optimizer: "ClickHouse automatically samples the primary keys and chooses a table that can generate the same correct result, but requires the least amount of data to be read." Queries syntactically target the base table. Since **v25.6**, multiple projections can combine their indexes for part-level filtering (one projection's index prunes regions, another narrows further before reading the base table).

Docs measurement (UK Property Price, 30.03M rows): filter by town + order by price scanned all 30.03M rows without a projection; with `prj_obj_town_price`, 2.29M rows — "from seconds to milliseconds".

## 9. Projection syntax

In `CREATE TABLE`, projection query shape: `SELECT <column list expr> [GROUP BY] <group keys expr> [ORDER BY] <expr>` (implicitly selects from the parent table).

ALTER forms:
```sql
ALTER TABLE [db.]name [ON CLUSTER cluster] ADD PROJECTION [IF NOT EXISTS] name
( SELECT <COLUMN LIST EXPR> [WHERE <expr>] [ORDER BY] )
[WITH SETTINGS ( setting_name1 = setting_value1, ... )]

ALTER TABLE [db.]name [ON CLUSTER cluster] ADD PROJECTION [IF NOT EXISTS] name
( SELECT <COLUMN LIST EXPR> [WHERE <expr>] [GROUP BY] )
[WITH SETTINGS ( setting_name1 = setting_value1, ... )]

ALTER TABLE [db.]name [ON CLUSTER cluster] DROP PROJECTION [IF EXISTS] name
ALTER TABLE [db.]table [ON CLUSTER cluster] MATERIALIZE PROJECTION [IF EXISTS] name [IN PARTITION partition_name]
ALTER TABLE [db.]table [ON CLUSTER cluster] CLEAR PROJECTION [IF EXISTS] name [IN PARTITION partition_name]
```

- Normal projection = `ORDER BY` form; aggregate projection = `GROUP BY` form.
- `WITH SETTINGS` customizes projection storage (e.g. `index_granularity`), overriding table-level.
- Without `MATERIALIZE PROJECTION`, a new projection applies **only to newly inserted data**. `MATERIALIZE PROJECTION` is a mutation; `mutations_sync = 1` makes it synchronous.

Projection indexes (MergeTree reference) — lightweight index definitions inside projections; only `basic` is currently supported:
```sql
CREATE TABLE example (
    id UInt64,
    region String,
    user_id UInt32,
    PROJECTION region_proj INDEX region TYPE basic,
    PROJECTION uid_proj INDEX user_id TYPE basic
) ENGINE = MergeTree ORDER BY id;
```

## 10. Projection settings, verification, storage strategies

| Setting | Documented state | Meaning |
|---|---|---|
| `optimize_use_projections` | enabled by default | consider projections during optimization |
| `force_optimize_projection` | disabled by default | force exclusive projection use, skipping the base table |
| `optimize_use_implicit_projections` | enabled by default | consider automatic (implicit) projections |
| `mutations_sync` | — | `1` = synchronous MATERIALIZE |

Verification:
```sql
EXPLAIN projections = 1 SELECT ...;
SELECT query, projections FROM system.query_log WHERE query_id = '<your_query_id>';
```

`_part_offset` storage strategies (v25.5+):
- **Store full columns** — fastest when filters match the projection sort order.
- **Store sorting key + `_part_offset`** — projection acts as an index; row data is read from the base table (less storage, slightly more I/O).
- Both approaches can be mixed within one projection.

## 11. Projections vs materialized views; limitations

| Feature | Projections | Materialized views |
|---------|-------------|-------------------|
| Auto-sync with source | Yes | No (explicit updates) |
| TTL flexibility | Same for source/target | Different TTLs supported |
| Lightweight deletes | No | Yes |
| Chainable | No | Yes |
| Joins in definition | No | Yes |
| WHERE clauses in definition | see conflict note below | Yes |
| Single-table querying | Yes | Requires table selection |

Limitations:
- Cannot use different TTLs between base and projection.
- Incompatible with lightweight updates and deletes.
- Cannot chain projections as source-target pairs.
- Cannot use `ALIAS` columns in projection `ORDER BY` (not physically stored) — use `MATERIALIZED` columns or inline expressions.
- Cost: increased storage and a "write-twice" performance penalty on every insert.

**Docs conflict — projection WHERE clause:** the projections concept/data-modeling pages list "No WHERE clauses in projection expressions" as a limitation, while the ALTER PROJECTION reference documents an optional `[WHERE <expr>]` and states "When a projection defines a WHERE clause, only rows matching the predicate are materialized." Likely a newer capability not yet reflected in the comparison table — verify against your target ClickHouse version before relying on it.
