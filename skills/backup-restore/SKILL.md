---
name: backup-restore
description: ClickHouse BACKUP and RESTORE - full command grammar (TABLE/DATABASE/DICTIONARY/VIEW/ALL, EXCEPT, PARTITIONS), destinations (Disk, File, S3, AzureBlobStorage) with allowed_disk/allowed_path server config, incremental backups via base_backup, ASYNC execution, restore options (allow_non_empty_tables, structure_only, storage_policy), monitoring via system.backups and system.backup_log, and alternative approaches (ALTER TABLE FREEZE snapshots, filesystem snapshots, clickhouse-backup). Use when backing up or restoring tables/databases, configuring backup destinations, doing incremental or partition-level backups, or verifying backup status.
---

# ClickHouse Backup and Restore

This skill covers the native `BACKUP`/`RESTORE` commands end to end: destination
configuration, full/incremental/partition-level backups, restore options, monitoring,
what is and is not included in backups, and documented alternatives (FREEZE-based
snapshots, source duplication, filesystem snapshots). Replication protects against
hardware failure, not against human error — backups do.

## Decision guide

| Need | Approach |
|---|---|
| Regular full/incremental backups of tables or databases | `BACKUP ... TO Disk/S3/AzureBlobStorage` (native) |
| Point restore of one table, possibly renamed | `RESTORE TABLE db.t AS db.t_renamed FROM ...` |
| Only specific partitions | `BACKUP TABLE ... PARTITIONS '1', '4' TO ...` |
| Schema only, no data | `SETTINGS structure_only = 1` |
| Cheap local snapshot via hardlinks | `ALTER TABLE ... FREEZE [PARTITION ...]` (no extra disk space for old data initially) |
| Data arrives via Kafka-like queues | Duplicate the stream to cold storage with an extra subscriber set |
| Filesystem supports snapshots (e.g. ZFS) | Snapshot-enabled replicas excluded from Distributed tables |
| Automated partition-based backups | Third-party `clickhouse-backup` tool |

## Destination configuration (required first)

A backup destination must be whitelisted in server config. Local disk:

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

Concurrency control (defaults are both `true`):

```xml
<clickhouse>
    <backups>
        <allow_concurrent_backups>false</allow_concurrent_backups>
        <allow_concurrent_restores>false</allow_concurrent_restores>
    </backups>
</clickhouse>
```

## Command grammar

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

## Core patterns

Basic backup and restore:

```sql
BACKUP TABLE test_db.test_table TO Disk('backups', '1.zip')
RESTORE TABLE test_db.test_table FROM Disk('backups', '1.zip')
```

Restore under a new name / into a non-empty table:

```sql
RESTORE TABLE test_db.test_table AS test_db.test_table_renamed FROM Disk('backups', '1.zip')

RESTORE TABLE test_db.test_table FROM Disk('backups', '1.zip')
SETTINGS allow_non_empty_tables=true      -- default 0; can duplicate data
```

Incremental backup (delta from a base backup):

```sql
BACKUP TABLE test_db.test_table TO Disk('backups', 'd.zip')
BACKUP TABLE test_db.test_table TO Disk('backups', 'incremental-a.zip')
SETTINGS base_backup = Disk('backups', 'd.zip')
```

Restoring an incremental backup: "when an incremental backup is restored, the base
backup is also included. Specify only the **incremental backup** when restoring."

Partition-level:

```sql
BACKUP TABLE test_db.partitioned PARTITIONS '1', '4'
TO Disk('backups', 'partitioned.zip')
RESTORE TABLE test_db.partitioned PARTITIONS '1', '4'
FROM Disk('backups', 'partitioned.zip')
SETTINGS allow_non_empty_tables=true
```

Archive formats, compression, password (password works for ZIP archives only):

```sql
BACKUP TABLE test_db.test_table TO Disk('backups', '1.tar')
BACKUP TABLE test_db.test_table TO Disk('backups', '1.tar.gz')

BACKUP TABLE test_db.test_table TO Disk('backups', 'filename.zip')
SETTINGS compression_method='lzma', compression_level=3

BACKUP TABLE test_db.test_table TO Disk('backups', 'password-protected.zip')
SETTINGS password='qwerty'
RESTORE TABLE test_db.test_table FROM Disk('backups', 'password-protected.zip')
SETTINGS password='qwerty'
```

