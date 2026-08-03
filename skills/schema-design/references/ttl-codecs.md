# TTL and compression codecs — reference

Contents:
1. Column TTL
2. Table TTL (all actions)
3. TTL timing and settings
4. ALTER TTL
5. Storage policies / tiered storage
6. General-purpose codecs
7. Specialized codecs
8. Encryption codecs
9. Codec chaining and selection guidance
10. Measuring compression

## 1. Column TTL

```sql
TTL time_column
TTL time_column + interval        -- e.g. + INTERVAL 1 MONTH, + INTERVAL 15 HOUR
```

```sql
CREATE TABLE tab
(
    d DateTime,
    a Int TTL d + INTERVAL 1 MONTH,
    b Int TTL d + INTERVAL 1 MONTH,
    c String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(d)
ORDER BY d;
```

Add or modify a column TTL later:

```sql
ALTER TABLE tab MODIFY COLUMN c String TTL d + INTERVAL 1 DAY;

-- multiple at once
ALTER TABLE customers
MODIFY COLUMN balance Int32 TTL timestamp + INTERVAL 2 HOUR,
MODIFY COLUMN address String TTL timestamp + INTERVAL 2 HOUR;
```

Behavior: when a value expires, ClickHouse "replaces the column value with the default value of its data type"; if all values in a column of a part expire, the column file is deleted from that part. "The TTL clause can't be used for key columns."

## 2. Table TTL

```sql
TTL expr
    [DELETE|RECOMPRESS codec_name1|TO DISK 'xxx'|TO VOLUME 'xxx'][, ...]
    [WHERE conditions]
    [GROUP BY key_expr [SET v1 = aggr_func(v1) [, v2 = aggr_func(v2) ...]]]
```

- TTL expression must result in `Date` or `DateTime`. Default action is `DELETE`; **only one DELETE rule per table** unless distinguished by `WHERE`.
- Actions: `DELETE` (remove rows), `RECOMPRESS codec` (rewrite the part with another codec), `TO DISK 'x'` / `TO VOLUME 'x'` (tiered storage moves), `GROUP BY` (roll expired rows up into aggregates).
- **For moving or recompressing, ALL rows of a part must satisfy the TTL expression.**

Delete + tiering combined:

```sql
CREATE TABLE tab (d DateTime, a Int)
ENGINE = MergeTree
PARTITION BY toYYYYMM(d)
ORDER BY d
TTL d + INTERVAL 1 MONTH DELETE,
    d + INTERVAL 1 WEEK TO VOLUME 'aaa',
    d + INTERVAL 2 WEEK TO DISK 'bbb';
```

Conditional deletes (`WHERE`):

```sql
CREATE TABLE events (event String, time DateTime, value UInt64)
ENGINE = MergeTree
ORDER BY (event, time)
TTL time + INTERVAL 1 MONTH DELETE WHERE event != 'error',
    time + INTERVAL 6 MONTH DELETE WHERE event = 'error';
```

Recompression tiers:

```sql
CREATE TABLE table_for_recompression (d DateTime, key UInt64, value String)
ENGINE = MergeTree()
ORDER BY tuple()
PARTITION BY key
TTL d + INTERVAL 1 MONTH RECOMPRESS CODEC(ZSTD(17)),
    d + INTERVAL 1 YEAR RECOMPRESS CODEC(LZ4HC(10))
SETTINGS min_rows_for_wide_part = 0, min_bytes_for_wide_part = 0;
```

GROUP BY rollup (the GROUP BY key must be a prefix of the primary key):

```sql
CREATE TABLE hits (
    timestamp DateTime,
    id String,
    hits Int32,
    max_hits Int32 DEFAULT hits,
    sum_hits Int64 DEFAULT hits
)
ENGINE = MergeTree
PRIMARY KEY (id, toStartOfDay(timestamp), timestamp)
TTL timestamp + INTERVAL 1 DAY
    GROUP BY id, toStartOfDay(timestamp)
    SET max_hits = max(max_hits),
        sum_hits = sum(sum_hits);
```

