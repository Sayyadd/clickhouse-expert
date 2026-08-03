# Storage Configuration — Disks, Volumes, Policies, Tiering, Object Storage

Contents:
1. storage_configuration structure and parameters
2. Applying a policy to tables
3. TTL tiering and manual moves
4. Disk types (S3, Azure, encrypted, cache, web, HDFS)
5. Filesystem cache parameters and management
6. Dynamic (inline) disks
7. Monitoring storage

## 1. storage_configuration structure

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
        <policy_name_1>
            <volumes>
                <volume_name_1>
                    <disk>disk_name_from_disks_configuration</disk>
                    <max_data_part_size_bytes>1073741824</max_data_part_size_bytes>
                    <load_balancing>round_robin</load_balancing>
                </volume_name_1>
            </volumes>
            <move_factor>0.2</move_factor>
        </policy_name_1>
    </policies>
</storage_configuration>
```

Parameters:

| Level | Parameter | Notes |
|---|---|---|
| Disk | `path` | Must end with `/` |
| Disk | `keep_free_space_bytes` | Reserved free space |
| Volume | `disk` | Disk name(s) in the volume |
| Volume | `max_data_part_size_bytes` | Larger parts go to the next volume |
| Volume | `load_balancing` | `round_robin` or `least_used` |
| Volume | `least_used_ttl_ms` | Available-space refresh interval, default 60000 ms |
| Volume | `prefer_not_to_merge` | Disables merging on the volume — documented as harmful, not recommended |
| Volume | `volume_priority` | Fill order; lower = higher priority |
| Policy | `move_factor` | Default 0.1 — auto-move to next volume when free space ratio drops below |
| Policy | `perform_ttl_move_on_insert` | Default enabled |

## 2. Applying a policy to tables

```sql
CREATE TABLE table_with_policy (
    EventDate Date,
    OrderID UInt64
) ENGINE = MergeTree
ORDER BY (OrderID, EventDate)
SETTINGS storage_policy = 'policy_name';

-- single-disk shorthand:
CREATE TABLE test (a Int32, b String)
ENGINE = MergeTree() ORDER BY a
SETTINGS disk = 's3';
```

Server-wide default for all MergeTree tables:

```xml
<clickhouse>
    <merge_tree>
        <storage_policy>s3</storage_policy>
    </merge_tree>
</clickhouse>
```

## 3. TTL tiering and manual moves

```sql
-- table-level TTL tiering (hot -> cold):
TTL date_column + INTERVAL 1 MONTH TO DISK 'cold_storage'

-- manual movement:
ALTER TABLE table_name MOVE PART|PARTITION partition_expr TO VOLUME|DISK 'disk_name';
```

Related SYSTEM statements: `SYSTEM STOP|START MOVES [db.table]`,
`SYSTEM STOP|START TTL MERGES [db.table]`. Part-move history: `system.part_log` with
`event_type = 'MovePart'`.

## 4. Disk types

Documented `type` values: `s3` (local metadata), `s3_plain` (write-once, no local metadata —
disables merges and insertions; for read-only backups, v22.10+), `s3_plain_rewritable` (metadata
in object storage; merges and inserts without local metadata, for non-replicated MergeTree,
v24.4+), `azure_blob_storage`, `encrypted` (wrapper), `cache` (LRU cache over remote disks,
v22.8+), `web` (read-only HTTP), `local`, `hdfs` (documented as unsupported — "HDFS may not work
in corner cases"), `object_storage` (unified form, v24.1+).

### S3

Required: `endpoint` (bucket + root path), `access_key_id`, `secret_access_key` (or
`use_environment_credentials`). Optional: `region`, `support_batch_delete` (set `false` for GCS),
`connect_timeout_ms` (default 10000), `request_timeout_ms` (default 5000), `retry_attempts`
(default 10), `s3_max_put_rps`/`s3_max_get_rps`, `server_side_encryption_kms_key_id`.

```xml
<clickhouse>
    <storage_configuration>
        <disks>
            <s3>
                <type>s3</type>
                <endpoint>https://s3.eu-west-1.amazonaws.com/bucket/data/</endpoint>
                <use_environment_credentials>1</use_environment_credentials>
            </s3>
        </disks>
        <policies>
            <s3>
                <volumes>
                    <main>
                        <disk>s3</disk>
                    </main>
                </volumes>
            </s3>
        </policies>
    </storage_configuration>
</clickhouse>
```

Unified `object_storage` form (v24.1+):

```xml
<s3>
    <type>object_storage</type>
    <object_storage_type>s3</object_storage_type>
    <metadata_type>local</metadata_type>   <!-- plain for s3_plain semantics -->
    <endpoint>https://s3.eu-west-1.amazonaws.com/bucket/data/</endpoint>
    <use_environment_credentials>1</use_environment_credentials>
