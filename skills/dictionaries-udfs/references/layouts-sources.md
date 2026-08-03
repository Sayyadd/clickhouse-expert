# Dictionary layouts and sources — full parameter reference

Contents:
1. flat
2. hashed / sparse_hashed / complex_key_hashed / complex_key_sparse_hashed
3. hashed_array / complex_key_hashed_array
4. range_hashed / complex_key_range_hashed (with lookup-strategy examples)
5. cache / complex_key_cache
6. ssd_cache / complex_key_ssd_cache
7. direct / complex_key_direct
8. ip_trie
9. polygon
10. regexp_tree
11. hierarchical dictionaries
12. Sources: ClickHouse, MySQL, PostgreSQL, HTTP, local file, executable, executable pool, MongoDB, Redis

Layout families: numeric `UInt64`-key layouts vs `complex_key_*` layouts for composite/arbitrary-type keys. Best raw performance: `flat`, `hashed`, `complex_key_hashed`.

## 1. flat

Flat arrays indexed by key — fastest layout. Keys must be UInt64 and < `max_array_size` (exception at load otherwise); memory scales with the largest key. All sources supported; full reload on update.

| Parameter | Default |
|---|---|
| `initial_array_size` | `1024` |
| `max_array_size` | `500000` |

```sql
LAYOUT(FLAT(INITIAL_ARRAY_SIZE 50000 MAX_ARRAY_SIZE 5000000))
```

## 2. hashed family

`hashed`: entire dictionary in a hash table; any number of UInt64 keys; all sources; full reload on update. `sparse_hashed`: "uses less memory in favor more CPU usage". `complex_key_hashed` / `complex_key_sparse_hashed`: same, composite keys.

Shared parameters (all four):

| Parameter | Default | Meaning |
|---|---|---|
| `shards` | `1` | >1 enables parallel data loading |
| `shard_load_queue_backlog` | `10000` | Parallel-load queue backlog (blocks) |
| `max_load_factor` | `0.5` (range 0.5-0.99) | Hash-table load factor: memory vs read performance |

```sql
LAYOUT(HASHED([SHARDS 1] [SHARD_LOAD_QUEUE_BACKLOG 10000] [MAX_LOAD_FACTOR 0.5]))
LAYOUT(SPARSE_HASHED(...))
LAYOUT(COMPLEX_KEY_HASHED(...))
LAYOUT(COMPLEX_KEY_SPARSE_HASHED(...))
```

## 3. hashed_array family

Each attribute stored in an array; the hash table maps key -> array index. Memory-efficient with many attributes; "can accommodate tens of millions of keys in practice". UInt64 keys; all sources; full reload on update. Parameter: `SHARDS` (default 1).

```sql
LAYOUT(HASHED_ARRAY([SHARDS 1]))
LAYOUT(COMPLEX_KEY_HASHED_ARRAY([SHARDS 1]))
```

## 4. range_hashed / complex_key_range_hashed

Hash table + ordered ranges; lookups take key AND a point value: `dictGet('dict', 'attr', id, date)`. Define `RANGE(MIN col MAX col)`; range columns can be Date/DateTime/UInt64/Int32/other numerics (values must fit Int64).

```sql
CREATE DICTIONARY discounts_dict (
    advertiser_id UInt64,
    discount_start_date Date,
    discount_end_date Nullable(Date),
    amount Float64
)
PRIMARY KEY advertiser_id
SOURCE(CLICKHOUSE(TABLE 'discounts'))
LIFETIME(MIN 600 MAX 900)
LAYOUT(RANGE_HASHED(RANGE_LOOKUP_STRATEGY 'max'))
RANGE(MIN discount_start_date MAX discount_end_date);

SELECT dictGet('discounts_dict', 'amount', 1, '2022-10-20'::Date);
```

`range_lookup_strategy` with overlapping ranges:
- `'min'` (default): matching range with minimal `range_min`; ties broken by minimal `range_max`; further ties -> random.
- `'max'`: maximal `range_min`, then maximal `range_max`, then random.

Open ranges: `range_max = NULL` means open (NULL = max possible value); use `1970-01-01` / `0` for an open `range_min`. Missing id or no matching range -> attribute type default.

Worked contrast (data: advertiser 2 has ranges 01-01..01-15 amount 0.3 and 01-04..01-10 amount 0.4):

