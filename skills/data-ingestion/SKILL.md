---
name: data-ingestion
description: ClickHouse data ingestion end-to-end - INSERT batching and too-many-parts avoidance, async inserts, insert deduplication and retries, input/output formats (CSV, JSONEachRow, Parquet, Native, Avro), schema inference, table functions (s3, file, url, remote, postgresql, mysql), Kafka engine pipelines, S3Queue continuous ingest, RabbitMQ/NATS/FileLog streaming, Buffer engine, clickhouse-client and clickhouse-local file loading. Use when loading data into ClickHouse, building Kafka or S3 ingestion pipelines, tuning insert throughput, fixing "too many parts" errors, choosing a format, or setting up async inserts.
---

# ClickHouse Data Ingestion

Covers getting data into ClickHouse reliably and fast: synchronous vs asynchronous inserts, batching, part-count management, retry-safe deduplication, format selection, table functions for pull-based ingest, and streaming engines (Kafka, S3Queue, RabbitMQ, NATS, FileLog) with the canonical engine -> materialized view -> MergeTree pipeline. For target-table engine choice (ReplacingMergeTree etc.), use the `clickhouse-expert:schema-design` skill. For MV mechanics, use `clickhouse-expert:materialized-views`. For migration-specific pipelines, use `clickhouse-expert:migrations`.

## Decision guide: insert strategy

| Situation | Strategy |
|---|---|
| Client can batch before sending | Synchronous INSERTs, 10,000-100,000 rows per batch, ~1 insert query/second |
| Many small real-time payloads from distributed agents (observability, IoT, log shippers) | `async_insert = 1, wait_for_async_insert = 1` (server-side batching) |
| Continuous stream from Kafka/Redpanda/MSK | Kafka engine + MV -> MergeTree (or ClickPipes on ClickHouse Cloud) |
| Files continuously landing in S3 | S3Queue engine + MV -> MergeTree (or S3 ClickPipes on Cloud, which has exactly-once semantics) |
| One-time bulk load from object storage | `INSERT INTO ... SELECT FROM s3(...)` (or `s3Cluster` for parallel cluster reads) |
| Local files | `clickhouse-client` with `FROM INFILE` / piped `FORMAT`; `clickhouse-local` for transform-then-load |
| Pull from OLTP databases | `postgresql()` / `mysql()` table functions or engines |
| Legacy many-small-INSERT clients that cannot be changed | Buffer engine (last resort; docs recommend async inserts instead) |

## Decision guide: format for ingestion

Documented ranking for insert performance:

1. **Native** (recommended): truly columnar, minimal server-side parsing. Best for ClickHouse-to-ClickHouse and high-performance clients.
2. **RowBinary**: efficient row-based alternative when columnar transformation is hard client-side.
3. **Parquet**: best columnar interchange format for object storage; ClickHouse maps types both ways.
4. **CSV/TSV**: universal text interchange; `WithNames`/`WithNamesAndTypes` variants carry headers.
5. **JSONEachRow** (aliases JSONLines, NDJSON, JSONL): easiest to produce but expensive to parse - "suitable only for low-volume cases".

Wire compression: LZ4 (default) unless bandwidth-constrained or paying egress - then ZSTD.

## INSERT best practices

- Batch **at least 1,000 rows; ideally 10,000-100,000** per INSERT. This is "the single most important optimization for ingest throughput".
- Target **~1 insert query per second** so background merges keep up (constraint relaxed with async inserts).
- Pre-sorting by primary key is optional; only worthwhile if data is nearly ordered or client CPU is spare.
- Data becomes queryable after each `max_insert_block_size` rows completes (documented as ~1 million rows / 1,048,576 per the Kafka docs; ClickHouse "squashes" small blocks into larger ones before disk writes).
- Table constraints are checked per row on insert; a violation aborts the query with the constraint name.

INSERT syntax variants:

```sql
INSERT INTO [TABLE] [db.]table [(c1, c2)] [SETTINGS ...] VALUES (v11, v12), (v21, v22)
INSERT INTO [db.]table [(c1, c2)] FORMAT format_name data_set
INSERT INTO [TABLE] [db.]table [(c1, c2)] SELECT ...
INSERT INTO [TABLE] [db.]table [(c1, c2)] FROM INFILE file_name [COMPRESSION type] [SETTINGS ...] [FORMAT format_name]
INSERT INTO [TABLE] FUNCTION table_func ...
```