S3 destination:

```sql
BACKUP TABLE data TO S3('https://backup-ch-docs.s3.us-east-1.amazonaws.com/backups/', '<Access key ID>', '<Secret access key>')
-- incremental: SETTINGS base_backup = S3(...)
```

Azure Blob Storage destination:

```sql
BACKUP TABLE data TO AzureBlobStorage('DefaultEndpointsProtocol=http;
AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;
BlobEndpoint=http://azurite1:10000/devstoreaccount1/;',
'testcontainer', 'data_backup');
```

## Async execution and monitoring

Append `ASYNC` to run in the background, then poll:

```sql
SELECT * FROM system.backups WHERE id='<uuid>'
```

`system.backup_log` records every operation from initiation through completion. Status
enum includes `'CREATING_BACKUP' = 0, 'BACKUP_CREATED' = 1, 'BACKUP_FAILED' = 2`,
`'RESTORING' = 3, 'RESTORED' = 4, 'RESTORE_FAILED' = 5`, plus cancellation states. A
single backup id produces two log entries: first `CREATING_BACKUP`, then
`BACKUP_CREATED` with populated size metrics (`num_files`, `total_size`,
`compressed_size`, ...).

## What is / is not backed up

- Regular tables, dictionaries, databases, views, temporary tables — per the grammar.
- Log tables (`query_log`, `part_log`) are backed up normally if historical analysis
  is needed.
- **Access entities** (users, roles, quotas) are exported to `accessXX.txt` files
  containing equivalent SQL statements — but **only for SQL-driven access control**;
  `users.xml`-defined entities are NOT backed up.
- "System tables from configuration files cannot be backed up/restored."

## Common pitfalls

- When restoring an incremental backup, point RESTORE at the **incremental** backup
  only — the base backup content is included automatically.
- `allow_non_empty_tables=true` inserts into existing non-empty tables and **can
  duplicate data**. Default is `0` (RESTORE into a non-empty table fails).
- `password` protection applies to ZIP archives (`.zip`, `.zipx`) only.
- Reusing an explicit `id` setting for two operations throws an exception (default is
  a random UUID).
- `storage_policy` is a RESTORE-only setting and applies to MergeTree-family tables
  only.
- The destination must match `allowed_disk`/`allowed_path` in server config or the
  backup fails.
- Untested backups are unreliable: "If you backed something up and never tried to
  restore it, chances are that the restore won't work properly when you actually need
  it." Practice restores regularly on spare clusters.
- `ON CLUSTER` exists in the grammar, but detailed replicated-table restore semantics
  (e.g. per-replica behavior) are not confirmed in the docs excerpts this skill is
  based on — test on a staging cluster and verify with `system.backup_log`.

Running BACKUP/RESTORE requires the `BACKUP` privilege — see the
`clickhouse-expert:security-access` skill. For `ALTER TABLE FREEZE/ATTACH PARTITION`
mechanics and partition lifecycle (DROP PARTITION, TTL, mutations), see the
`clickhouse-expert:data-management` skill.

## When to read the references

Read `references/backup-syntax-settings.md` for the complete settings list (all 32
documented BACKUP/RESTORE settings), S3/Azure parameter details, system.backup_log
column reference, and the FREEZE/UNFREEZE alternative backup workflow.

## Sources

- https://clickhouse.com/docs/operations/backup
- https://clickhouse.com/docs/concepts/features/backup-restore/overview
- https://clickhouse.com/docs/concepts/features/backup-restore/local-disk
- https://clickhouse.com/docs/concepts/features/backup-restore/s3-endpoint
- https://clickhouse.com/docs/concepts/features/backup-restore/azure-blob-storage
- https://clickhouse.com/docs/concepts/features/backup-restore/alternative-methods
- https://clickhouse.com/docs/operations/system-tables/backup_log
- https://clickhouse.com/docs/sql-reference/statements/alter/partition