```sql
-- strategy 'max': dictGet(..., 2, toDate('2015-01-06')) -> 0.4  (larger range_min wins)
-- strategy 'min': dictGet(..., 2, toDate('2015-01-06')) -> 0.3  (smaller range_min wins)
```

Composite variant:

```sql
CREATE DICTIONARY range_dictionary
(
  CountryID UInt64, CountryKey String, StartDate Date, EndDate Date,
  Tax Float64 DEFAULT 0.2
)
PRIMARY KEY CountryID, CountryKey
SOURCE(CLICKHOUSE(TABLE 'date_table'))
LIFETIME(MIN 1 MAX 1000)
LAYOUT(COMPLEX_KEY_RANGE_HASHED())
RANGE(MIN StartDate MAX EndDate);
```

## 5. cache / complex_key_cache

Fixed number of cells; on miss/expiry the source is queried with `SELECT attrs... FROM db.table WHERE id IN (k1, k2, ...)` and results cached. "The least effective of all the ways to store dictionaries" — target >=99% hit rate; avoid ClickHouse itself as a cache source (random-access pattern).

| Parameter | Example/default | Purpose |
|---|---|---|
| `size_in_cells` | required (example `1000000000`) | Cell count, rounded up to a power of two |
| `allow_read_expired_keys` | `0` | Async updates + serving expired keys |
| `max_update_queue_size` | `100000` | Pending update tasks |
| `update_queue_push_timeout_milliseconds` | `10` | Enqueue timeout |
| `query_wait_timeout_milliseconds` | `60000` | Update-completion wait |
| `max_threads_for_updates` | `4` | Cache-update workers |

```sql
LAYOUT(CACHE(SIZE_IN_CELLS 1000000000))
```

## 6. ssd_cache / complex_key_ssd_cache

Cache semantics with data on SSD, index in RAM; supports all cache update-queue settings; UInt64 key.

| Parameter | Default | Description |
|---|---|---|
| `block_size` | `4096` | Read block bytes; match the SSD page size |
| `file_size` | `16777216` | Max cache file size |
| `read_buffer_size` | `131072` | RAM read buffer |
| `write_buffer_size` | `1048576` | RAM aggregation buffer before flush |
| `path` | — | Cache file directory |

```sql
LAYOUT(SSD_CACHE(BLOCK_SIZE 4096 FILE_SIZE 16777216 READ_BUFFER_SIZE 1048576
    PATH '/var/lib/clickhouse/user_files/test_dict'))
```

## 7. direct / complex_key_direct

No in-memory storage — every request queries the source. UInt64 keys (`direct`) or composite (`complex_key_direct`). All source types except local files.

```sql
LAYOUT(DIRECT())
```

## 8. ip_trie

CIDR prefix lookups. Key: exactly one `String` attribute holding the IP prefix. Query with `UInt32` (IPv4) or `FixedString(16)` (IPv6); most specific overlapping prefix wins; data must fully fit in RAM; only String/UInt32/FixedString(16) attribute types supported. `access_to_key_from_attributes` (XML) exposes the key via dictGetString at extra memory cost.

```sql
CREATE DICTIONARY my_ip_trie_dictionary (
    prefix String,
    asn UInt32,
    cca2 String DEFAULT '??'
)
PRIMARY KEY prefix
SOURCE(CLICKHOUSE(TABLE 'my_ip_addresses'))
LAYOUT(IP_TRIE)
LIFETIME(3600);

SELECT dictGet('my_ip_trie_dictionary', 'cca2', toIPv4('202.79.32.10'));          -- 'NP'
SELECT dictGet('my_ip_trie_dictionary', 'asn', IPv6StringToNum('2001:db8::1'));   -- 65536
SELECT dictGet('my_ip_trie_dictionary', ('asn', 'cca2'), IPv6StringToNum('2001:db8::1')); -- (65536,'ZZ')
```

## 9. polygon

Point-in-polygon / reverse geocoding; 2D points only; key = polygon (`Array(Array(Array(Array(Float64))))` for MultiPolygon, or `Array(Array(Array(Tuple(Float64, Float64))))`). Returns the minimum-area containing polygon.