Tiered storage via ALTER (TTL moves to disk/volume are **not supported in ClickHouse Cloud**):

```sql
ALTER TABLE my_table
    MODIFY TTL
        trade_date TO VOLUME 'hot_volume',
        trade_date + INTERVAL 2 YEAR TO VOLUME 'warm_volume',
        trade_date + INTERVAL 4 YEAR TO VOLUME 'cold_volume';
```

## 3. TTL timing and settings

- "Data with an expired TTL is removed when ClickHouse merges data parts" — never immediately. To force cleanup before reading: `OPTIMIZE TABLE tab FINAL`.
- `merge_with_ttl_timeout` (default 14400 s = 4 h) — minimum delay between delete-TTL merges; `merge_with_recompression_ttl_timeout` (14400 s) for recompression TTL. So TTL is applied "at least once every 4 hours" by default.
- `ttl_only_drop_parts` (default 0) — when enabled, a part whose rows are ALL expired is dropped wholesale instead of rewritten. Align partitioning with TTL to make this effective.
- `materialize_ttl_recalculate_only` (default 0).
- **Never use non-deterministic TTL expressions** (`now()`, `rand()`): re-evaluated on every merge, "leading to unpredictable deletion behavior."

## 4. ALTER TTL

```sql
ALTER TABLE [db.]table_name [ON CLUSTER cluster] MODIFY TTL ttl_expression;
ALTER TABLE [db.]table_name [ON CLUSTER cluster] REMOVE TTL;
ALTER TABLE my_table MATERIALIZE TTL;   -- re-apply TTL to existing data
```

After `REMOVE TTL`, previously-expired-but-not-yet-merged rows stop being deleted. For runtime lifecycle operations (mutations, partition drops) use the `clickhouse-expert:data-management` skill.

## 5. Storage policies / tiered storage (self-managed)

Terms: **disk** (mounted device), **volume** (ordered set of equal disks), **storage policy** (volumes + movement rules).

```xml
<storage_configuration>
    <disks>
        <disk_name_1>
            <path>/mnt/fast_ssd/clickhouse/</path>
        </disk_name_1>
        <disk_name_2>
            <path>/mnt/hdd1/clickhouse/</path>
            <keep_free_space_bytes>10485760</keep_free_space_bytes>
        </disk_name_2>
    </disks>
    <policies>
        <policy_name>
            <volumes>
                <volume_name>
                    <disk>disk_name</disk>
                    <max_data_part_size_bytes>1073741824</max_data_part_size_bytes>
                </volume_name>
            </volumes>
            <move_factor>0.2</move_factor>
        </policy_name>
    </policies>
</storage_configuration>
```

Parameters: `max_data_part_size_bytes` (larger parts overflow to the next volume), `move_factor` (0..1 free-space threshold triggering moves), `load_balancing` (`round_robin`/`least_used`), `perform_ttl_move_on_insert`, `prefer_not_to_merge` (not recommended), per-disk `keep_free_space_bytes`. S3, Azure Blob, HDFS and GCS disk types are supported. Inspect placement:

```sql
SELECT name, disk_name FROM system.parts WHERE (table = 'my_table') AND (active = 1);
SELECT volume_name, disks FROM system.storage_policies;
```

## 6. General-purpose codecs

Default compression: "ClickHouse applies lz4 compression in the self-managed version, and zstd in ClickHouse Cloud." Reset a column to defaults with `ALTER TABLE t MODIFY COLUMN c CODEC(Default);`

| Codec | Notes |
|---|---|
| `NONE` | no compression |
| `LZ4` | fast lossless; the self-managed default |
| `LZ4HC[(level)]` | high-compression LZ4; levels [1,12], default 9, recommended [4,9] |
| `ZSTD[(level)]` | levels [1,22], default 1; best compression ratios |
| `ZXC[(level)]` | newer general-purpose codec; levels [1,7], default 3 |
| `ZSTD_QAT` | listed as obsolete |
| `DEFLATE_QPL` | listed as obsolete |

