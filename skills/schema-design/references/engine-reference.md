# MergeTree family — full engine reference

Contents:
1. Engine cheat sheet
2. MergeTree — clauses and settings
3. Parts, granules, part formats
4. ReplacingMergeTree
5. SummingMergeTree
6. AggregatingMergeTree (+ AggregateFunction / SimpleAggregateFunction)
7. CollapsingMergeTree
8. VersionedCollapsingMergeTree
9. GraphiteMergeTree
10. FINAL modifier — semantics, settings, performance
11. Getting the latest row without FINAL

## 1. Engine cheat sheet

| Engine | Engine args | Merge-time behavior | Uniqueness determined by |
|---|---|---|---|
| `MergeTree()` | none | plain merge, preserves sort order | n/a |
| `ReplacingMergeTree([ver [, is_deleted]])` | `ver`: `UInt*`/`Date`/`DateTime`/`DateTime64`; `is_deleted`: `UInt8` (requires `ver`) | keeps last-inserted row, or max-`ver` row | `ORDER BY` |
| `SummingMergeTree([columns])` | optional tuple of numeric columns not in partition/sorting key | sums numeric columns; deletes rows summing to all-zero | sorting key |
| `AggregatingMergeTree()` | none | merges `AggregateFunction`/`SimpleAggregateFunction` states | sorting key |
| `CollapsingMergeTree(Sign)` | `Sign` `Int8` (1 = state, -1 = cancel) | collapses adjacent state/cancel pairs, order-sensitive | sorting key |
| `VersionedCollapsingMergeTree(sign, version)` | `sign` `Int8`; `version` `Int*`/`UInt*`/`Date`/`Date32`/`DateTime`/`DateTime64` | deletes pairs with same PK+version and opposite sign, order-insensitive | primary key + version |
| `GraphiteMergeTree(config_section)` | name of `<graphite_rollup>` config section | rolls up Graphite metrics by regexp/age/precision; keeps max Version | Path/Time |

`FINAL` is meaningful on: ReplacingMergeTree, SummingMergeTree, AggregatingMergeTree, CollapsingMergeTree, VersionedCollapsingMergeTree.

## 2. MergeTree — clauses and settings

Clauses after `ENGINE = MergeTree()`:

