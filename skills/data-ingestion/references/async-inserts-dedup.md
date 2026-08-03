# Async inserts, deduplication, and ingest-related settings

Contents:
1. Async insert settings (with documented default conflicts)
2. Flush conditions, buffers, return modes
3. Adaptive busy timeout (v24.2+)
4. Async inserts vs Buffer engine; Buffer engine reference
5. Deduplication of inserts (retries, tokens, windows, MV interplay)
6. Insert block-size / parallelism settings
7. MergeTree table-level settings relevant to ingest
8. Query-time dedup engines (pointer)

## 1. Async insert settings

CONFLICT WARNING: two official doc pages disagree on two defaults. Never assume them — set explicitly and verify:

```sql
SELECT name, value, description FROM system.settings
WHERE name IN ('async_insert', 'async_insert_max_data_size');
```

| Setting | Documented value(s) | Notes |
|---|---|---|
| `async_insert` | CONFLICT: `0` (optimize guide / best practices) vs `1` (Cloud-oriented settings reference). MergeTree *table-level* `async_insert` is `0`. | Environment/version dependent. Always set explicitly. |
| `async_insert_max_data_size` | CONFLICT: `100 MiB` (guides) vs `10485760` = 10 MiB (settings reference) | Max unparsed bytes collected per query before flush. Verify via `system.settings`. |
| `async_insert_busy_timeout_ms` | `200` ms; `1000` ms on ClickHouse Cloud | Max wait before flush (time threshold). |
| `async_insert_max_query_number` | `450` | Max insert queries before flush — applies only when deduplication is enabled. |
| `wait_for_async_insert` | `1` (per the guide pages) | Ack after flush vs after buffering. |
| `async_insert_use_adaptive_busy_timeout` | `1` (enabled by default since v24.2) | See §3. |
| `async_insert_busy_timeout_min_ms` | `50` ms | Initial value for the adaptive algorithm. |
| `async_insert_busy_timeout_max_ms` | `200` ms (`1000` ms on Cloud) | Upper bound for adaptive timeout. |
| `async_insert_busy_timeout_increase_rate` | `0.2` | Adaptive growth rate. |
| `async_insert_busy_timeout_decrease_rate` | `0.2` | Adaptive shrink rate. |
| `async_insert_deduplicate` | `0` (disabled) | Enables dedup for async inserts in replicated tables. |
| `async_insert_poll_timeout_ms` | `10` ms | Polling the async insert queue. |

Enabling patterns (verbatim from docs):

```sql
ALTER USER default SETTINGS async_insert = 1;

INSERT INTO YourTable SETTINGS async_insert=1, wait_for_async_insert=1 VALUES (...);

SYSTEM FLUSH ASYNC INSERT QUEUE;   -- flush pending buffers, e.g. before shutdown
```

JDBC connection strings:

```
jdbc:ch://HOST.clickhouse.cloud:8443/?user=default&password=PASSWORD&ssl=true&custom_http_params=async_insert=1,wait_for_async_insert=1
jdbc:ch://HOST.clickhouse.cloud:8443/?async_insert=1&wait_for_async_insert=1
```

## 2. Flush conditions, buffers, return modes

Data is flushed when the FIRST threshold is reached:
1. `async_insert_max_data_size` (buffer size)
2. `async_insert_busy_timeout_ms` (time)
3. `async_insert_max_query_number` (accumulated query count; only with dedup enabled)

Buffer granularity: separate buffers exist **per insert shape and settings combination**, and **per node** in clusters.

Return modes:
- `wait_for_async_insert = 1` (default, recommended for production): server acks only after successful disk flush; errors are returned synchronously to the client.
- `wait_for_async_insert = 0` (fire-and-forget): acks on buffering. Documented warning: "this is very risky because your INSERT client may not be aware if there are errors." No dead-letter queue; failures only visible in server logs.

Caveats:
- `INSERT INTO ... SELECT` **never goes async** — always synchronous regardless of `async_insert`.
- Parsing happens at flush time: one parsing error rejects the entire query payload.
- Each flush creates at least one part per distinct partition key value present in the buffer; even without an explicit partition key, buffered data exceeding `max_insert_block_size` (~1M rows) can produce multiple parts. High-cardinality partition keys still cause "too many parts".

