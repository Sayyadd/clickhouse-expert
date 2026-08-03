---
name: schema-design
description: ClickHouse schema design - choosing a MergeTree-family table engine (MergeTree, ReplacingMergeTree, SummingMergeTree, AggregatingMergeTree, CollapsingMergeTree, VersionedCollapsingMergeTree), designing ORDER BY / PRIMARY KEY around the sparse primary index, PARTITION BY strategy, data type selection (LowCardinality, Nullable, DateTime64, Decimal, Enum, JSON, Array/Map/Tuple/Nested, AggregateFunction), compression codecs, TTL clauses, and skip indexes / projections at DDL time. Use when writing CREATE TABLE statements, choosing a table engine, designing ordering or partitioning keys, picking column types or codecs, or modeling upserts/deduplication with ReplacingMergeTree.
---

# ClickHouse Schema Design

This skill covers the design decisions made at `CREATE TABLE` time that are hard to change later: engine choice, `ORDER BY`/`PRIMARY KEY`, `PARTITION BY`, column types, codecs, TTL, skip indexes, and projections. Docs guidance: "Ordering keys must be defined on table creation and can't be added" (extending the sorting key with a newly added column is the one lightweight exception), so getting these right up front is critical for compression and query performance.

## Engine decision guide (MergeTree family)

| Need | Engine | Merge-time behavior | Uniqueness / grouping key |
|---|---|---|---|
| Append-only analytics (default) | `MergeTree()` | plain merge, preserves sort order | n/a |
| Upserts, keep latest row per key | `ReplacingMergeTree([ver [, is_deleted]])` | keeps last-inserted row, or max-`ver` row | `ORDER BY` |
| Pre-summed counters | `SummingMergeTree([columns])` | sums numeric non-key columns; drops all-zero rows | sorting key |
| Incremental aggregation states | `AggregatingMergeTree()` | merges `AggregateFunction`/`SimpleAggregateFunction` states | sorting key |
| State/cancel row pairs, in-order writes | `CollapsingMergeTree(Sign)` | collapses adjacent state(+1)/cancel(-1) pairs; order-sensitive | sorting key |
| Same, but out-of-order writes | `VersionedCollapsingMergeTree(sign, version)` | deletes pairs with same PK+version and opposite sign; order-insensitive | primary key + version |
| Graphite metrics rollup | `GraphiteMergeTree(config_section)` | rolls up by regexp/age/precision patterns | Path/Time |

Three rules that govern every engine in this family:

1. **All special merge logic runs only at merge time.** "Data deduplication occurs only during a merge. Merging occurs in the background at an unknown time, so you can't plan for it." Queries must tolerate unmerged data (duplicates, unsummed rows, uncollapsed pairs).
2. **Uniqueness is determined by the `ORDER BY` clause, not the `PRIMARY KEY`.** The primary key does not enforce uniqueness anywhere in ClickHouse.
3. **Merges never cross partitions.** Duplicates in different partitions are never collapsed — partition by a key that never changes for a logical row.

### Reading merge-logic tables: FINAL and its alternatives

`SELECT ... FROM t FINAL` fully merges data at query time (works on Replacing/Summing/Aggregating/Collapsing/VersionedCollapsing). Cost: "requires additional compute and memory resources because the processing that normally would occur at merge time must occur in memory"; may read extra primary key columns; PREWHERE is not applied when filters skip key columns. (Whether projections apply to `FINAL` queries is not stated in current docs — verify with `EXPLAIN` on your version.) Cheaper alternatives:

```sql
-- argMax over the version column (no FINAL)
SELECT PostTypeId, Id,
       argMax(Score, Version) AS latest_score
FROM posts_updateable
GROUP BY PostTypeId, Id;

-- LIMIT 1 BY on version-descending order (no FINAL)
SELECT * FROM posts_updateable
ORDER BY PostTypeId, Id, Version DESC
LIMIT 1 BY PostTypeId, Id;

-- Partition-parallel FINAL (documented ~2.35x faster on a partitioned table)
SET do_not_merge_across_partitions_select_final = 1;
SELECT toYear(CreationDate) AS year, sum(AnswerCount)
FROM posts_with_part FINAL
GROUP BY year;
```