- **ORDER BY** (mandatory) — the sorting key; tuple of columns or arbitrary expressions (`ORDER BY (CounterID + 1, EventDate)`). Becomes the primary key unless `PRIMARY KEY` is given. `ORDER BY tuple()` = no sorting, insertion order.
- **PARTITION BY** (optional) — "In most cases, you don't need a partition key, and if you do need to partition, generally you do not need a partition key more granular than by month." `toYYYYMM(date)` produces `YYYYMM`-named partitions.
- **PRIMARY KEY** (optional) — only if it differs from the sorting key; **must be a prefix of the sorting key**.
- **SAMPLE BY** (optional) — must be contained in the primary key and result in an unsigned integer, e.g. `SAMPLE BY intHash32(UserID) ORDER BY (CounterID, EventDate, intHash32(UserID))`.
- **TTL** (optional) — rules for row storage duration and parts movement (covered in this skill's TTL and codecs deep-dive, listed in SKILL.md).
- **SETTINGS** — engine-level settings.

Key MergeTree settings (from the settings reference; verify on your server via `system.merge_tree_settings` for any load-bearing value):

| Setting | Default | Meaning |
|---|---|---|
| `index_granularity` | 8192 | rows per granule |
| `index_granularity_bytes` | 10485760 | adaptive granule size cap (bytes) |
| `min_bytes_for_wide_part` | **conflicting docs values (0 vs 10485760)** — check `system.merge_tree_settings` | threshold for Wide part format |
| `min_rows_for_wide_part` | 0 | row threshold for Wide format |
| `parts_to_delay_insert` | 1000 | active parts per partition before inserts are delayed |
| `parts_to_throw_insert` | 3000 | active parts per partition before "Too many parts" |
| `max_parts_in_total` | 100000 | max parts across all partitions |
| `max_bytes_to_merge_at_max_space_in_pool` | 161061273600 (~150 GiB) | max merged part size |
| `old_parts_lifetime` | 480 s | how long merged-away (inactive) parts are kept |
| `merge_with_ttl_timeout` | 14400 s | min delay between TTL delete merges |
| `ttl_only_drop_parts` | 0 | drop whole parts when all rows expired instead of rewriting |
| `max_partitions_to_read` | **conflicting docs values (100 vs -1)** — check `system.merge_tree_settings` | max partitions readable per query |
| `allow_nullable_key` | 0 | Nullable columns in the key |
| `storage_policy` | `default` | multi-disk storage policy |

Column-level extras in the column list: `DEFAULT|MATERIALIZED|ALIAS|EPHEMERAL`, `COMMENT`, `CODEC(...)`, `STATISTICS(...)`, per-column `TTL`, inline `PRIMARY KEY`, per-column `SETTINGS (...)`.

Column statistics (MergeTree-only, enable part pruning with `use_statistics_for_part_pruning = 1`):

```sql
CREATE TABLE tab (
    a Int64 STATISTICS(tdigest, uniq),
    b Float64
) ENGINE = MergeTree ORDER BY a
```

Types: `basic` (min/max, lengths, null counts), `tdigest` (percentiles), `uniq` (BJKST distinct sketch), `uniq_v2` (HyperLogLog), `countmin` (frequency sketch).

## 3. Parts, granules, part formats

- Every `INSERT` creates one or more immutable parts (one per partition touched); background merges combine parts **within** a partition until ~150 GB. Parts merged away become inactive and are deleted after `old_parts_lifetime` (8 min).
- Part name `201901_1_9_2_11` = partition ID `201901`, min block 1, max block 9, merge level 2, mutation version 11. `system.parts.active = 1` marks live parts.
- **Wide** format = one file per column; **Compact** = all columns in one file (better for small frequent inserts). Controlled by `min_bytes_for_wide_part` / `min_rows_for_wide_part`.
- Each part holds `primary.idx` (sparse index: one mark per granule with the first row's key values), `.bin` column data, `.mrk*` mark files (block offset + granule offset), skip-index files (`skp_idx_*.idx`/`.mrk2`), checksums, and partition-key min-max indexes.
- Sparse index cost: "Sparse indexes allow extra data to be read ... up to `index_granularity * 2` extra rows in each data block."
- Insert-batch guidance: "batches of at least 1,000 rows, and ideally between 10,000-100,000 rows"; async inserts (`async_insert=1, wait_for_async_insert=1`) for many small writers. Details in the `clickhouse-expert:data-ingestion` skill.
- Virtual columns: `_part`, `_part_index`, `_partition_id`, `_part_offset`, `_partition_value`, `_sample_factor`, `_disk_name`, `_block_number`, `_block_offset`, `_part_uuid`, `_part_data_version`, `_part_granule_offset`.

## 4. ReplacingMergeTree

```sql
CREATE TABLE [IF NOT EXISTS] [db.]table_name [ON CLUSTER cluster]
(
    name1 [type1] [DEFAULT|MATERIALIZED|ALIAS expr1],
    ...
) ENGINE = ReplacingMergeTree([ver [, is_deleted]])
[PARTITION BY expr]
[ORDER BY expr]
[PRIMARY KEY expr]
[SAMPLE BY expr]
[SETTINGS name=value, ...]
```

Parameters:

- **`ver`** (optional) — version column: `UInt*`, `Date`, `DateTime`, `DateTime64`. During a merge, without `ver` the **last inserted** row of a duplicate group survives; with `ver` the row with the **maximum version** survives.
- **`is_deleted`** (optional, requires `ver`) — `UInt8`; `0` = data row, `1` = deletion tombstone. Tombstones are preserved by default so late-arriving lower versions still resolve correctly.

Semantics and gotchas:

- "Data deduplication occurs only during a merge. Merging occurs in the background at an unknown time, so you can't plan for it."
- **Uniqueness is determined by `ORDER BY`, not `PRIMARY KEY`.** Duplicates are cleared opportunistically, never guaranteed absent.
- Merges never cross partitions → duplicates in different partitions are never collapsed.

Examples (documented):

```sql
-- Without ver: last inserted wins
CREATE TABLE myFirstReplacingMT
(`key` Int64, `someCol` String, `eventTime` DateTime)
ENGINE = ReplacingMergeTree
ORDER BY key;

INSERT INTO myFirstReplacingMT Values (1, 'first', '2020-01-01 01:01:01');
INSERT INTO myFirstReplacingMT Values (1, 'second', '2020-01-01 00:00:00');
SELECT * FROM myFirstReplacingMT FINAL;   -- returns 'second'

-- With ver: max version wins
CREATE TABLE mySecondReplacingMT
(`key` Int64, `someCol` String, `eventTime` DateTime)
ENGINE = ReplacingMergeTree(eventTime)
ORDER BY key;

INSERT INTO mySecondReplacingMT Values (1, 'first', '2020-01-01 01:01:01');
INSERT INTO mySecondReplacingMT Values (1, 'second', '2020-01-01 00:00:00');
SELECT * FROM mySecondReplacingMT FINAL;  -- returns 'first' (higher eventTime)
```

Tombstone cleanup (`is_deleted`): enable `allow_experimental_replacing_merge_with_cleanup = 1`, then either configure automatic cleanup (`enable_replacing_merge_with_cleanup_for_min_age_to_force_merge`, `min_age_to_force_merge_on_partition_only`, `min_age_to_force_merge_seconds`) or run:

```sql
OPTIMIZE TABLE table [PARTITION] FINAL CLEANUP
```

Prerequisites before CLEANUP: (1) no older versions will arrive afterwards, (2) replicas synchronized (`SYSTEM SYNC REPLICA <table>`). Guidance: "Handling deletes with the ReplacingMergeTree is only recommended for tables with a low to moderate number of deletes (less than 10%)."

Upsert / CDC pattern (from the guide):

```sql
CREATE TABLE stackoverflow.posts_updateable
(
    `Version` UInt32,
    `Deleted` UInt8,
    `Id` Int32 CODEC(Delta(4), ZSTD(1)),
    `PostTypeId` Enum8('Question' = 1, 'Answer' = 2, ...),
    `CreationDate` DateTime64(3, 'UTC'),
    `Score` Int32
    -- ... other columns
)
ENGINE = ReplacingMergeTree(Version, Deleted)
PARTITION BY toYear(CreationDate)
ORDER BY (PostTypeId, toDate(CreationDate), CreationDate, Id)
```

Rules: include the source primary key (`Id`) in `ORDER BY` to define uniqueness when migrating from a transactional DB; update = re-insert with `Version + 1`; delete = re-insert with `Deleted = 1` and a higher version; **partition by a key that never changes for a row**.

## 5. SummingMergeTree

```sql
CREATE TABLE [db.]table_name
(...)
ENGINE = SummingMergeTree([columns])
[PARTITION BY expr] [ORDER BY expr] [SAMPLE BY expr] [SETTINGS ...]
```

- `columns` — optional tuple of numeric columns to sum; they **must not be in the partition or sorting key**. Omitted → all numeric non-key columns are summed.
- Summation rules (verbatim): numeric columns are summed; "If the values were 0 in all of the columns for summation, the row is deleted"; non-key non-summed columns get "an arbitrary value"; key columns are never summed.
- Summation happens only at merge time and may stay incomplete → **always query with `sum()` + `GROUP BY`**:

```sql
CREATE TABLE summtt (key UInt32, value UInt32)
ENGINE = SummingMergeTree() ORDER BY key;
-- after inserting (1,1),(1,2),(2,1):
SELECT key, sum(value) FROM summtt GROUP BY key;  -- (1,3), (2,1)
```

- `AggregateFunction` columns inside a SummingMergeTree behave like AggregatingMergeTree.
- Nested structures named `*Map` with a numeric/string first column and arithmetic value columns are merged as key→value maps; query with `sumMap(...)`.

## 6. AggregatingMergeTree

```sql
ENGINE = AggregatingMergeTree()    -- no parameters
```

Replaces all rows with the same sorting key (within a part) by one row of combined **aggregate states**. Typical shape — raw table + materialized view:

```sql
CREATE TABLE test.agg_visits (
    StartDate DateTime64 NOT NULL,
    CounterID UInt64,
    Visits AggregateFunction(sum, Nullable(Int32)),
    Users AggregateFunction(uniq, Nullable(Int32))
) ENGINE = AggregatingMergeTree() ORDER BY (StartDate, CounterID);

CREATE MATERIALIZED VIEW test.visits_mv TO test.agg_visits
AS SELECT StartDate, CounterID,
    sumState(Sign) AS Visits,
    uniqState(UserID) AS Users
FROM test.visits
GROUP BY StartDate, CounterID;

SELECT StartDate, sumMerge(Visits) AS Visits, uniqMerge(Users) AS Users
FROM test.visits_mv
GROUP BY StartDate ORDER BY StartDate;
```

- Insert states with `-State` combinators; read with `-Merge` combinators + `GROUP BY`.
- `SimpleAggregateFunction(func, Type)` stores plain values, needs no combinators, and "has better performance than the AggregateFunction for the same aggregate functions". Supported: `any`, `any_respect_nulls`, `anyLast`, `anyLast_respect_nulls`, `min`, `max`, `sum`, `sumWithOverflow`, `groupBitAnd/Or/Xor`, `groupArrayArray`, `groupUniqArrayArray`, `groupUniqArrayArrayMap`, `sumMap`, `minMap`, `maxMap`.
- For MV design details use the `clickhouse-expert:materialized-views` skill.

## 7. CollapsingMergeTree

```sql
ENGINE = CollapsingMergeTree(Sign)   -- Sign Int8: 1 = state row, -1 = cancel row
```

Merge keeps, per group of consecutive same-key rows: the first cancel + last state row (equal counts, last is state); the last state row (more states); the first cancel row (more cancels); or nothing. Because collapsing is deferred and order-sensitive, aggregate defensively:

```sql
SELECT UserID,
    sum(PageViews * Sign) AS PageViews,
    sum(Duration * Sign) AS Duration
FROM UAct
GROUP BY UserID
HAVING sum(Sign) > 0;
```

Alternative "negative values" approach: write the cancel row with negated measures (measure columns must be signed types), then plain `sum()` works and `SELECT ... FINAL` shows the current state.

## 8. VersionedCollapsingMergeTree

```sql
ENGINE = VersionedCollapsingMergeTree(sign, version)
-- sign Int8 (1 state / -1 cancel); version Int*/UInt*/Date/Date32/DateTime/DateTime64
```

"When ClickHouse merges data parts, it deletes each pair of rows that have the same primary key and version and different Sign." Matching on `(primary key, version)` makes it order-insensitive — use it instead of CollapsingMergeTree when writes arrive out of order (e.g. multiple threads). If `version` is not in the primary key, ClickHouse implicitly appends it. Query pattern is the same `GROUP BY ... HAVING sum(Sign) > 0`; rows with the same key may live in different parts or servers, so never assume co-location.

## 9. GraphiteMergeTree

```sql
ENGINE = GraphiteMergeTree(config_section)
```

Requires columns: metric name (`String`), time (`DateTime`), value (`Float64`), version (numeric — max version wins at merge). `config_section` names a `<graphite_rollup>` server-config section with `<pattern>` blocks (`regexp`, `function` = min/max/any/avg, `retention` = `age`/`precision` pairs) and a `<default>` block. Pattern order: patterns without function/retention first, then patterns with both, then default.

## 10. FINAL modifier

`SELECT ... FROM t FINAL` — "ClickHouse fully merges the data before returning the result." Applies to Replacing/Summing/Aggregating/Collapsing/VersionedCollapsing.

Costs (documented): merging happens during query execution; may read additional primary key columns; needs extra CPU + memory; with filters not on key columns, PREWHERE is not applied. (Projection use with FINAL is not stated in current docs — verify with EXPLAIN on your version.)

Settings:

- `final = 1` — session/profile-level setting applying FINAL to all tables in a query.
- `max_final_threads` — limits parallel FINAL threads.
- `do_not_merge_across_partitions_select_final = 1` — processes each partition independently; benchmark in the guide: 2.338 s → 0.994 s (~2.35x) on a partitioned table.
- Filtering on `ORDER BY` key columns makes FINAL substantially cheaper.

## 11. Getting the latest row without FINAL

```sql
-- argMax
SELECT PostTypeId, Id,
    argMax(Score, Version) AS latest_score,
    argMax(AnswerCount, Version) AS latest_answers
FROM posts_updateable
GROUP BY PostTypeId, Id;

-- LIMIT 1 BY
SELECT *
FROM posts_updateable
ORDER BY PostTypeId, Id, Version DESC
LIMIT 1 BY PostTypeId, Id;

-- Partition-parallel FINAL
SET do_not_merge_across_partitions_select_final = 1;
SELECT toYear(CreationDate) AS year, sum(AnswerCount) AS total_answers
FROM posts_with_part FINAL
GROUP BY year ORDER BY year ASC;
```

`OPTIMIZE TABLE ... FINAL` forces a merge on disk instead (heavy; administrative use). For OPTIMIZE / DEDUPLICATE mechanics use the `clickhouse-expert:data-management` skill.
