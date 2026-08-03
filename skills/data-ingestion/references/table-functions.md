# Table functions for ingest — full signatures and credential patterns

Contents:
1. s3 / s3Cluster
2. gcs / azureBlobStorage / hdfs
3. file / fileCluster
4. url
5. remote / remoteSecure, cluster / clusterAllReplicas
6. postgresql / mysql / mongodb / jdbc / odbc
7. input / format / values / null / view / numbers / generateRandom
8. S3 credentials and performance notes

General notes: table functions build tables in the `FROM` clause; also usable as `CREATE TABLE t AS table_function()` and `INSERT INTO FUNCTION ...`. Restriction: "You can't use table functions if the allow_ddl setting is disabled."

## 1. s3 / s3Cluster

```sql
s3(url [, NOSIGN | access_key_id, secret_access_key, [session_token]] [,format] [,structure]
   [,compression_method] [,headers] [,extra_credentials] [,partition_strategy]
   [,partition_columns_in_data_file])
s3(named_collection[, option=value [,..]])
```

Authentication: `NOSIGN` (public buckets); inline keys (+ optional session token); ClickHouse Cloud role-based `extra_credentials(role_arn = 'arn:...')` with optional `external_id`; named collections (`CREATE NAMED COLLECTION creds AS access_key_id = '***', secret_access_key = '***'`).

Wildcards (read-only): `*` (single level), `**` (recursive), `?`, `{abc,def}`, `{N..M}`. Archives: `'path/file.zip :: *.csv'` (ZIP/TAR/7Z; 7Z local-only). GCS URLs also accepted (`https://storage.googleapis.com/...`).

Parameters: `format`; `structure` `'col1 Type1, col2 Type2'`; `compression_method` auto-detected or gzip/brotli/xz/zstd; `headers(...)` e.g. `headers('x-amz-request-payer'='requester')`; `partition_strategy` = `wildcard` (uses `{_partition_id}` in the path) or `hive` (directory layout `prefix/key1=val1/key2=val2/.../snowflakeid.format`); `partition_columns_in_data_file` (hive only; whether partition columns are also written into data files).

Storage settings: `s3_truncate_on_insert` (default off — overwrite target file), `s3_create_new_file_on_insert` (default off — numeric-suffixed new files), `s3_skip_empty_files` (default on). Without one of the first two, re-inserting to an existing path fails ("inserts only support new files").

Virtual columns: `_path`, `_file`, `_size` (Nullable), `_time` (Nullable).

```sql
SELECT * FROM s3('https://bucket.s3.region.amazonaws.com/data.csv') LIMIT 5;

SELECT count(*) FROM s3('https://bucket.s3.amazonaws.com/prefix/{file1,file2,file3}.csv',
                        'CSV', 'col1 UInt32, col2 UInt32');

INSERT INTO FUNCTION s3('https://bucket.s3.amazonaws.com/output.csv.gz',
                        'CSV', 'name String, value UInt32', 'gzip') VALUES ('test', 1);

INSERT INTO FUNCTION s3(s3_conn, filename='data', format=Parquet, partition_strategy='hive')
PARTITION BY (year, country)
SELECT 2020 as year, 'France' as country, 42 as id;
```

`s3Cluster(cluster_name, url [,creds] [,format] [,structure] [,compression_method] [,headers] [,extra_credentials])` — initiator expands wildcards and hands files dynamically to worker nodes. Effective scaling requires files >= node count (file-level granularity). Named-collection extras: `filename`, `use_environment_credentials` (default on), `no_sign_request` (default off), `expiration_window_seconds` (120).

```sql
SELECT count(*) FROM s3Cluster('cluster_simple', creds, url='https://s3-object-url.csv',
    format='CSV', structure='name String, value UInt32');
```

## 2. gcs / azureBlobStorage / hdfs

```sql
gcs(url [, NOSIGN | hmac_key, hmac_secret] [,format] [,structure] [,compression_method] [,partition_strategy])
```
Uses the GCS XML API with HMAC keys. Partitioned write example (wildcard strategy) producing one file per partition value:

```sql
INSERT INTO TABLE FUNCTION gcs('http://bucket.amazonaws.com/my_bucket/file_{_partition_id}.csv',
    'CSV', 'a String, b UInt32, c UInt32', partition_strategy='wildcard')
PARTITION BY a VALUES ('x', 2, 3), ('y', 11, 12), ('z', 21, 22);
-- -> file_x.csv, file_y.csv, file_z.csv
```

```sql
azureBlobStorage(connection_string, container_name, blobpath [, format, compression, partition_strategy, structure])
azureBlobStorage(storage_account_url, container_name, blobpath, account_name, account_key [, ...])
```
Named-collection keys differ: `container` (not container_name), `blob_path` (not blobpath); auth via connection strings, account key, SAS tokens, or Azure AD (`client_id` + `tenant_id`). **Not supported in ClickHouse Cloud.**