Column lists support `*` and the `APPLY` / `EXCEPT` / `REPLACE` modifiers.

## "Too many parts" - diagnosis and fix

Enforced by two MergeTree settings: `parts_to_throw_insert` (default 3000, per partition) and `max_parts_in_total` (default 100000, whole table). `parts_to_delay_insert` (default 1000) throttles first.

Documented root causes: (1) frequent small synchronous inserts, (2) high-cardinality partitioning keys, (3) inserts spanning many partition values, (4) merges lagging (storage throughput, disk space, CPU/IO contention).

Diagnose:

```sql
SELECT partition_id, count() AS active_parts
FROM system.parts
WHERE active AND database = '<db>' AND table = '<table>'
GROUP BY partition_id ORDER BY active_parts DESC;
```

Also check `system.merges` for stuck merges. Remediation in documented order:
1. Batch inserts to 10,000-100,000 rows, ~1 insert/second.
2. Enable `async_insert = 1` with `wait_for_async_insert = 1`.
3. Use a low-cardinality partitioning key; never partition by user/request identifiers.
4. Fix merge bottlenecks (storage perf, disk, CPU/IO).
5. Do NOT just raise `parts_to_throw_insert`/`max_parts_in_total` - it "masks underlying problems without resolving them".

Async inserts do not immunize you: each flush creates at least one part per distinct partition key value in the buffer.

## Async inserts (essentials)

```sql
-- per query
INSERT INTO YourTable SETTINGS async_insert=1, wait_for_async_insert=1 VALUES (...);
-- per user
ALTER USER default SETTINGS async_insert = 1;
-- flush pending buffers (e.g. before shutdown)
SYSTEM FLUSH ASYNC INSERT QUEUE;
```

- Flush happens on the FIRST of: buffer size (`async_insert_max_data_size`), time (`async_insert_busy_timeout_ms`), or query count (`async_insert_max_query_number`, 450).
- `wait_for_async_insert = 1` (default, recommended): ack only after disk flush, errors returned synchronously. `= 0` is fire-and-forget - "very risky", no dead-letter queue.
- **Conflicted defaults - never assume.** Official pages disagree on `async_insert` default (0 vs 1) and `async_insert_max_data_size` (10 MiB vs 100 MiB). Always set explicitly and verify on your server:

```sql
SELECT name, value, description FROM system.settings
WHERE name IN ('async_insert', 'async_insert_max_data_size', 'wait_for_async_insert');
```

- `INSERT INTO ... SELECT` never goes async - always synchronous regardless of `async_insert`.
- Parsing happens at flush time: one bad row rejects the whole query payload.
- Dedup is disabled for async inserts by default; enabling `async_insert_deduplicate` is warned against when dependent materialized views exist.

## Insert deduplication (safe retries)

- Synchronous inserts are **idempotent by default**: blocks are hashed (`block_id`) and duplicates within the dedup window are dropped. Retries must resend identical, identically-ordered data.
- `insert_deduplicate` (default 1). Critical: data inserted with `insert_deduplicate=0` can never be deduplicated later - block IDs were not recorded.
- `insert_deduplication_token` - user-supplied identity, takes priority over content hashing. Required when rows are non-idempotent (e.g. `DEFAULT now()` columns).
- Windows: `replicated_deduplication_window` (10000 blocks) / `replicated_deduplication_window_seconds` (3600) for ReplicatedMergeTree; `non_replicated_deduplication_window` (0 = off) for plain MergeTree.
- `deduplicate_blocks_in_dependent_materialized_views = 1` extends dedup through MVs to their target tables.
- `INSERT ... SELECT` retry stability requires exactly `ORDER BY ALL` (plain `ORDER BY` "isn't implemented yet" for this) and an unchanged source.

## Canonical Kafka pipeline

