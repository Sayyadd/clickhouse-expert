# BACKUP/RESTORE: Full Grammar, Settings, Destinations, Monitoring, Alternatives

## Contents

1. [Full grammar](#1-full-grammar)
2. [Destination configuration](#2-destination-configuration)
3. [Complete settings list](#3-complete-settings-list)
4. [S3 destination](#4-s3-destination)
5. [Azure Blob Storage destination](#5-azure-blob-storage-destination)
6. [Monitoring: system.backups and system.backup_log](#6-monitoring-systembackups-and-systembackup_log)
7. [What is / is not backed up](#7-what-is--is-not-backed-up)
8. [Alternative backup approaches](#8-alternative-backup-approaches)
9. [FREEZE / UNFREEZE workflow](#9-freeze--unfreeze-workflow)

---

## 1. Full grammar

```sql
BACKUP | RESTORE
[TABLE [db.]table_name [AS [db.]table_name_in_backup] |
DICTIONARY [db.]dictionary_name [AS [db.]name_in_backup] |
DATABASE database_name [AS database_name_in_backup] |
TEMPORARY TABLE table_name [AS table_name_in_backup] |
VIEW view_name [AS view_name_in_backup] |
[EXCEPT TABLES ...] |
ALL [EXCEPT {TABLES|DATABASES}...]]
[PARTITION[S] partition_expr [...]]
[ON CLUSTER 'cluster_name']
TO|FROM
[File('<path>/<filename>') |
Disk('<disk_name>', '<path>/') |
S3('<S3 endpoint>/<path>', '<Access key ID>', '<Secret access key>') |
AzureBlobStorage(...)]
[SETTINGS ...]
[ASYNC]
```

Characteristics:

| Dimension | Options |
|---|---|
| Type | Full (complete copy) or incremental (delta from `base_backup`) |
| Execution | Synchronous (blocking) or `ASYNC` (background) |
| Concurrency | Multiple operations allowed by default; `allow_concurrent_backups` / `allow_concurrent_restores` server settings |
| Compression | `compression_method` / `compression_level` |
| Protection | `password` — ZIP archives only |

Partition form: `BACKUP TABLE db.table PARTITION partition_expr TO Disk('name', 'path/')`
or `PARTITIONS '1', '4'`.

Note: `ALL [EXCEPT ...]` appears in the grammar; the docs excerpts provide no worked
`BACKUP ALL` example — validate the exact EXCEPT clause on your version before relying
on it.

---

## 2. Destination configuration

Local disk destination must be declared and whitelisted:

```xml
<clickhouse>
    <storage_configuration>
        <disks>
            <backups>
                <type>local</type>
                <path>/backups/</path>
            </backups>
        </disks>
    </storage_configuration>
    <backups>
        <allowed_disk>backups</allowed_disk>
        <allowed_path>/backups/</allowed_path>
    </backups>
</clickhouse>
```

Concurrency (defaults `true`/`true`):

```xml
<clickhouse>
    <backups>
        <allow_concurrent_backups>false</allow_concurrent_backups>
        <allow_concurrent_restores>false</allow_concurrent_restores>
    </backups>
</clickhouse>
```

---

## 3. Complete settings list

Generic settings (`SETTINGS ...` on the BACKUP/RESTORE statement or server-side):

| Setting | Documented purpose | Default |
|---|---|---|
| `id` | Unique identifier for the operation; duplicate IDs throw exceptions | Random UUID |
| `compression_method` | Compression algorithm for backups | — |
| `compression_level` | Compression intensity | — |
| `password` | Archive protection; **ZIP archives only** (`.zip`, `.zipx`) | — |
| `base_backup` | Destination of a prior backup for incremental operations, e.g. `Disk('backups', '1.zip')` | — |
| `use_same_password_for_base_backup` | Whether the base backup inherits the query's password | — |
| `structure_only` | Backs up / restores only CREATE statements, no data | — |
| `storage_policy` | Storage policy for restored tables; **RESTORE only**, MergeTree family only | — |
| `allow_non_empty_tables` | Permit `RESTORE TABLE` inserting into non-empty tables; enabling can duplicate data | `0` |
| `backup_restore_keeper_max_retries` | Max retries for Keeper operations | `1000` |
| `backup_restore_keeper_retry_initial_backoff_ms` | Initial Keeper retry backoff | — |
| `backup_restore_keeper_retry_max_backoff_ms` | Max Keeper retry backoff | — |
| `backup_restore_failure_after_host_disconnected_for_seconds` | Failure threshold after host disconnect | — |
| `backup_restore_keeper_max_retries_while_initializing` | Keeper retries during initialization | — |
| `backup_restore_keeper_max_retries_while_handling_error` | Keeper retries during error handling | — |
| `backup_restore_finish_timeout_after_error_sec` | Finish timeout after error | — |
| `backup_restore_keeper_value_max_size` | Max Keeper value size | — |
| `backup_restore_batch_size_for_keeper_multi` | Batch size for Keeper multi ops | — |
| `backup_restore_batch_size_for_keeper_multiread` | Batch size for Keeper multiread | — |
| `backup_restore_keeper_fault_injection_probability` | Fault injection (testing) | — |
| `backup_restore_keeper_fault_injection_seed` | Fault injection seed | — |
| `backup_restore_s3_retry_attempts` | S3 retry attempts | — |
| `max_backup_bandwidth` | Max read speed per backup, bytes/second (`0` = unlimited) | — |
| `max_backups_io_thread_pool_size` | Max threads for S3 backup operations | `1000` |
| `max_backups_io_thread_pool_free_size` | Free threads kept in the backup IO pool | — |
| `backups_io_thread_pool_queue_size` | Backup IO pool queue size | — |
| `backup_threads` | Max threads executing BACKUP requests | — |
| `max_backup_bandwidth_for_server` | Global read speed limit across all backups | — |
| `shutdown_wait_backups_and_restores` | Wait for backups/restores on shutdown | — |

S3-specific: `use_same_s3_credentials_for_base_backup`, `s3_storage_class`.
Azure-specific: `azure_attempt_to_create_container`.

Where a default is shown as `—`, it was not documented in the sources this skill is
based on; verify with
`SELECT value, description FROM system.settings WHERE name = '<setting>'` (session
settings) or `system.server_settings` for server-level ones.

---

## 4. S3 destination

```sql
BACKUP | RESTORE
[TABLE|DICTIONARY|DATABASE|VIEW...]
TO|FROM S3('<S3 endpoint>/<path>', '<Access key ID>', '<Secret access key>', '<extra_credentials>')
[SETTINGS ...]
[ASYNC]
```

Required: S3 endpoint (e.g.
`https://backup-ch-docs.s3.us-east-1.amazonaws.com/backups/`), access key ID, secret
access key.

Documented incremental workflow:
1. Create base backup: `BACKUP TABLE t TO S3(...)`.
2. Add data.
3. Create incremental backup: `BACKUP TABLE t TO S3(<new path>) SETTINGS base_backup = S3(<base path>, ...)`.
4. Restore **from the incremental backup only** — "when an incremental backup is
   restored, the base backup is also included."
5. Verify.

Related settings: `use_same_s3_credentials_for_base_backup`, `s3_storage_class`,
`backup_restore_s3_retry_attempts`, `max_backups_io_thread_pool_size`.

To keep S3 credentials out of the query text, named collections hide credentials from
non-admin users and prevent exposure in query logs — see the
`clickhouse-expert:security-access` skill.

---

## 5. Azure Blob Storage destination

```sql
BACKUP | RESTORE
[TABLE | DICTIONARY | DATABASE | TEMPORARY TABLE | VIEW]
[ON CLUSTER 'cluster_name']
TO|FROM AzureBlobStorage('<connection string>/<url>', '<container>',
'<path>', '<account name>', '<account key>')
[SETTINGS ...]
[ASYNC]
```

Required parameters: connection string or URL; container name; path within the
container; account name and account key (for URL-based connections).

```sql
BACKUP TABLE data TO AzureBlobStorage('DefaultEndpointsProtocol=http;
AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;
BlobEndpoint=http://azurite1:10000/devstoreaccount1/;',
'testcontainer', 'data_backup');
```

```sql
RESTORE TABLE data AS data_restored FROM AzureBlobStorage(
'DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;
AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;
BlobEndpoint=http://azurite1:10000/devstoreaccount1/;',
'testcontainer', 'data_backup');
```

Setting: `azure_attempt_to_create_container`.

---

## 6. Monitoring: system.backups and system.backup_log

Poll a running (typically ASYNC) operation:

```sql
SELECT * FROM system.backups WHERE id='<uuid>'
```

`system.backup_log` records operations from initiation through completion. Columns:

| Group | Columns |
|---|---|
| Operation tracking | `id`, `hostname`, `query_id` |
| Timing | `event_date`, `event_time`, `event_time_microseconds`, `start_time`, `end_time` |
| Storage | `name` (backup location), `base_backup_name` (for incrementals) |
| Status / errors | `status` (enum), `error` |
| Size metrics | `num_files`, `total_size`, `num_entries`, `uncompressed_size`, `compressed_size` |
| Restore metrics | `files_read`, `bytes_read` |
| Configuration | `settings`, `engine_settings` |

Status enum: `'CREATING_BACKUP' = 0, 'BACKUP_CREATED' = 1, 'BACKUP_FAILED' = 2`,
`'RESTORING' = 3, 'RESTORED' = 4, 'RESTORE_FAILED' = 5`, plus cancellation states.

A single backup id generates two log entries: first `CREATING_BACKUP` (initial state),
then `BACKUP_CREATED` with populated metrics. Alert on `BACKUP_FAILED` /
`RESTORE_FAILED` rows and inspect `error`.

---

## 7. What is / is not backed up

- Tables, dictionaries, databases, views, temporary tables — per the grammar.
- Log tables (`query_log`, `part_log`) are backed up normally if historic analysis is
  needed.
- **Access management entities** (users, roles, quotas) are exported to `accessXX.txt`
  files containing equivalent SQL statements. This **only works with SQL-driven access
  control** — entities defined in `users.xml` are not included.
- "System tables from configuration files cannot be backed up/restored."
- Related guardrail from the same docs: "By default, tables larger than 50 GB cannot
  be dropped without explicit configuration" — relevant when rehearsing
  restore-and-replace workflows.

Best practice (verbatim): "If you backed something up and never tried to restore it,
chances are that the restore won't work properly when you actually need it." Practice
restores regularly on spare clusters. Backups protect against human errors that
replication alone cannot prevent.

---

## 8. Alternative backup approaches

1. **Duplicating source data** — when data arrives via persistent queues (Apache
   Kafka), configure an additional set of subscribers reading the same stream and store
   it separately in cold storage or object stores.
2. **Filesystem snapshots** — snapshot-capable filesystems (e.g. **ZFS**): establish
   replicas on snapshot-enabled filesystems and exclude them from Distributed query
   tables to prevent modification.
3. **Partition manipulations** — `ALTER TABLE ... FREEZE PARTITION ...` creates local
   partition copies via hardlinks (no extra disk space for old data initially); copy
   the results to remote storage for durability. Restore with
   `ALTER TABLE ... ATTACH PARTITION ...`.
4. **clickhouse-backup** — third-party tool automating partition-based backup
   procedures.

---

## 9. FREEZE / UNFREEZE workflow

```sql
ALTER TABLE table_name [ON CLUSTER cluster] FREEZE [PARTITION partition_expr] [WITH NAME 'backup_name']
```

Creates a local backup of the specified partition (or the whole table without
`PARTITION`). Hardlinks to the table data are placed in
`/var/lib/clickhouse/shadow/N/...`.

Restoration:
1. Create the table if missing (use the backup's `.sql` file, replacing `ATTACH` with
   `CREATE`).
2. Copy data from the backup's `data/database/table/` into
   `/var/lib/clickhouse/data/database/table/detached/`.
3. Run `ALTER TABLE t ATTACH PARTITION` queries.

Cleanup of frozen copies:

```sql
ALTER TABLE table_name [ON CLUSTER cluster] UNFREEZE [PARTITION 'part_expr'] WITH NAME 'backup_name'
```

Fetching a partition from another replica (replicated tables only; lands in
`detached/`):

```sql
ALTER TABLE table_name [ON CLUSTER cluster] FETCH PARTITION|PART partition_expr FROM 'path-in-zookeeper'
```

Partition expression forms accepted by these commands: a value from `system.parts`
(`PARTITION 201901`), `PARTITION ALL`, a tuple matching the partition key
(`PARTITION tuple(toYYYYMM(...))`), `PARTITION ID '201901'`, or `PART '201901_1_1_0'`.

For the full partition-manipulation reference (DETACH/DROP/ATTACH/MOVE/REPLACE,
TTL-based expiry, mutations), use the `clickhouse-expert:data-management` skill.