```sql
hdfs(URI, format, structure)
```
Globs like s3; Hive-style paths queryable with `use_hive_partitioning=1`; settings `hdfs_truncate_on_insert`, `hdfs_create_new_file_on_insert`, `hdfs_skip_empty_files`. **Not supported in ClickHouse Cloud.**

## 3. file / fileCluster

```sql
file([path_to_archive ::] path [,format] [,structure] [,compression])
```

- `path` relative to `user_files_path`; globs `*`, `?`, `{str1,str2}`, `{N..M}`, `**`; a bare directory implies `*`; SELECT also accepts an `Array(String)` of paths.
- `compression`: gz, br, xz, zst, lz4, bz2. Omitting `structure` triggers schema inference.
- Virtual columns `_path`/`_file` (LowCardinality(String)), `_size`, `_time`. Hive partition paths (`/name=value/`) become virtual columns with `use_hive_partitioning=1`.
- Settings: `engine_file_truncate_on_insert`, `engine_file_skip_empty_files`, `engine_file_empty_if_not_exists` (all default off), `storage_file_read_method` (`pread` server / `mmap` local).

```sql
INSERT INTO TABLE FUNCTION
file('test_{_partition_id}.tsv', 'TSV', 'column1 UInt32, column2 UInt32, column3 UInt32')
PARTITION BY column3
VALUES (1, 2, 3), (3, 2, 1), (1, 3, 2);
-- -> test_1.tsv, test_2.tsv, test_3.tsv

SELECT count(*) FROM file('big_dir/file{0..9}{0..9}{0..9}', 'CSV', 'name String, value UInt32');
```

`fileCluster(cluster_name, path[, format, structure, compression_method])` — correct only if the matching file set and contents are identical on all nodes.

## 4. url

```sql
url(URL [,format] [,structure] [,headers])
```

HTTP/HTTPS use GET for reads, POST for writes; `file://`/`s3://`/`az://`/`hdfs://` schemes dispatch to the matching function. Virtual columns include `_headers` (Map of HTTP response headers). Settings: `engine_url_skip_empty_files`, `enable_url_encoding`, `url_base`, `use_hive_partitioning`.

```sql
SELECT * FROM url('http://127.0.0.1:12345/', CSV, 'column1 String, column2 UInt32',
                  headers('Accept'='text/csv; charset=utf-8')) LIMIT 3;
```

## 5. remote / remoteSecure, cluster / clusterAllReplicas

```sql
remote(addresses_expr, [db, table, user [, password], sharding_key])
remote(addresses_expr, [db.table, user [, password], sharding_key])
remoteSecure(...)                    -- same forms
remote(named_collection[, option=value [,..]])
```

- Default ports: 9000 (`remote`), 9440 (`remoteSecure`); default user `default`, empty password.
- Address globbing: `{a,b,c}`, `{N..M}`, `{0n..0m}` zero-padded, `{a|b}` replicas; bounded by `table_function_remote_max_addresses`.
- These functions "re-establish the connection for each request" — use for one-time migrations, ad-hoc debugging, infrequent distributed requests; prefer Distributed tables for volume. INSERT works only into actual tables, not table functions on the remote side.

`cluster(['cluster_name', db.table, sharding_key])` queries one replica per shard; `clusterAllReplicas(...)` queries all replicas. Connection params come from `<remote_servers>`. Same per-request-connection caveat.

## 6. postgresql / mysql / mongodb / jdbc / odbc

```sql
postgresql({host:port, database, table, user, password[, schema, on_conflict]} | named_collection[, option=value])
```
- `table` may be a table name or a SELECT query. Pushdown: `=`, `!=`, `>`, `>=`, `<`, `<=`, `IN` run on PostgreSQL; joins/aggregations/sort/LIMIT run in ClickHouse afterwards.
- INSERT needs disambiguation: `INSERT INTO TABLE FUNCTION postgresql(...) (cols) VALUES (...)`.
- Replicas: `postgres{1|2|3}:5432`. Arrays: ClickHouse requires the same dimension count in all rows.

```sql
CREATE NAMED COLLECTION mypg AS
    host = 'localhost', port = 5432, database = 'test',
    user = 'postgresql_user', password = 'password';
SELECT * FROM postgresql(mypg, table='test');
```

```sql
mysql({host:port, database, table, user, password[, replace_query, on_duplicate_clause] | named_collection[, ...]})
```
- `replace_query = 1` turns INSERT into `REPLACE INTO`; `on_duplicate_clause` (e.g. `'UPDATE c2 = c2 + 1'`) appends `ON DUPLICATE KEY ...` and requires `replace_query = 0`.
- MySQL-syntax passthrough: `mysql('host:3306', 'test', query('SELECT a, b FROM t1'), 'user', 'pass')` — bare `(SELECT ...)` is parsed by ClickHouse, so use `query()` for MySQL-specific SQL.
- `enable_compression` (default false); pushdown of simple comparisons; replicas `mysql{1|2|3}:3306`; type mapping via `mysql_datatypes_support_level`.