When to use async inserts: many small, frequent inserts from distributed clients (observability, IoT, log shippers); when client-side batching is impractical. NOT for `INSERT ... SELECT`; NOT a substitute for fixing a bad partition key.

## 3. Adaptive busy timeout (v24.2+)

`async_insert_use_adaptive_busy_timeout` dynamically adjusts the flush timeout between `async_insert_busy_timeout_min_ms` and `async_insert_busy_timeout_max_ms`: the timeout shortens when data arrives frequently and lengthens when sparse. Particularly valuable with `wait_for_async_insert = 1` (lower ack latency under bursty load).

## 4. Async inserts vs Buffer engine; Buffer reference

Documented advantages of async inserts over the legacy Buffer engine: no DDL needed, per-insert-shape buffering granularity, durability in the default mode, simpler cluster deployment. Docs: "A recommended alternative to the Buffer Table Engine is enabling asynchronous inserts."

Buffer engine (when you still need it — e.g. too many INSERTs from many servers and buffering before insertion is impossible):

```sql
Buffer(database, table, num_layers, min_time, max_time, min_rows, max_rows, min_bytes, max_bytes
       [, flush_time [, flush_rows [, flush_bytes]]])
```

```sql
CREATE TABLE merge.hits_buffer AS merge.hits
ENGINE = Buffer(merge, hits, 1, 10, 100, 10000, 1000000, 10000000, 100000000)
```

Flush rule: data is flushed when ALL `min*` conditions are met, or AT LEAST ONE `max*` condition is met. Optional `flush_*` parameters trigger independent background flushes (0 = disabled) without adding INSERT latency. Memory: scales with `num_layers` (e.g. 16 layers x `max_bytes=100000000` ~ 1.6 GB).

Caveats (all documented):
- No index — reads from the buffer are full scans.
- `FINAL` and `SAMPLE` "do not work correctly for Buffer tables" (applied to the destination only).
- Rows may reach the destination in different order/block sizes; this **breaks deduplication** for replicated destinations — exactly-once cannot be relied on.
- Buffered (unflushed) data is lost on abnormal server restart.
- One buffer layer is locked during writes, delaying reads on that layer.
- For `CollapsingMergeTree` destinations use `num_layers = 1`.
- Pre-October-2021 versions error with "Block structure mismatch" after destination-schema ALTERs.

## 5. Deduplication of inserts

### Mechanics

ClickHouse splits inserted data into blocks by row/byte counts. Each block gets a `block_id` — a hash of its data — used as the dedup key against a finite dedup log. Identical `block_id` within the window = duplicate, silently dropped. Synchronous inserts are therefore **idempotent by default**: safe to retry when an ack was lost or a server-side failure timed out, provided clients "retry consistently without modifying or reordering data."

### Settings

- `insert_deduplicate` — query-level, default `1`. Set `0` to skip dedup in `INSERT INTO SELECT` for throughput. Critical limitation: data inserted with `insert_deduplicate=0` cannot be deduplicated later, even on retry with it enabled, because block IDs were never recorded.
- `insert_deduplication_token` — user-provided unique identifier per insert operation; **takes priority over content hashing**. Use when identical data blocks occur naturally within one insert, or for deterministic dedup regardless of content.
- `deduplicate_blocks_in_dependent_materialized_views = 1` on the source insert — extends dedup to MV destination tables; ClickHouse "calculates the block_id by hashing a string that combines the block_ids from the source table and additional identifiers".

### Dedup windows (MergeTree table settings)

| Setting | Default | Applies to |
|---|---|---|
| `replicated_deduplication_window` | `10000` blocks | ReplicatedMergeTree (dedup on by default) |
| `replicated_deduplication_window_seconds` | `3600` | ReplicatedMergeTree, time-based |
| `non_replicated_deduplication_window` | `0` (off) | non-replicated MergeTree |

### Non-idempotent data

Documented example: rows with `createdAt DateTime64(3) DEFAULT now()` are always unique, so content hashing never matches on retry. Fix: pass `insert_deduplication_token` to identify the batch manually.

