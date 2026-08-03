---
name: migrations
description: Migrating data to ClickHouse from PostgreSQL, MySQL, Snowflake, BigQuery, Amazon Redshift, Elasticsearch, and from self-managed ClickHouse to ClickHouse Cloud - CDC via ClickPipes/PeerDB with ReplacingMergeTree and _peerdb_* columns, bulk loads via postgresql()/mysql()/s3()/gcs()/jdbc() table functions, clickhouse-local ETL pivots, remoteSecure, per-source data type mapping tables, SQL query rewrites, and CDC deduplication patterns. Use when migrating or replicating another database into ClickHouse, mapping source types to ClickHouse types, rewriting source SQL, or deduplicating CDC-produced rows.
---

# Migrating to ClickHouse

This skill covers the officially documented migration paths into ClickHouse, per-source procedures and type mappings, and — critically — the data-modeling differences that every migration must account for (sparse primary keys, no enforced constraints, merge-time deduplication, partition discipline). Ingestion mechanics (formats, async inserts, Kafka) belong to the `clickhouse-expert:data-ingestion` skill; ongoing table design to `clickhouse-expert:schema-design`.

## Migration paths (official docs)

Seven documented paths, plus generic approaches:

| Source | Primary route(s) |
|---|---|
| PostgreSQL | Real-time CDC (ClickPipes on Cloud / PeerDB self-managed) or bulk load via `postgresql()` table function |
| BigQuery | Export to GCS → `gcs()` / `s3Cluster()`; scheduled queries for near-real-time |
| Snowflake | `COPY INTO` external stage → Parquet on object storage → `s3()` |
| Elasticsearch | Dedicated guide (index→table concept mapping); observability workloads → ClickStack migration docs |
| Redshift | PUSH (ETL tools), PULL (JDBC Bridge `jdbc()`), PIVOT (`UNLOAD` → S3 → `s3()`) |
| OSS ClickHouse → Cloud | `remoteSecure()` pull or push |
| Other | `clickhouse-local` as ETL pivot, third-party ETL tools, object storage as interchange |

There is **no Rockset migration guide** in the docs, and **no standalone MySQL migration guide** (see MySQL section).

## Data-modeling differences to flag in EVERY migration

1. **Primary keys are not uniqueness constraints.** ClickHouse uses sparse indexing — "the primary index for a part has one index entry per group of rows" — for scan pruning and physical sort order, not row lookup or dedup. Duplicate keys are legal.
2. **No foreign keys, no unique constraints.** Only table-level `CHECK` constraints are supported (per the dbt contracts docs). Dedup must be *modeled*: ReplacingMergeTree + FINAL, or aggregation.
3. **The ordering key drives compression.** "All columns in a table will be sorted based on the value of the specified ordering key" — pick low→high cardinality filter columns (see `clickhouse-expert:schema-design`).
4. **Partitioning is data management, not speed.** "Ensure your partitioning key expression doesn't result in a high cardinality set i.e. creating more than 100 partitions should be avoided."
5. **Denormalize, carefully.** "Denormalization effectively shifts the responsibility of the data join from query time to ingestion time." Good when tables change rarely and batch reloads are possible; avoid for many-to-many and high-cardinality relationships (documented example: users+badges with ~19,000 nested objects per row is beyond practical limits). Batch reload beats real-time denormalized updates.
6. **JOIN-heavy SQL should be rethought** — rewrite with aggregate combinators, `argMax`, `arrayJoin`, dictionaries, or denormalized tables rather than porting OLTP join graphs verbatim.
7. **Don't map types 1:1.** Strip `Nullable` wrappers unless needed, shrink integers, use `Enum`/`LowCardinality(String)` for bounded domains, `DateTime` unless sub-second precision is required.

## PostgreSQL (in depth)

Two official strategies; "for most applications that require fresh, up-to-date data in ClickHouse, real-time CDC through ClickPipes is the recommended approach."

### Strategy 1 — Real-time CDC (ClickPipes on Cloud, PeerDB self-managed)

Each Postgres table replicates into a **ReplacingMergeTree** table with three system columns:

```sql
CREATE TABLE users
(
    `id` Int32,
    -- ... source columns ...
    `_peerdb_synced_at` DateTime64(9) DEFAULT now64(),
    `_peerdb_is_deleted` Int8,
    `_peerdb_version` Int64
)
ENGINE = ReplacingMergeTree(_peerdb_version)
PRIMARY KEY id
ORDER BY id;
```