For CollapsingMergeTree/VersionedCollapsingMergeTree, the merge-state-safe aggregation is `sum(x * Sign) ... GROUP BY key HAVING sum(Sign) > 0`. For SummingMergeTree you must still write `sum() + GROUP BY` — the engine is an optimization, not a correctness guarantee.

Full per-engine parameters, semantics and examples: `references/engine-reference.md`.

## Canonical CREATE TABLE grammar

```sql
CREATE TABLE [IF NOT EXISTS] [db.]table_name [ON CLUSTER cluster]
(
    name1 [type1] [[NOT] NULL] [DEFAULT|MATERIALIZED|ALIAS|EPHEMERAL expr1]
    [COMMENT ...] [CODEC(codec1)] [STATISTICS(stat1)] [TTL expr1]
    [PRIMARY KEY] [SETTINGS (name = value, ...)],
    ...
    INDEX index_name1 expr1 TYPE type1(...) [GRANULARITY value1],
    ...
    PROJECTION projection_name_1 (SELECT <COLUMN LIST EXPR> [GROUP BY] [ORDER BY])
) ENGINE = MergeTree()
ORDER BY expr
[PARTITION BY expr]
[PRIMARY KEY expr]
[SAMPLE BY expr]
[TTL expr [DELETE|TO DISK 'xxx'|TO VOLUME 'xxx'...] [WHERE conditions]
[GROUP BY key_expr [SET v1 = aggr_func(v1)...]]]
[SETTINGS name = value, ...]
```

`ORDER BY` is the only mandatory clause after the engine. `INDEX` and `PROJECTION` are declared inside the column list, not after the engine. `MergeTree()` takes no engine parameters (Replacing/Summing/Collapsing variants do).

## Designing ORDER BY / PRIMARY KEY

How the sparse primary index works:

- Each part is sorted by the primary key and split into **granules** — "the smallest indivisible data set that ClickHouse reads when selecting data". Default `index_granularity = 8192` rows; `index_granularity_bytes` (10 MiB) adapts granule boundaries by size.
- One index entry (**mark**) per granule, holding the key values of the granule's first row. Sparse => the index fits in memory (`primary.idx` per part).
- Filtering on the **first** key column uses binary search; filtering on a later key column uses the **generic exclusion search**, which "is most effective when the predecessor key column has low(er) cardinality". With a high-cardinality first column, filters on the second column exclude almost nothing (documented: 8.81M of 8.87M rows read).
- Usable predicates: `=`, `!=`, `IN`, `LIKE` with fixed prefix, `<`, `>`, `<=`, `>=`, and deterministic expressions over key columns.

Design rules (all documented):

1. "Prioritize columns frequently used in query filters, especially those that exclude large numbers of rows." "4-5 [columns are] typically sufficient."
2. **Order key columns by ascending cardinality.** This maximizes both the exclusion search and compression — the docs measured the same `UserID` column at 11.24 MiB with descending-cardinality ordering vs 877.47 KiB ascending (~12x), and a low-cardinality-first key gave a ~4x query speedup (59.82M → 196.53K rows processed).
3. The primary key defaults to the sorting key. Declare a separate `PRIMARY KEY` only when it should be a **prefix** of a longer `ORDER BY` (mandatory constraint) — typical for Summing/AggregatingMergeTree, where all dimensions go in `ORDER BY` but only the scan prefix goes in `PRIMARY KEY`.
4. "A long primary key will negatively affect the insert performance and memory consumption, but extra columns in the primary key do not affect ClickHouse performance during SELECT queries."
5. `ORDER BY tuple()` = no primary key, insertion order (rarely what you want).
6. `Nullable` columns cannot be key columns by default (`allow_nullable_key = 0`).

Verify index effectiveness with `EXPLAIN indexes = 1` (shows granules selected vs total) or the `mergeTreeIndex` table function. For query-side tuning, use the `clickhouse-expert:query-optimization` skill.

## PARTITION BY best practices

> "Partitioning is primarily a data management technique and not a query optimization tool."