```sql
CREATE DICTIONARY polygon_dict_name (
    key Array(Array(Array(Array(Float64)))),
    name String,
    value UInt64
)
PRIMARY KEY key
LAYOUT(POLYGON(STORE_POLYGON_KEY_COLUMN 1));

SELECT tuple(x, y) AS key,
       dictGet(dict_name, 'name', key),
       dictGet(dict_name, 'value', key)
FROM points ORDER BY x, y;
```

Storage sub-layouts: `POLYGON_SIMPLE` (linear scan, no index), `POLYGON_INDEX_EACH` (per-polygon grid index with recursive cell division), `POLYGON_INDEX_CELL` (grid over all polygon pieces), `POLYGON` (synonym for `POLYGON_INDEX_CELL`). `STORE_POLYGON_KEY_COLUMN 1` lets `SELECT * FROM polygons_test_dictionary` return the polygons.

## 10. regexp_tree

Hierarchical regex classification (e.g. user-agent parsing). Open-source uses a YAML source; children are evaluated depth-first and deeper matches override parents; back-references (`\1`) capture groups.

```sql
CREATE DICTIONARY regexp_dict
(
    regexp String,
    name String,
    version String
)
PRIMARY KEY(regexp)
SOURCE(YAMLRegExpTree(PATH '/var/lib/clickhouse/user_files/regexp_tree.yaml'))
LAYOUT(regexp_tree);
```

```yaml
- regexp: 'Linux/(\d+[\.\d]*).+tlinux'
  name: 'TencentOS'
  version: '\1'

- regexp: '\d+/tclwebkit(?:\d+[\.\d]*)'
  name: 'Android'
  versions:
    - regexp: '33/tclwebkit'
      version: '13'
```

`dictGet` returns the deepest match; `dictGetAll` returns arrays of ALL matches (optional limit arg), children before parents. Options: `regexp_dict_flag_case_insensitive` (default false; per-pattern `(?i)`/`(?-i)`), `regexp_dict_flag_dotall` (default false).

ClickHouse Cloud: `YAMLRegExpTree` does not work — build locally, `SELECT * FROM dictionary(regexp_dict) INTO OUTFILE('regexp_dict.csv')`, then recreate from a table with schema `id UInt64, parent_id UInt64, regexp String, keys Array(String), values Array(String)` and `SOURCE(CLICKHOUSE(TABLE '...')) LAYOUT(regexp_tree)`.

## 11. Hierarchical dictionaries

Mark the parent-key attribute `HIERARCHICAL`; numeric keys only.

```sql
CREATE DICTIONARY regions_dict
(
    region_id UInt64,
    parent_region UInt64 DEFAULT 0 HIERARCHICAL,
    region_name String DEFAULT ''
)
PRIMARY KEY region_id
SOURCE(...)
LAYOUT(HASHED())
LIFETIME(3600);
```

Query with `dictGetHierarchy` (ancestor chain), `dictGetRoot`, `dictGetChildren`, `dictGetDescendants`, `dictIsIn`.

## 12. Sources

Common DB-source constraint: "`table` or `where` cannot be used together with `query`; one of `table` or `query` must be declared."

### ClickHouse

Params: `host`, `port`, `user`, `password`, `db`, `table`, `where`, `secure`, `query`, `invalidate_query`.

```sql
SOURCE(CLICKHOUSE(
    host 'example01-01-1' port 9000 user 'default' password ''
    db 'default' table 'ids' where 'id=10' secure 1
    query 'SELECT id, value_1, value_2 FROM default.ids'
));
```

Local host avoids network; for remote fault tolerance consider a Distributed table.

### MySQL

Params: `port`, `user`, `password` (settable per replica), `replica(host ... priority ...)` (multiple; lower priority number = higher priority), `db`, `table`, `where` (MySQL WHERE syntax), `query`, `invalidate_query`, `fail_on_connection_loss` (default `false`), `enable_compression` (zlib).

```sql
SOURCE(MYSQL(
    port 3306 user 'clickhouse' password 'qwerty'
    replica(host 'example01-1' priority 1)
    db 'db_name' table 'table_name'
))
```

### PostgreSQL

Params: `host`, `port`, `user`, `password`, `db`, `table`, `where`, `query`, `invalidate_query`, `replica(host/port/priority)` (multiple), `background_reconnect`.