```sql
-- 1. Kafka source table (a consumer, not storage)
CREATE TABLE queue (timestamp UInt64, level String, message String)
ENGINE = Kafka()
SETTINGS kafka_broker_list = 'localhost:9092',
         kafka_topic_list = 'topic',
         kafka_group_name = 'group1',
         kafka_format = 'JSONEachRow';

-- 2. Destination table
CREATE TABLE daily (day Date, level String, total UInt64)
ENGINE = SummingMergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (day, level);

-- 3. MV = the pump; consumption starts immediately on creation
CREATE MATERIALIZED VIEW consumer TO daily
AS SELECT toDate(toDateTime(timestamp)) AS day, level, count() AS total
FROM queue GROUP BY day, level;

SELECT level, sum(total) FROM daily GROUP BY level;
```

Operations: `DETACH TABLE consumer; ... ATTACH TABLE consumer;` pauses/resumes (offsets preserved via consumer group). To change engine settings, DROP and recreate the Kafka table - the MV persists. Delivery is **at-least-once**; duplicates possible on offset-commit failures or rebalances. Error handling: `kafka_handle_error_mode = 'stream'` exposes `_raw_message`/`_error` virtual columns instead of throwing. On ClickHouse Cloud, ClickPipes is the recommended alternative.

## Canonical S3Queue pipeline (continuous S3 ingest)

```sql
CREATE TABLE s3queue_engine_table (name String, value UInt32)
    ENGINE = S3Queue('https://bucket/*.csv', 'CSV', 'gzip')
    SETTINGS mode = 'unordered';    -- mode required since 24.6; 'ordered' or 'unordered'

CREATE TABLE stats (name String, value UInt32) ENGINE = MergeTree() ORDER BY name;

CREATE MATERIALIZED VIEW consumer TO stats
    AS SELECT name, value FROM s3queue_engine_table;
```

- `ordered`: lexicographic processing; a file sorting before the last-processed name is ignored; only max filename tracked in Keeper; `buckets` (24.6+) enables distributed processing.
- `unordered`: full processed-file set tracked in ZooKeeper (`tracked_files_limit` default 1000); `processing_threads_num` controls parallelism.
- `after_processing`: `keep` (default) / `delete` / `move` / `tag`.
- Direct SELECT is forbidden by default (`stream_like_engine_allow_direct_select = true` to override). Monitor via `system.s3queue_metadata_cache` (live) and `system.s3queue_log` (history).
- Duplicate risk exists on retries/ZooKeeper session expiry; `use_persistent_processing_nodes = 1` mitigates abnormal termination (25.8+). For power-loss durability set `fsync_after_insert = 1` (and `fsync_part_directory = 1` when MVs are involved) on the target.

AzureQueue is the Azure Blob sibling with the same settings model.

## Table-function ingest quick reference

```sql
-- S3 read + load (format/compression auto-detected from extension)
INSERT INTO trips
SELECT * FROM s3('https://bucket/nyc-taxi/trips_*.gz', 'TabSeparatedWithNames');

-- S3 export, partitioned into one file per key
INSERT INTO FUNCTION s3('https://bucket/csv/trips_{_partition_id}.csv.lz4', 's3_key', 's3_secret', 'CSV')
PARTITION BY payment_type
SELECT * FROM trips LIMIT 100000;

-- Local file with explicit structure
SELECT * FROM file('data.binary', RowBinary, 'path String, month Date, hits UInt32');

-- Remote ClickHouse (one-time migration / ad-hoc only; reconnects per request)
SELECT * FROM remoteSecure('host:9440', db.table, 'user', 'password');

-- PostgreSQL pull (INSERT needs the TABLE FUNCTION keyword)
INSERT INTO TABLE FUNCTION postgresql('host:5432','db','tbl','user','pass') (c1) VALUES (1);

-- Transform during insert with input()
INSERT INTO target SELECT lower(col1), col3 * col3 FROM input('col1 String, col2 Date, col3 Int32')
FORMAT CSV
```

Wildcards for s3/file/hdfs/azureBlobStorage reads: `*`, `**` (recursive), `?`, `{abc,def}`, `{N..M}`. Schema inference runs when `structure` is omitted (`DESCRIBE s3(...)` to preview). Table functions are unavailable when `allow_ddl` is disabled.

## Loading local files