### Documented gotchas

1. Window overflow: enough intervening inserts push the original `block_id` out of the log — retry inserts a duplicate.
2. `INSERT ... SELECT` instability: if the source changes between retries, blocks differ and dedup fails.
3. MV sync risk: if all retries fail, it is uncertain which dependent tables received data.
4. For stable `INSERT ... SELECT` dedup you must use exactly `ORDER BY ALL` ("Support for ORDER BY isn't implemented yet" — only `ORDER BY ALL` works reliably).
5. MV dedup tracks **origin**, not transformed output: identical transformed blocks from different source data are NOT deduped.
6. Async inserts: dedup disabled by default; enabling `async_insert_deduplicate` is warned against when dependent materialized views exist.

## 6. Insert block-size / parallelism settings

| Setting | Default (as documented) | Notes |
|---|---|---|
| `max_insert_block_size` | "~1 million rows"; Kafka page: aligns at `1048576` | Block visibility/squashing unit |
| `min_insert_block_size_rows` | `1048545` | |
| `min_insert_block_size_bytes` | `256 MiB` | |
| `max_insert_threads` | `1` open source; `4` ClickHouse Cloud | |
| `parallel_distributed_insert_select` | set to `2` to run SELECT+INSERT on each cluster node independently | 3x insert throughput in the documented Stack Overflow example |
| `optimize_on_insert` | `1`; set `0` to defer merging to background for high-throughput inserts | |
| `insert_deduplicate` | `1` | see §5 |

Documented sizing formula for bulk S3 loads:

```
max_insert_threads           = ~50% of available CPU cores
peak_memory_usage_in_bytes   = total available RAM (or the portion allocated to the task)
min_insert_block_size_bytes  = peak_memory_usage_in_bytes / (3 x max_insert_threads)
min_insert_block_size_rows   = 0   (disable the row-based threshold)
```

Worked example: 8 cores / 32 GiB per node -> `max_insert_threads=4`, `min_insert_block_size_bytes=2863311530` (~2.86 GB); documented >33% insert speedup on the Stack Overflow dataset.

## 7. MergeTree table-level settings relevant to ingest

Configurable via server config, per-table `SETTINGS`, or `ALTER TABLE ... MODIFY SETTING`.

| Setting | Default |
|---|---|
| `parts_to_delay_insert` | `1000` |
| `parts_to_throw_insert` | `3000` |
| `inactive_parts_to_delay_insert` | `0` |
| `inactive_parts_to_throw_insert` | `0` |
| `max_parts_in_total` | `100000` |
| `max_avg_part_size_for_too_many_parts` | `1073741824` |
| `max_delay_to_insert` | `1` (seconds) |
| `min_bytes_for_wide_part` | `10485760` |
| `async_insert` (table-level) | `0` |
| `number_of_free_entries_in_pool_to_execute_mutation` | `20` |
| `replicated_deduplication_window` | `10000` |
| `replicated_deduplication_window_seconds` | `3600` |
| `non_replicated_deduplication_window` | `0` |

## 8. Query-time dedup engines (pointer)

ClickHouse dedup of *stored* data is eventual (at merge time): "ClickHouse doesn't check for an existing primary key before inserting a row." For upsert emulation use ReplacingMergeTree; for update/delete streams use CollapsingMergeTree / VersionedCollapsingMergeTree, and read with `FINAL` or GROUP-BY-with-business-logic (documented as often faster than `FINAL`). Engine selection details: use the `clickhouse-expert:schema-design` skill.

Sources: https://clickhouse.com/docs/optimize/asynchronous-inserts , https://clickhouse.com/docs/reference/settings/session-settings/async-insert , https://clickhouse.com/docs/best-practices/selecting-an-insert-strategy , https://clickhouse.com/docs/guides/developer/deduplicating-inserts-on-retries , https://clickhouse.com/docs/operations/settings/merge-tree-settings , https://clickhouse.com/docs/integrations/s3/performance , https://clickhouse.com/docs/reference/engines/table-engines/special/buffer , https://clickhouse.com/docs/guides/developer/deduplication