Updates arrive as inserts with a newer `_peerdb_version`; deletes as inserts with `_peerdb_is_deleted = 1`. Because ReplacingMergeTree merges "in the background... at an unknown time", **queries see duplicates until you deduplicate** — with `FINAL`, row policies, views, or refreshable MVs. All four patterns plus ordering-key and `REPLICA IDENTITY` rules: `references/cdc-patterns.md`.

### Strategy 2 — Bulk load via `postgresql()` (recommended up to several hundred GB)

```sql
-- 1. Inspect source types
DESCRIBE TABLE postgresql('<host>:<port>', 'postgres', 'posts', '<username>', '<password>')
SETTINGS describe_compact_output = 1;

-- 2. Create an optimized (NOT 1:1) target table, then load
INSERT INTO stackoverflow.posts
SELECT * FROM postgresql('<host>:<port>', 'postgres', 'posts', '<username>', '<password>');
```

Documented throughput: 59.82M rows / 83.82 GB in 146 s (~408K rows/s). "ClickHouse will push down simple WHERE clauses such as `=`, `!=`, `>`, `>=`, `<`, `<=`, and `IN` to the PostgreSQL server."

Incremental loads for insert-only tables (needs a reliable timestamp column):

```sql
INSERT INTO stackoverflow.posts
SELECT * FROM postgresql('<host>', 'postgres', 'posts', 'postgres', '<password>')
WHERE CreationDate > (SELECT max(CreationDate) FROM stackoverflow.posts);
```

Documented limitations of the manual approach: needs an updated-at column; **deletes demand complete table replication**; periodic reloads for changed data. (A `pg_dump`-based route exists for staging the sample dataset into Postgres first.)

### Query rewrites (documented side-by-side patterns)

Most Postgres SQL runs unchanged and faster; these ClickHouse idioms collapse CTE/window gymnastics (documented timings on the same Stack Overflow dataset):

```sql
-- ROW_NUMBER() OVER (PARTITION BY ...) → argMax   (0.677 s vs 125.8 s in Postgres)
SELECT toYear(CreationDate) AS Year,
       argMax(Title, ViewCount) AS MostViewedQuestionTitle,
       max(ViewCount) AS MaxViewCount
FROM stackoverflow.posts
WHERE PostTypeId = 'Question'
GROUP BY Year ORDER BY Year ASC;

-- unnest(string_to_array(...)) CTE → arrayJoin/arrayFilter   (0.908 s vs 112.5 s)
SELECT arrayJoin(arrayFilter(t -> (t != ''), splitByChar('|', Tags))) AS tags,
       sum(ViewCount) AS views
FROM posts
GROUP BY tags ORDER BY views DESC LIMIT 5;

-- CASE WHEN pivot → countIf   (0.247 s vs 116.8 s)
SELECT arrayJoin(arrayFilter(t -> (t != ''), splitByChar('|', Tags))) AS tag,
       countIf(toYear(CreationDate) = 2023) AS count_2023,
       countIf(toYear(CreationDate) = 2022) AS count_2022,
       ((count_2023 - count_2022) / count_2022) * 100 AS percent_change
FROM stackoverflow.posts
WHERE toYear(CreationDate) IN (2022, 2023)
GROUP BY tag
HAVING (count_2022 > 10000) AND (count_2023 > 10000)
ORDER BY percent_change DESC LIMIT 5;
```

Note: if a column became an `Enum` in ClickHouse, literals change from numbers to names (`PostTypeId = 'Question'` vs `PostTypeId = 1`). Full Postgres→ClickHouse type table: `references/type-mappings.md`.

## MySQL

There is **no standalone official MySQL migration guide and no official MySQL type-mapping table** — do not invent one. Documented routes:

1. **MySQL ClickPipe (CDC)** — ClickHouse Cloud, Public Beta.
2. **clickhouse-local pivot** — stream from MySQL to Cloud without local storage:

```bash
curl https://clickhouse.com/ | sh
./clickhouse-local --query "
INSERT INTO FUNCTION
remoteSecure('HOSTNAME.clickhouse.cloud:9440', 'db.table', 'default', 'PASS')
SELECT * FROM mysql('host:port', 'database', 'table', 'user', 'password');"
```

   Prerequisites: create the target database/table on Cloud first (column names, order, and compatible types must match) and add the host's IP to the Cloud **IP Access List**. This pivot generalizes to any source with a table function or JDBC/ODBC driver, and is the recommended pattern for restricted networks with outbound-only connectivity.
3. **`mysql()` table function / MySQL table engine** for live federation (see `clickhouse-expert:clients-integrations` for connectivity).

## Snowflake