```bash
# pipe
zcat < hackernews.csv.gz | clickhouse-client --query "INSERT INTO hackernews FORMAT CSV"
# INFILE with compression
clickhouse-client --query "INSERT INTO hackernews FROM INFILE 'hackernews.csv.gz' COMPRESSION 'gzip' FORMAT CSV;"
# clickhouse-local: transform then convert (formats auto-detected from extensions)
clickhouse-local --query "SELECT * FROM table" < data.json > data.csv
clickhouse-local --copy < data.json > data.csv
```

`clickhouse-local` can query files directly (`SELECT * FROM 'reviews*.jsonl'`), DESCRIBE them, and read remote s3/url sources - then load results into a running server via table functions.

## Common pitfalls

- **Direct SELECT on a Kafka table advances offsets** - messages read once; use only for debugging (`stream_like_engine_allow_direct_select`).
- **Kafka engine does not support columns with DEFAULT values** - add defaults at the MV level.
- **`kafka_thread_per_consumer` default is documented inconsistently** (engine reference: 0; integration guide: 1). Always set it explicitly; set 1 for parallel flushing.
- **S3 writable tables/functions cannot rewrite existing files** - "inserts only support new files" unless `s3_truncate_on_insert=1` or `s3_create_new_file_on_insert=1`.
- **`.parquet.snappy` suffix**: pass `compression_method='none'` or ClickHouse tries to decompress the whole file.
- **CSV vs TSV asymmetry**: `input_format_csv_empty_as_default = 1` but `input_format_tsv_empty_as_default = 0` - empty TSV fields do not become column defaults by default.
- **Schema inference samples only** `input_format_max_rows_to_read_for_schema_inference` (25,000) rows / 32MB; columns appearing only later in the data are ignored and cannot be queried.
- **Buffer engine**: no index (buffer reads are full scans), `FINAL`/`SAMPLE` incorrect for buffered rows, buffered data lost on abnormal restart, breaks dedup to replicated destinations. Docs: "A recommended alternative to the Buffer Table Engine is enabling asynchronous inserts."
- **remote()/cluster() re-establish a connection per request** - unsuitable for high-volume ingest; use Distributed tables.
- **s3Cluster scales at file granularity** - you need at least as many files as nodes.

## When to read the references

Read `references/async-inserts-dedup.md` for every async-insert setting (with the documented default conflicts), adaptive busy timeout, dedup internals and windows, MergeTree ingest-related table settings, and Buffer engine full parameters/caveats.
Read `references/formats-reference.md` for the full input/output format catalog, CSV/TSV/Values/Template/Regexp settings tables, JSON family, Parquet type maps and settings, Native/RowBinary encodings, Avro/AvroConfluent, Protobuf, and schema-inference controls.
Read `references/kafka-pipelines.md` for all Kafka engine settings, error-handling modes, virtual columns, Keeper offset storage, named collections, XML librdkafka config, throughput tuning, S3Queue full settings table, and RabbitMQ/NATS/FileLog syntax.
Read `references/table-functions.md` for full signatures of s3/s3Cluster/gcs/azureBlobStorage/hdfs/file/url/remote/postgresql/mysql/mongodb/input/format/null and credential patterns including named collections.

## Sources

- https://clickhouse.com/docs/best-practices/selecting-an-insert-strategy
- https://clickhouse.com/docs/guides/inserting-data
- https://clickhouse.com/docs/sql-reference/statements/insert-into
- https://clickhouse.com/docs/knowledgebase/exception-too-many-parts
- https://clickhouse.com/docs/optimize/asynchronous-inserts
- https://clickhouse.com/docs/guides/developer/deduplicating-inserts-on-retries
- https://clickhouse.com/docs/interfaces/formats
- https://clickhouse.com/docs/interfaces/schema-inference
- https://clickhouse.com/docs/sql-reference/table-functions/s3
- https://clickhouse.com/docs/integrations/kafka/kafka-table-engine
- https://clickhouse.com/docs/engines/table-engines/integrations/kafka
- https://clickhouse.com/docs/reference/engines/table-engines/integrations/s3queue
- https://clickhouse.com/docs/reference/engines/table-engines/special/buffer
- https://clickhouse.com/docs/operations/utilities/clickhouse-local
- https://clickhouse.com/docs/integrations/s3