- "In most cases, you don't need a partition key, and if you do need to partition, generally you do not need a partition key more granular than by month" (`PARTITION BY toYYYYMM(date)`).
- **Keep partition-key cardinality low.** Official pages give slightly different ceilings ("fewer than 100 - 1,000 distinct values" on one page, "under 1,000-10,000" on another, "more than about a thousand partitions" is too many on a third). Safe common ground: low hundreds of partitions, never thousands.
- Why: each `INSERT` creates at least one part **per partition touched**, and merges never cross partitions. High-cardinality partition keys fragment data into small parts that can never merge → inserts get delayed at `parts_to_delay_insert` (1000 active parts in a partition) and rejected with "Too many parts" at `parts_to_throw_insert` (3000).
- "Don't partition your data by client identifiers or names. Instead, make a client identifier or name the first column in the ORDER BY expression."
- What partitioning IS for: cheap retention (`DROP PARTITION`, TTL with `ttl_only_drop_parts`), tiered storage moves, bulk ops (attach/detach/replace), plus free MinMax-index pruning on partition-key columns. For those operations, use the `clickhouse-expert:data-management` skill.
- Cross-partition queries are typically slower than on an unpartitioned table (more parts to read).

## Data type selection

Rules from the official best-practices page, in priority order:

| Rule | Detail |
|---|---|
| Use strict types | Numeric/date data in numeric/date columns, never `String` |
| Avoid `Nullable` | Separate NULL-mask file per column; "almost always negatively affects performance"; can't be in table indexes. Use only to distinguish empty vs null |
| Smallest int that fits | Probe ranges first, then e.g. 0–135 → `UInt8`. Full ranges in the reference |
| Coarsest date/time that works | `Date` (2 bytes) < `DateTime` (4 bytes) < `DateTime64`. "Prefer DateTime over DateTime64 unless millisecond or finer precision is essential" |
| `LowCardinality(String)` | For < ~10,000 distinct values (dictionary encoding); can perform worse than plain types above 100,000 distinct values |
| `Enum8`/`Enum16` | Closed sets of labels; validates on insert; stored as Int8/Int16 |
| `FixedString(N)` | Only strictly fixed-length values (currency/language codes, binary hashes) |
| `Decimal(P,S)` | Money and exact math — never `Float*`. Note: no overflow check on Decimal128/256 |
| `UUID` | 16 bytes; but sorted by second half — bad as leading PK column for UUIDv7 (workaround: `PRIMARY KEY (UUIDv7ToDateTime(uuid))`) |
| `IPv4`/`IPv6` | 4/16-byte binary storage, cross-comparable |
| `JSON` | Native type, **production-ready since 25.3**. Use for dynamic/unpredictable structure; declare typed path hints + `SKIP` paths. Opaque blobs → plain `String` |
| `Array`/`Map`/`Tuple`/`Nested` | Known repeated structure. `Nested` = parallel arrays (all same length per row); `Map` lookups return the value type's default for missing keys |
| `AggregateFunction` / `SimpleAggregateFunction` | Pre-aggregated states for AggregatingMergeTree; Simple* needs no `-State`/`-Merge` combinators and performs better where supported |

Probe an existing table before choosing types (expensive but thorough):

```sql
SELECT * APPLY min, * APPLY max, * APPLY uniq FROM table FORMAT Vertical;
```

Full type list with exact ranges and per-type pitfalls: `references/data-types-reference.md`.

## Compression codecs

Column syntax: `col Type CODEC(codec1[, codec2...])`. Order matters in chains: **specialized encoding first, general-purpose compression second** (`CODEC(Delta, ZSTD)`).

| Column pattern | Codec guidance (from the compression guide) |
|---|---|
| Default for most columns | `ZSTD(1)` — "should be the default for most common types"; ClickHouse Cloud default |
| Hot columns where decompression speed wins | `LZ4` (self-managed default) — favor it only "if you get comparable compression between LZ4 and ZSTD" |
| Monotonic sequences / small deltas (timestamps, auto-increment IDs) | `Delta` then ZSTD; try `DoubleDelta` for constant-stride sequences |
| Sparse ints or small per-block range | `T64` — "avoid T64 for random numbers" |
| Gauge-style floats (random spikes) | `Gorilla`; `FPC` is faster for 64-bit doubles |
| Delta-encoded data | "ZSTD is an effective codec on delta data"; in the presence of ZSTD, other codecs rarely add more |