Route: `COPY INTO` an external stage → Parquet in object storage (S3/GCS/Azure Blob) → `s3()` insert.

```sql
-- Snowflake side
CREATE FILE FORMAT my_parquet_format TYPE = parquet;
CREATE OR REPLACE STAGE external_stage
URL='s3://mybucket/mydataset'
CREDENTIALS=(AWS_KEY_ID='<key>' AWS_SECRET_KEY='<secret>')
FILE_FORMAT = my_parquet_format;
COPY INTO @external_stage/mydataset from mydataset max_file_size=157286400 header=true;
```

```sql
-- ClickHouse side: VARIANT/OBJECT columns arrive as JSON strings in Parquet
INSERT INTO mydataset
SELECT
  timestamp,
  some_text,
  JSONExtract(ifNull(some_file, '{}'), 'Tuple(filename String, version String)') AS some_file,
  JSONExtract(ifNull(complex_data, '{}'), 'Tuple(filename String, description String)') AS complex_data
FROM s3('https://mybucket.s3.amazonaws.com/mydataset/mydataset*.parquet')
SETTINGS input_format_null_as_default = 1,
         input_format_parquet_case_insensitive_column_matching = 1;
```

**Key gotcha**: Snowflake `VARIANT` and `OBJECT` export as JSON strings — transform with `JSONExtract` on insert. Documented timing: ~30 min to copy ~5 TB to S3 in 150 MB chunks. Type table (incl. `NUMBER`→`Decimal` with "twice the precision and scale... 76 digits vs. 38"): `references/type-mappings.md`.

## BigQuery

- Bulk: export tables to **GCS** (up to 50 TB/day export quota at no cost, automatic file splitting → parallel import), then:

```sql
INSERT INTO stackoverflow.posts
SELECT * FROM gcs('gs://clickhouse-public-datasets/stackoverflow/parquet/posts/*.parquet', NOSIGN);
```

  (`s3Cluster` works too.) Near-real-time: BigQuery **scheduled queries** for periodic exports.
- Handle changes via column comparisons and complete periodic reloads for deletions, or CDC tooling.
- Documented schema tips: `Enum` for low-cardinality strings; `Int32`/`UInt32` instead of STRING where possible; `LowCardinality()` for bounded string domains; `DateTime64` where sub-second precision matters.
- Semantics differences to flag: BigQuery primary keys are unenforced optimizer hints, ClickHouse's physically sort data; "BigQuery periodically fully refreshes materialized views" while "ClickHouse materialized views are incrementally updated".
- Array functions map directly (`ARRAY_CONCAT`→`arrayConcat`, `ARRAY_LENGTH`→`length`, `ARRAY_REVERSE`→`arrayReverse`, `ARRAY_TO_STRING`→`arrayStringConcat`, `GENERATE_ARRAY`→`range`); `UNNEST` patterns become `ARRAY JOIN` / `arrayFilter` / `arrayZip` / `arraySum` — ClickHouse "supports lambda functions and higher order functions, so you don't have to unnest/explode arrays". Type table: `references/type-mappings.md`.

## Redshift

Three documented approaches:

1. **PUSH** — third-party ETL/ELT (e.g. Airbyte): connector catalogs and scheduling, at the cost of running ETL infrastructure.
2. **PULL** — **ClickHouse JDBC Bridge** (standalone Java app) + `jdbc()`:

```sql
INSERT INTO users_imported (*) SELECT *
FROM jdbc('redshift', 'select username, firstname, lastname from users');
```

   **Why not `postgresql()`?** "Even though Redshift is based on PostgreSQL, using the ClickHouse PostgreSQL table function or table engine isn't possible since ClickHouse requires PostgreSQL version 9 or above and the Redshift API is based on an earlier version (8.x)."
3. **PIVOT** — Redshift `UNLOAD` → S3 → `s3()`:

```sql
CREATE TABLE users
ENGINE = MergeTree ORDER BY username
EMPTY AS
SELECT * FROM s3('https://your-bucket.s3.amazonaws.com/unload/users/*', '<key>', '<secret>', 'CSV');

INSERT INTO users SELECT *
FROM s3('https://your-bucket.s3.amazonaws.com/unload/users/*', '<key>', '<secret>', 'CSV');
```

Prefer **Parquet over CSV** for production (compression, transfer and ingest speed). Redshift `SORTKEY (a, b)` maps to `ORDER BY (a, b)`; no VACUUM/ANALYZE needed for new data. Type table (incl. `HLLSKETCH`→`AggregateFunction(uniqHLL12, X)`, `SUPER`→Tuple/Nested/Array/JSON/Map): `references/type-mappings.md`.