</s3>
```

### Azure Blob Storage

```xml
<blob_storage_disk>
    <type>azure_blob_storage</type>
    <storage_account_url>http://account.blob.core.windows.net</storage_account_url>
    <container_name>container</container_name>
    <account_name>account</account_name>
    <account_key>pass123</account_key>
    <metadata_path>/var/lib/clickhouse/disks/blob_storage_disk/</metadata_path>
    <cache_path>/var/lib/clickhouse/disks/blob_storage_disk/cache/</cache_path>
</blob_storage_disk>
```

Required: `storage_account_url`, `container_name`, and either `connection_string` or
`account_name` + `account_key` (Managed Identity also documented).

### Encrypted disk (wrapper)

```xml
<disk_s3_encrypted>
    <type>encrypted</type>
    <disk>disk_s3</disk>
    <algorithm>AES_128_CTR</algorithm>   <!-- default; also AES_192_CTR, AES_256_CTR -->
    <key_hex id="0">00112233445566778899aabbccddeeff</key_hex>
    <key_hex id="1">ffeeddccbbaa99887766554433221100</key_hex>
    <current_key_id>1</current_key_id>
</disk_s3_encrypted>
```

Parameters: `disk` (underlying), `path`, `key`/`key_hex`, `algorithm`, `current_key_id`.
For encryption-at-rest strategy, use the `clickhouse-expert:security-access` skill.

### Web disk (read-only HTTP)

```xml
<web>
    <type>web</type>
    <endpoint>http://nginx:80/test1/</endpoint>
</web>
```

Optional: `min_bytes_for_seek` (default 1 MB), `remote_fs_read_backoff_threashold`
(default 10000 s — documented spelling), `remote_fs_read_backoff_max_tries` (default 5).

## 5. Filesystem cache (`cache` disk over remote storage)

```xml
<cache>
    <type>cache</type>
    <disk>s3</disk>
    <path>/s3_cache/</path>
    <max_size>10Gi</max_size>
</cache>
```

| Parameter | Default | Purpose |
|---|---|---|
| `path` | required | Cache directory |
| `max_size` | required | Max cache size (`Ki`/`Mi`/`Gi` supported) |
| `cache_on_write_operations` | `false` | Write-through caching (Cloud enables by default) |
| `max_file_segment_size` | `8Mi` | Single cache file limit |
| `max_elements` | `10000000` | Max cached files |
| `enable_cache_hits_threshold` | `false` | Cache only after N reads |
| `cache_hits_threshold` | `0` | Required read count |
| `enable_bypass_cache_with_threshold` | `false` | Skip cache for large reads |
| `bypass_cache_threshold` | `256Mi` | Large-read threshold |

Query-level: `enable_filesystem_cache` (default true),
`enable_filesystem_cache_on_write_operations`, `enable_filesystem_cache_log`,
`max_query_cache_size`.

```sql
SHOW FILESYSTEM CACHES;
DESCRIBE FILESYSTEM CACHE 's3_cache';
SYSTEM CLEAR FILESYSTEM CACHE;
```

## 6. Dynamic (inline) disks

Disks can be declared in SQL without config files:

```sql
ATTACH TABLE uk_price_paid UUID 'cf712b4f-2ca8-435c-ac23-c4393efe52f7'
( price UInt32, date Date, postcode1 LowCardinality(String) /* ... */ )
ENGINE = MergeTree
ORDER BY (postcode1)
SETTINGS disk = disk(
    type=cache,
    max_size='1Gi',
    path='/var/lib/clickhouse/custom_disk_cache/',
    disk=disk(
        type=web,
        endpoint='https://raw.githubusercontent.com/ClickHouse/web-tables-demo/main/web/'
    )
);
```

`table_disk = true` + `refresh_parts_interval` let a non-replicated MergeTree table on object
storage pick up externally written parts (with replica-local metadata, external parts are NOT
detected — shared metadata or `table_disk=true` required). ReplicatedMergeTree does not use this.

## 7. Monitoring storage

- `system.disks` — definitions and usage (`free_space`, `unreserved_space`, `is_broken`).
- `system.storage_policies` — policy/volume configuration.
- `system.parts` — current part locations (`disk_name`, `path`).
- `system.part_log` — movements (`event_type = 'MovePart'`).
- `system.blob_storage_log` — object-storage operations (enable via `blob_storage_log` server
  section, supports `ttl`).
- Asynchronous metric `DiskAvailable_<name>` — available bytes per disk.

Sources: https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree ·
https://clickhouse.com/docs/concepts/features/configuration/server-config/storing-data ·
https://clickhouse.com/docs/operations/system-tables/disks ·
https://clickhouse.com/docs/operations/system-tables/storage_policies