Measure per-column compression:

```sql
SELECT name,
   formatReadableSize(sum(data_compressed_bytes)) AS compressed_size,
   formatReadableSize(sum(data_uncompressed_bytes)) AS uncompressed_size,
   round(sum(data_uncompressed_bytes) / sum(data_compressed_bytes), 2) AS ratio
FROM system.columns
WHERE table = 'posts'
GROUP BY name;
```

A good `ORDER BY` matters more than codecs: the docs measured 50.16 GiB (no ordering key) vs 25.15 GiB (with ordering key) for the same data. Full codec catalog (incl. specialized and encryption codecs): `references/ttl-codecs.md`.

## TTL at design time

```sql
-- Column TTL: expired values reset to the type's default
CREATE TABLE tab (
    d DateTime,
    a Int TTL d + INTERVAL 1 MONTH,
    c String
) ENGINE = MergeTree PARTITION BY toYYYYMM(d) ORDER BY d;

-- Table TTL: delete + tiered storage in one clause
CREATE TABLE tab2 (d DateTime, a Int)
ENGINE = MergeTree
PARTITION BY toYYYYMM(d)
ORDER BY d
TTL d + INTERVAL 1 MONTH DELETE,
    d + INTERVAL 1 WEEK TO VOLUME 'aaa',
    d + INTERVAL 2 WEEK TO DISK 'bbb';
```

TTL expressions must be deterministic and result in `Date`/`DateTime` — `now()` or `rand()` in a TTL "will be re-evaluated on every merge, leading to unpredictable deletion behavior". Align the partition key with the TTL expression so whole parts can be dropped (`ttl_only_drop_parts`). Expiry happens during merges (checked at least every `merge_with_ttl_timeout` = 14400 s). Full TTL grammar, `GROUP BY` rollups, `RECOMPRESS`, and ALTER TTL: `references/ttl-codecs.md`; runtime lifecycle operations belong to the `clickhouse-expert:data-management` skill.

## Skip indexes and projections at DDL time

```sql
CREATE TABLE table_name
(
    u64 UInt64,
    i32 Int32,
    s String,
    INDEX idx1 u64 TYPE bloom_filter GRANULARITY 3,
    INDEX idx2 u64 * i32 TYPE minmax GRANULARITY 3,
    INDEX idx3 u64 * length(s) TYPE set(1000) GRANULARITY 4
) ENGINE = MergeTree()
ORDER BY u64;
```

- `minmax` — ranges over loosely-sorted columns; `set(max_rows)` — low cardinality within granule blocks; `bloom_filter([fp_rate])` (default 0.025) — equality/IN on high-cardinality sparse values. `text` index is GA as of v26.2 (replaces deprecated `ngrambf_v1`/`tokenbf_v1` for full-text search); a `vector_similarity` index for vector search also exists (see official docs for parameters).
- Plan a skip index only when there is "a strong correlation between the primary key and the targeted, non-primary column/expression", or the value is rare in the data (e.g. error codes). They can be added later via `ALTER TABLE ... ADD INDEX` + `MATERIALIZE INDEX` (a mutation), so do not over-index up front.

```sql
CREATE TABLE uk_price_paid
(
    date Date,
    county String,
    price UInt32,
    PROJECTION prj_gby_county
    (
        SELECT county, avg(price)
        GROUP BY county
    )
)
ENGINE = MergeTree
ORDER BY (postcode1, postcode2);
```

- Projections = hidden per-part sub-tables giving an alternative sort order or pre-aggregation; the optimizer picks them automatically. Cost: data written twice, extra storage. Documented limitations: lightweight updates/deletes unsupported on tables with projections; no `JOIN` and (per current docs) no `WHERE` filter in the definition; "for complex aggregations, materialized views remain more effective". Projection use with `FINAL` is not stated in current docs — verify with `EXPLAIN indexes = 1` on your version. Since v25.5 an index-only form (`SELECT _part_offset ORDER BY col`) avoids duplicating column data.
- Effectiveness testing, `GRANULARITY` tuning, and `EXPLAIN indexes=1` analysis: use the `clickhouse-expert:query-optimization` skill.

## Worked example

An events table applying the rules above (low→high cardinality key, monthly partitions, typed columns, codecs, TTL, one targeted skip index):