## Self-managed ClickHouse → ClickHouse Cloud

`remoteSecure()` lets you "pull the data from source to destination, or push the data from the source, depending on the network availability."

```sql
-- On the source: restricted export user
CREATE USER exporter IDENTIFIED WITH SHA256_PASSWORD BY 'password-here' SETTINGS readonly = 1;
GRANT SELECT ON db.table TO exporter;
SELECT create_table_query FROM system.tables WHERE database = 'db' AND table = 'table';

-- On Cloud: recreate the table, but change the engine to ReplicatedMergeTree() with NO parameters,
-- preserving ORDER BY / PRIMARY KEY / PARTITION BY / SETTINGS. Then pull:
INSERT INTO db.table SELECT * FROM
remoteSecure('source-hostname', db, table, 'exporter', 'password-here');
```

Prerequisite: source IP in the destination's **IP Access List** (or push from the source if it cannot be reached inbound). Cleanup: remove the IP entry and `DROP USER exporter`. The same flow serves Cloud↔Cloud migrations.

## Elasticsearch

A dedicated guide exists (index→table concept mapping, query translation, migration strategies); for observability use cases the docs point to the **Elasticsearch → ClickStack** migration documentation.

## Common pitfalls

- **Porting the source schema 1:1** — all-`Nullable` columns, `BIGINT` everywhere, TEXT for enums. Optimize types during migration (see the documented Postgres example table and `clickhouse-expert:schema-design`).
- **Expecting CDC tables to be duplicate-free.** ReplacingMergeTree dedups only at merge time; every query path needs a dedup strategy (`references/cdc-patterns.md`).
- **Choosing a ClickHouse ordering key different from the Postgres primary key** without updating `REPLICA IDENTITY` — deleted rows arrive with NULLs in non-PK columns and dedup breaks.
- **Snowflake VARIANT loaded as plain String** when you needed structure — apply `JSONExtract` at insert.
- **Using `postgresql()` against Redshift** — fails (PG 8.x wire version); use JDBC Bridge or S3 UNLOAD.
- **High-cardinality `PARTITION BY`** copied from source partitioning schemes — ">100 partitions should be avoided".
- **Forgetting the IP Access List** before `remoteSecure`/clickhouse-local pushes to Cloud.
- The BigQuery comparison page's "multi-statement transactions are on ClickHouse's roadmap for 2024" text is stale doc content — don't repeat it as current fact.

## When to read the references

- Read `references/type-mappings.md` for the complete per-source data type mapping tables (PostgreSQL, Snowflake, BigQuery, Redshift) with mapping caveats, and the documented status of MySQL mappings.
- Read `references/cdc-patterns.md` for CDC deduplication SQL (FINAL, row policies, views, refreshable materialized views), custom ordering keys, `REPLICA IDENTITY` setup, and the ReplacingMergeTree upsert schema pattern.

## Sources

- https://clickhouse.com/docs/get-started/migrate/overview
- https://clickhouse.com/docs/get-started/migrate/postgres/overview
- https://clickhouse.com/docs/get-started/migrate/postgres/migration-guide/migration-guide-part1
- https://clickhouse.com/docs/get-started/migrate/postgres/migration-guide/migration-guide-part2
- https://clickhouse.com/docs/get-started/migrate/postgres/migration-guide/migration-guide-part3
- https://clickhouse.com/docs/integrations/postgresql/data-type-mappings
- https://clickhouse.com/docs/integrations/clickpipes/postgres/deduplication
- https://clickhouse.com/docs/integrations/clickpipes/postgres/ordering_keys
- https://clickhouse.com/docs/get-started/migrate/snowflake/overview
- https://clickhouse.com/docs/get-started/migrate/snowflake/migration-guide
- https://clickhouse.com/docs/get-started/migrate/snowflake/sql-translation-reference
- https://clickhouse.com/docs/get-started/migrate/bigquery/overview
- https://clickhouse.com/docs/get-started/migrate/bigquery/migrating-to-clickhouse-cloud
- https://clickhouse.com/docs/get-started/migrate/redshift/overview
- https://clickhouse.com/docs/get-started/migrate/redshift/migration-guide
- https://clickhouse.com/docs/get-started/migrate/redshift/sql-translation-reference
- https://clickhouse.com/docs/cloud/migration/clickhouse-local
- https://clickhouse.com/docs/cloud/migration/clickhouse-to-cloud
- https://clickhouse.com/docs/get-started/migrate/elastic/overview
- https://clickhouse.com/docs/data-modeling/denormalization