```sql
SOURCE(POSTGRESQL(
    port 5432 host 'postgresql-hostname' user 'postgres_user' password 'postgres_password'
    db 'db_name' table 'table_name'
    replica(host 'example01-1' port 5432 priority 1)
    replica(host 'example01-2' port 5432 priority 2)
    where 'id=10' invalidate_query 'SQL_QUERY'
))
```

### HTTP(S)

Cache layouts issue POST requests for needed keys; others GET the full data. DDL-created dictionaries validate remote hosts against `remote_url_allow_hosts`.

```sql
SOURCE(HTTP(
    url 'http://[::1]/os.tsv'
    format 'TabSeparated'
    credentials(user 'user' password 'password')
    headers(header(name 'API-KEY' value 'key'))
))
```

### Local file

```sql
SOURCE(FILE(path './user_files/os.tsv' format 'TabSeparated'))
```

DDL-created dictionaries: the file must reside under `user_files` (prevents arbitrary file access).

### Executable file

Cache layouts send key requests via STDIN; other layouts run the command and consume its STDOUT. **XML-config only** — DDL creation disabled ("otherwise, the DB user would be able to execute arbitrary binaries").

| Parameter | Default | Purpose |
|---|---|---|
| `command` | required | Path or PATH-resolvable name |
| `format` | required | Any ClickHouse format |
| `command_termination_timeout` | `10` s | SIGTERM grace after pipe close |
| `command_read_timeout` / `command_write_timeout` | `10000` ms | stdout/stdin timeouts |
| `implicit_key` | `false` | Values only; keys correlated by row order |
| `execute_direct` | `0` | `1` = resolve in `user_scripts`; `0` = `/bin/sh -c` |
| `send_chunk_header` | `false` | Send row count before each chunk |

```sql
SOURCE(EXECUTABLE(command 'cat /opt/dictionaries/os.tsv' format 'TabSeparated' implicit_key false))
```

### Executable pool

Pool of persistent processes; compatible only with `cache`, `complex_key_cache`, `ssd_cache`, `complex_key_ssd_cache`, `direct`, `complex_key_direct`. Program loops: read STDIN, write STDOUT; pipes stay open between blocks. Same params as executable plus `pool_size` (default `16`, 0 = unlimited), `max_command_execution_time` (default `10` s); `execute_direct` defaults to `1` here. XML-config only.

```sql
SOURCE(EXECUTABLE_POOL(
    command 'while read key; do printf "$key\tData for key $key\n"; done'
    format 'TabSeparated' pool_size 10 max_command_execution_time 10 implicit_key false
))
```

### MongoDB

```sql
SOURCE(MONGODB(host 'localhost' port 27017 user '' password ''
               db 'test' collection 'dictionary_source' options 'ssl=true'))
-- or
SOURCE(MONGODB(uri 'mongodb://localhost:27017/clickhouse' collection 'dictionary_source'))
```

### Redis

| Parameter | Purpose |
|---|---|
| `host` / `port` | Redis server |
| `storage_type` | `simple` (flat key-value; simple keys or single-column complex keys) or `hash_map` (Redis hashes; required for two-column composite keys — integer/string types only; ranged layouts unsupported) |
| `db_index` | Logical DB index, default `0` |

```sql
SOURCE(REDIS(host 'localhost' port 6379 storage_type 'simple' db_index 0))
```

Not verified in the docs snapshot (do not assume): ODBC/Cassandra/YTsaurus/Null source parameter lists; MySQL `close_connection`/`share_connection`; polygon index parameter defaults (`MAX_DEPTH`, `MIN_INTERSECTIONS`); valid names for the dictionary-level `SETTINGS()` clause.

Sources: https://clickhouse.com/docs/reference/statements/create/dictionary/layouts/overview , .../layouts/flat , .../layouts/hashed , .../layouts/hashed-array , .../layouts/range-hashed , .../layouts/cache , .../layouts/ssd-cache , .../layouts/direct , .../layouts/ip-trie , .../layouts/polygon , .../layouts/regexp-tree , .../layouts/hierarchical , https://clickhouse.com/docs/reference/statements/create/dictionary/sources/overview , .../sources/clickhouse , .../sources/mysql , .../sources/postgresql , .../sources/http , .../sources/local-file , .../sources/executable-file , .../sources/executable-pool , .../sources/mongodb , .../sources/redis