```sql
CREATE TABLE analytics.events
(
    tenant       LowCardinality(String),                  -- < 10k distinct
    event_type   Enum8('view' = 1, 'click' = 2, 'error' = 3),
    ts           DateTime CODEC(Delta, ZSTD),             -- monotonic-ish
    user_id      UInt32,                                  -- smallest int that fits
    url          String CODEC(ZSTD(1)),
    duration_ms  UInt16,
    props        JSON(max_dynamic_paths = 256, SKIP debug.trace),
    INDEX idx_user user_id TYPE bloom_filter GRANULARITY 3
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)                                 -- monthly, low cardinality
ORDER BY (tenant, event_type, toStartOfHour(ts), user_id) -- ascending cardinality
TTL ts + INTERVAL 6 MONTH DELETE;
```

For the upsert/CDC variant of this pattern (`ReplacingMergeTree(Version, Deleted)` with the source primary key inside `ORDER BY`), see `references/engine-reference.md`.

## Common pitfalls

- **Expecting the PRIMARY KEY to deduplicate.** It never does; ReplacingMergeTree dedups eventually, keyed on `ORDER BY`, per partition only.
- **High-cardinality partition keys** (user ID, session ID) → "Too many parts". Put those columns first in `ORDER BY` instead.
- **High-cardinality first ORDER BY column** kills the exclusion search for every later key column and hurts compression.
- **`Nullable` everywhere** (typical of schema inference from Parquet): extra mask files, worse performance, forbidden in keys. Strip it unless NULL≠default matters.
- **`OPTIMIZE TABLE ... FINAL` as routine dedup** — rewrites the whole table/partition; discouraged outside administrative contexts, and "can't fix the Too many parts error".
- **SummingMergeTree columns in the key**: "values are not summed for columns in the primary key", and summed columns must not be in the partition/sorting key.
- **CollapsingMergeTree with out-of-order writes** — collapsing is order-sensitive; use VersionedCollapsingMergeTree.
- **Unverified defaults**: two docs pages disagree on `min_bytes_for_wide_part` (0 vs 10485760) and `max_partitions_to_read` (100 vs -1). Don't assume — check your server:

```sql
SELECT name, value FROM system.merge_tree_settings
WHERE name IN ('min_bytes_for_wide_part', 'max_partitions_to_read');
```

## When to read the references

- Read `references/engine-reference.md` for full per-engine CREATE syntax, engine parameters, merge semantics, documented examples (incl. the ReplacingMergeTree upsert/CDC pattern and is_deleted cleanup), and FINAL behavior/settings.
- Read `references/data-types-reference.md` for every data type with exact ranges, storage sizes, per-type pitfalls, JSON type parameters, and type-conversion gotchas.
- Read `references/ttl-codecs.md` for the complete TTL grammar (DELETE/WHERE/GROUP BY/RECOMPRESS/TO DISK/TO VOLUME), TTL timing settings, storage policies, and the full compression/encryption codec catalog.

## Sources

- https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/replacingmergetree
- https://clickhouse.com/docs/guides/replacing-merge-tree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/summingmergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/aggregatingmergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/collapsingmergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/versionedcollapsingmergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/custom-partitioning-key
- https://clickhouse.com/docs/concepts/core-concepts/primary-indexes
- https://clickhouse.com/docs/guides/clickhouse/data-modelling/sparse-primary-indexes
- https://clickhouse.com/docs/concepts/best-practices/choosing-a-primary-key
- https://clickhouse.com/docs/concepts/best-practices/partitioning-keys
- https://clickhouse.com/docs/concepts/best-practices/selecting-an-insert-strategy
- https://clickhouse.com/docs/best-practices/select-data-types
- https://clickhouse.com/docs/sql-reference/statements/create/table
- https://clickhouse.com/docs/guides/clickhouse/data-modelling/compression/compression-in-clickhouse
- https://clickhouse.com/docs/concepts/features/performance/skip-indexes/skipping-indexes
- https://clickhouse.com/docs/concepts/features/projections/projections
- https://clickhouse.com/docs/sql-reference/statements/select/from
- https://clickhouse.com/docs/sql-reference/data-types