## 7. Specialized codecs

These preprocess data so a general-purpose codec compresses better; most do not compress by themselves.

| Codec | Mechanism / best for |
|---|---|
| `Delta(delta_bytes)` | stores differences of neighbors; monotonic or small-delta sequences (timestamps, IDs) |
| `DoubleDelta(bytes_size)` | delta-of-deltas; "monotonic sequences with a constant stride, such as time series data" |
| `GCD()` | divides values by the block's greatest common divisor |
| `Gorilla(bytes_size)` | XOR of consecutive floats; gauge readings with random spikes |
| `FPC(level, float_size)` | predictive float compression; faster than Gorilla for 64-bit doubles |
| `ALP(variant)` | adaptive lossless floating-point (listed; details not documented on the fetched page) |
| `SZ3(...)` | listed (error-bounded compression; details not documented on the fetched page) |
| `T64` | transposes 64-value blocks and crops unused high bits; integers incl. Date/DateTime; "sparse data or when the range in a block is small. Avoid T64 for random numbers." |

## 8. Encryption codecs

`AES_128_GCM_SIV`, `AES_256_GCM_SIV`. Warnings: fixed nonce (deterministic encryption); index files remain plaintext on disk; queried literal values may end up in logs. Compression must be specified explicitly before encryption:

```sql
CREATE TABLE mytable
(
    x String CODEC(Delta, LZ4, AES_128_GCM_SIV)
)
ENGINE = MergeTree ORDER BY x;
```

## 9. Codec chaining and selection guidance

Order in the chain matters: specialized encoding first, general-purpose compression second, encryption last (`CODEC(Delta, ZSTD)`, `CODEC(Delta, LZ4, AES_128_GCM_SIV)`).

Documented guidance:

- "ZSTD compression offers the best rates of compression. ZSTD(1) should be the default for most common types."
- "If you get comparable compression between LZ4 and ZSTD, favor the former since it offers faster decompression and needs less CPU. However, ZSTD will outperform LZ4 by a significant margin in most cases."
- "Delta-based codecs work well whenever you have monotonic sequences or small deltas in consecutive values"; DoubleDelta adds little if Delta's first derivative is already small.
- "ZSTD is an effective codec on delta data ... In the presence of ZSTD, other codecs rarely offer further improvement."
- Sorting via `ORDER BY` is the biggest compression lever: identical/adjacent values compress far better (docs measured 50.16 GiB unordered vs 25.15 GiB ordered for the same table).

Example:

```sql
CREATE TABLE posts_v4
(
    `Id` Int32 CODEC(Delta, ZSTD),
    `ViewCount` UInt32 CODEC(Delta, ZSTD),
    `AnswerCount` UInt16 CODEC(Delta, ZSTD)
)
ENGINE = MergeTree
ORDER BY (PostTypeId, toDate(CreationDate), CommentCount);
```

Runtime catalog of available codecs: `system.codecs` (columns: `name`, `method_byte`, `is_compression`, `is_generic_compression`, `is_encryption`, `is_timeseries_codec`, `is_experimental`, `description`).

## 10. Measuring compression

```sql
SELECT name,
   formatReadableSize(sum(data_compressed_bytes)) AS compressed_size,
   formatReadableSize(sum(data_uncompressed_bytes)) AS uncompressed_size,
   round(sum(data_uncompressed_bytes) / sum(data_compressed_bytes), 2) AS ratio
FROM system.columns
WHERE table = 'posts'
GROUP BY name;
```

Compare candidate codecs across table variants by filtering `system.columns` on `table IN (...)` and grouping by `table, name`. Gotcha: if `system.columns` shows zeros, the parts are **compact** (all columns in one file); force wide parts for measurement with `SETTINGS min_bytes_for_wide_part = 0`.