```sql
mongodb(host:port, database, collection, user, password, structure[, options[, oid_columns]])
mongodb(uri, collection, structure[, oid_columns])
```
`oid_columns` — columns treated as ObjectId in WHERE (default `_id`). Atlas options: `'connectTimeoutMS=10000&ssl=true&authSource=admin'`.

`jdbc(datasource, [external_database,] external_table)` — requires the external clickhouse-jdbc-bridge daemon; the docs flag it as experimental/no longer supported — prefer built-in alternatives. `odbc(datasource, external_database, external_table)` — runs through clickhouse-odbc-bridge (driver crashes isolated from the server); NULLs from the external table become base-type defaults (MySQL `INT NULL` -> `0`).

## 7. Utility functions for ingest and testing

```sql
-- input(): transform incoming data during INSERT; FORMAT clause goes at the END
INSERT INTO target SELECT lower(col1), col3 * col3
FROM input('col1 String, col2 Date, col3 Int32')
FORMAT CSV
```
Only valid inside `INSERT SELECT`, once per query; no temporary table is created.

```sql
-- format(): parse an inline string of formatted data
SELECT * FROM format(JSONEachRow, 'a String, b UInt32', '{"a": "Hello", "b": 111}');

-- values / VALUES
SELECT * FROM VALUES('person String, place String', ('Noah', 'Paris'), ('Emma', 'Tokyo'));
-- from 26.3+, standard SQL VALUES:
SELECT * FROM (VALUES (1, 'a'), (2, 'b')) AS t(id, val);

-- null(): benchmark insert pipelines without persisting
INSERT INTO function null('x UInt64') SELECT * FROM numbers_mt(1000000000);

-- view(): wrap a subquery for remote()/cluster()
SELECT * FROM remote('127.0.0.1', view(SELECT a, b, c FROM table_name));

-- numbers / generateRandom for test data
SELECT toDate('2010-01-01') + number AS d FROM numbers(365);
INSERT INTO random SELECT * FROM generateRandom() LIMIT 2;
SELECT * FROM generateRandom('a Array(Int8), d Decimal32(4)', 1, 10, 2) LIMIT 3;
```

`numbers(N)`, `numbers(N, M)`, `numbers(N, M, S)`; prefer bounded forms over unbounded `numbers()`; `numbers_mt` for parallel (unordered) generation. `generateRandom(['schema', [random_seed [, max_string_length(10) [, max_array_length(10)]]]])`.

## 8. S3 credentials and performance notes

Config-file endpoint credentials (`config.xml` / `conf.d/s3.xml`):

```xml
<clickhouse>
    <s3>
        <endpoint-name>
            <endpoint>https://bucket.s3.amazonaws.com/</endpoint>
            <access_key_id>key</access_key_id>
            <secret_access_key>secret</secret_access_key>
            <use_environment_credentials>true</use_environment_credentials>
        </endpoint-name>
    </s3>
</clickhouse>
```

Environment credential priority: (1) `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` env vars, (2) `$HOME/.aws`, (3) IAM AssumeRole temp credentials, (4) ECS container credentials, (5) EC2 instance metadata.

Read tuning: `max_threads` scales ~linearly with cores; `max_download_threads`; `max_download_buffer_size` default 10 MiB (raise to ~50 MB for large files); `remote_filesystem_read_method = 'read'` for synchronous access in low-thread scenarios (default `threadpool`). Write side: ~100 concurrent file-writing threads by default; `max_insert_delayed_streams_for_parallel_write` default 1000 (~1MB per buffered file). Keep buckets in the same region as ClickHouse ("can dramatically improve throughput"). Native and Parquet read fastest from S3; skip extra compression for them.

Sources: https://clickhouse.com/docs/sql-reference/table-functions , https://clickhouse.com/docs/sql-reference/table-functions/s3 , https://clickhouse.com/docs/sql-reference/table-functions/s3Cluster , https://clickhouse.com/docs/sql-reference/table-functions/gcs , https://clickhouse.com/docs/sql-reference/table-functions/azureBlobStorage , https://clickhouse.com/docs/sql-reference/table-functions/hdfs , https://clickhouse.com/docs/sql-reference/table-functions/file , https://clickhouse.com/docs/sql-reference/table-functions/url , https://clickhouse.com/docs/sql-reference/table-functions/remote , https://clickhouse.com/docs/sql-reference/table-functions/cluster , https://clickhouse.com/docs/sql-reference/table-functions/postgresql , https://clickhouse.com/docs/sql-reference/table-functions/mysql , https://clickhouse.com/docs/sql-reference/table-functions/mongodb , https://clickhouse.com/docs/sql-reference/table-functions/input , https://clickhouse.com/docs/sql-reference/table-functions/format , https://clickhouse.com/docs/sql-reference/table-functions/null , https://clickhouse.com/docs/integrations/s3/performance
