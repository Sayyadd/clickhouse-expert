# CDC deduplication patterns (Postgres → ClickHouse via ClickPipes/PeerDB)

Contents:
1. Why CDC produces duplicates
2. The CDC target-table shape
3. Four deduplication approaches
4. Custom ordering keys and REPLICA IDENTITY
5. The generic ReplacingMergeTree upsert pattern
6. Reading the latest state without FINAL

## 1. Why CDC produces duplicates

"Updates are modeled as inserts with a newer version (`_peerdb_version`) of the row, while deletes are inserts with a newer version and `_peerdb_is_deleted` marked as true."

ReplacingMergeTree "deduplicates/merges data in the background, and retains the latest version of the row for a given primary key" — but merge timing is **unpredictable**, so plain SELECTs may return multiple versions and soft-deleted rows until merges complete. This is the single biggest gotcha for Postgres→ClickHouse CDC users.

## 2. The CDC target-table shape

System columns added by ClickPipes/PeerDB:

- `_peerdb_version` (Int64) — row version, dedup ordering key
- `_peerdb_is_deleted` (Int8) — 1 = deleted, 0 = active
- `_peerdb_synced_at` (DateTime64(9) DEFAULT now64()) — sync timestamp

Generated DDL example:

```sql
CREATE TABLE users
(
    `id` Int32,
    `reputation` String,
    `creationdate` DateTime64(6),
    `displayname` String,
    -- ... remaining source columns ...
    `_peerdb_synced_at` DateTime64(9) DEFAULT now64(),
    `_peerdb_is_deleted` Int8,
    `_peerdb_version` Int64
)
ENGINE = ReplacingMergeTree(_peerdb_version)
PRIMARY KEY id
ORDER BY id;
```

## 3. Four deduplication approaches

**(1) FINAL keyword** (recommended):

```sql
SELECT count(*) FROM posts FINAL WHERE _peerdb_is_deleted = 0;

-- apply to every table in the session
SET final = 1;
```

**(2) Row policy** — hide soft-deleted rows for all queries and users:

```sql
CREATE ROW POLICY cdc_policy ON votes FOR SELECT
USING _peerdb_is_deleted = 0 TO ALL;
```

**(3) View** — bake FINAL + the delete filter into the query surface:

```sql
CREATE VIEW posts_view AS
SELECT * FROM posts FINAL WHERE _peerdb_is_deleted = 0;
```

**(4) Refreshable materialized view** — pay the FINAL cost on a schedule instead of per query; freshness bounded by the refresh interval:

```sql
CREATE MATERIALIZED VIEW deduplicated_posts_mv
REFRESH EVERY 1 HOUR TO deduplicated_posts AS
SELECT * FROM posts FINAL WHERE _peerdb_is_deleted = 0;
```

FINAL cost notes: query-time merging needs extra CPU/memory; filtering on ordering-key columns makes it much cheaper; `do_not_merge_across_partitions_select_final = 1` parallelizes FINAL per partition on partitioned tables. For materialized-view design depth use the `clickhouse-expert:materialized-views` skill.

## 4. Custom ordering keys and REPLICA IDENTITY

- Default: ClickPipes uses "the Postgres primary key of a table as the ordering key for the corresponding table in ClickHouse" — sufficient in most cases.
- **Warning**: "choosing an ordering key different from the Postgres primary key can cause data deduplication issues in ClickHouse" — in ReplacingMergeTree, the ordering key IS the dedup key.
- Recommended workaround — a refreshable MV that rebuilds under the desired ordering:

```sql
CREATE MATERIALIZED VIEW posts_final
REFRESH EVERY 10 second ENGINE = ReplacingMergeTree(_peerdb_version)
ORDER BY (owneruserid, id)
AS
SELECT * FROM posts FINAL
WHERE _peerdb_is_deleted = 0;
```

- For very large data without MVs: choose ordering-key columns that never change for a row (e.g. `(tenant_id, id)`), and change the Postgres `REPLICA IDENTITY` so DELETE events carry those columns:

```sql
-- On PostgreSQL
CREATE UNIQUE INDEX posts_unique_owneruserid_idx ON posts(owneruserid, id);
ALTER TABLE posts REPLICA IDENTITY USING INDEX posts_unique_owneruserid_idx;
```

Without this, non-primary-key columns appear as NULLs in deleted rows, breaking deduplication.

## 5. The generic ReplacingMergeTree upsert pattern

Self-managed CDC / manual upsert pipelines follow the same shape (from the ReplacingMergeTree guide):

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

Rules:

- **Include the source primary key** (`Id`) in `ORDER BY` — the ORDER BY defines uniqueness.
- Update = re-insert the row with `Version + 1`. Delete = re-insert with `Deleted = 1` and a higher version.
- **Partition by a key that never changes for a row** — merges (and therefore dedup) never cross partitions.
- Tombstone (`is_deleted`) physical cleanup requires `allow_experimental_replacing_merge_with_cleanup = 1` and `OPTIMIZE TABLE t [PARTITION] FINAL CLEANUP` (after `SYSTEM SYNC REPLICA` and once no older versions can arrive). Docs recommend this engine for deletes only when deletes are "less than 10%" of rows.

Engine parameter details: `clickhouse-expert:schema-design` skill.

## 6. Reading the latest state without FINAL

```sql
-- argMax over the version column
SELECT PostTypeId, Id,
    argMax(Score, Version) AS latest_score,
    argMax(AnswerCount, Version) AS latest_answers
FROM posts_updateable
GROUP BY PostTypeId, Id;

-- LIMIT 1 BY, version descending
SELECT *
FROM posts_updateable
ORDER BY PostTypeId, Id, Version DESC
LIMIT 1 BY PostTypeId, Id;

-- Partition-parallel FINAL (documented ~2.35x speedup on a partitioned table)
SET do_not_merge_across_partitions_select_final = 1;
SELECT toYear(CreationDate) AS year, sum(AnswerCount) AS total_answers
FROM posts_with_part FINAL
GROUP BY year ORDER BY year ASC;
```
