# Language clients - full examples and gotchas

Contents:

1. [Python - clickhouse-connect](#1-python---clickhouse-connect)
2. [Go - clickhouse-go / ch-go](#2-go---clickhouse-go--ch-go)
3. [Java - client-v2 and JDBC](#3-java---client-v2-and-jdbc)
4. [Node.js - @clickhouse/client](#4-nodejs---clickhouseclient)
5. [Rust - clickhouse crate](#5-rust---clickhouse-crate)
6. [C# - ClickHouse.Driver](#6-c---clickhousedriver)
7. [chDB - embedded ClickHouse in depth](#7-chdb---embedded-clickhouse-in-depth)
8. [Other documented clients](#8-other-documented-clients)

---

## 1. Python - clickhouse-connect

Package: **`clickhouse-connect`**. Uses the **HTTP interface**: ports 8123 (plain) and
8443 (TLS) - not the native TCP protocol. Supports Python 3.10-3.14; SQLAlchemy 1.4.40+; Pandas 2.x/3.x;
Polars 1.0+. Optional Cython extensions with a pure-Python fallback. The docs explicitly note this project is
**distinct from the older `clickhouse-driver` package** (no current docs page documents clickhouse-driver's
API - do not assume its interface).

```bash
pip install clickhouse-connect
```

Extras:

```bash
pip install "clickhouse-connect[async]"      # Native asyncio client
pip install "clickhouse-connect[pandas]"     # Pandas
pip install "clickhouse-connect[arrow]"      # PyArrow
pip install "clickhouse-connect[polars]"     # Polars
pip install "clickhouse-connect[sqlalchemy]" # SQLAlchemy dialect
pip install "clickhouse-connect[alembic]"    # SQLAlchemy and Alembic
pip install "clickhouse-connect[chdb]"       # Embedded chDB backend
pip install "clickhouse-connect[tzdata]"     # IANA time zones on minimal systems
```

Connect (local):

```python
import clickhouse_connect

client = clickhouse_connect.get_client(
    host="localhost",
    username="default",
    password="password",
)
```

Connect (ClickHouse Cloud, TLS on 8443):

```python
import clickhouse_connect

client = clickhouse_connect.get_client(
    host="HOSTNAME.clickhouse.cloud",
    port=8443,
    username="default",
    password="your password",
)
```

DDL, insert, query:

```python
client.command(
    "CREATE TABLE new_table "
    "(key UInt32, value String, metric Float64) "
    "ENGINE MergeTree ORDER BY key"
)

row1 = [1000, "String Value 1000", 5.233]
row2 = [2000, "String Value 2000", -107.04]
data = [row1, row2]
client.insert("new_table", data, column_names=["key", "value", "metric"])

result = client.query("SELECT max(key), avg(metric) FROM new_table")
print(result.result_rows)
# Output: [(2000, -50.9035)]

client.close()
```

Experimental embedded chDB backend (no server at all):

```python
import clickhouse_connect

with clickhouse_connect.get_client(interface="chdb") as client:
    result = client.query("SELECT number FROM numbers(3)")
    print(result.result_rows)
    # Output: [(0,), (1,), (2,)]
```

`get_client` parameters documented on the index page: `host`, `port`, `username`, `password`, `database`,
`interface`.

Caveat: DataFrame-specific method names (e.g. `query_df`, `insert_df`, `query_arrow`) are NOT confirmed on the
docs page these notes come from - the pandas/arrow/polars/async extras exist, but verify method names against
the clickhouse-connect API reference before using them.

## 2. Go - clickhouse-go / ch-go

Two clients:

- **clickhouse-go** - "High level language client which supports either the Go standard `database/sql`
  interface or the native ClickHouse API." Suits query workloads and moderate insert rates.
- **ch-go** - "Low level client. Native interface only." Optimized for insert-heavy scenarios
  (millions/second) using column-oriented semantics.

Two orthogonal choices give four modes:

- API: native (`clickhouse.Open`) for max performance and full features, or `database/sql` (`sql.Open`) for
  ORM and standard tooling. `sql.Open` DSN formats: `clickhouse://host:9000` and `http://host:8123`.
- Transport: **TCP (9000 / 9440)** for speed, or **HTTP (8123 / 8443)** when infrastructure requires proxying.

Version compatibility: clickhouse-go v2.41–2.42 requires **Go 1.21+**, v2.43+ requires **Go 1.24+**; supports ClickHouse versions within 2 years of the
client release (LTS versions actively tested).

Project bootstrap:

```bash
mkdir clickhouse-golang-example
cd clickhouse-golang-example
go mod init clickhouse-golang-example
# module requirement line as documented:
#   require github.com/ClickHouse/clickhouse-go/v2 main
go mod tidy
go run .
```

Full documented connect + query example (TLS, native API):

```go
package main

import (
    "context"
    "crypto/tls"
    "fmt"
    "log"

    "github.com/ClickHouse/clickhouse-go/v2"
    "github.com/ClickHouse/clickhouse-go/v2/lib/driver"
)

func main() {
    conn, err := connect()
    if err != nil {
        panic(err)
    }

    ctx := context.Background()
    rows, err := conn.Query(ctx, "SELECT name, toString(uuid) as uuid_str FROM system.tables LIMIT 5")
    if err != nil {
        log.Fatal(err)
    }
    defer rows.Close()

    for rows.Next() {
        var name, uuid string
        if err := rows.Scan(&name, &uuid); err != nil {
            log.Fatal(err)
        }
        log.Printf("name: %s, uuid: %s", name, uuid)
    }

    // NOTE: Do not skip rows.Err() check
    if err := rows.Err(); err != nil {
        log.Fatal(err)
    }

}

func connect() (driver.Conn, error) {
    var (
        ctx       = context.Background()
        conn, err = clickhouse.Open(&clickhouse.Options{
            Addr: []string{"<CLICKHOUSE_SECURE_NATIVE_HOSTNAME>:9440"},
            Auth: clickhouse.Auth{
                Database: "default",
                Username: "default",
                Password: "<DEFAULT_USER_PASSWORD>",
            },
            ClientInfo: clickhouse.ClientInfo{
                Products: []struct {
                    Name    string
                    Version string
                }{
                    {Name: "an-example-go-client", Version: "0.1"},
                },
            },
            Debugf: func(format string, v ...interface{}) {
                fmt.Printf(format, v)
            },
            TLS: &tls.Config{
                InsecureSkipVerify: true,
            },
        })
    )

    if err != nil {
        return nil, err
    }

    if err := conn.Ping(ctx); err != nil {
        if exception, ok := err.(*clickhouse.Exception); ok {
            fmt.Printf("Exception [%d] %s \n%s\n", exception.Code, exception.Message, exception.StackTrace)
        }
        return nil, err
    }
    return conn, nil
}
```

Minimal TLS-less connect (quick-start scaffold):

```go
package main

import (
  "fmt"
  "github.com/ClickHouse/clickhouse-go/v2"
)

func main() {
 conn, _ := clickhouse.Open(&clickhouse.Options{Addr: []string{"127.0.0.1:9000"}})
  v, _ := conn.ServerVersion()
  fmt.Println(v.String())
}
```

`clickhouse.Options` fields named on the docs page: `Addr`, `Auth`, `ClientInfo`, `Debugf`, `TLS`, `Protocol`,
`BlockBufferSize`.

Caveat: batch-insert APIs (e.g. `PrepareBatch` / `Append` / `Send`), async_insert usage, and compression config
are NOT shown on the Go docs index page these notes come from. Only `clickhouse.Open`, `conn.Query`,
`rows.Scan`, `conn.Ping`, and `conn.ServerVersion` are verified - check the clickhouse-go documentation before
relying on other APIs.

## 3. Java - client-v2 and JDBC

Three documented options: **Client 0.8+** (native library, custom API), **JDBC 0.8+**, and an **R2DBC driver**
(detail page not covered here). The original 2015 Java client was refactored in 2024 into **client-v2** with a
"clear API, lighter codebase and more performance improvements", emphasizing improved **RowBinary & Native**
binary format support. Future JDBC releases integrate the enhanced client. Logging uses **SLF4J** (Logback,
Log4j compatible); projects are tested against all active ClickHouse LTS versions.

Type support: V2 adds **Variant, Dynamic, JSON**; V1 has **Object** type support; **neither supports Interval**.

| Feature | Client V2 | Client V1 |
|---|:---:|:---:|
| HTTP/HTTPS | yes | yes |
| LZ4 Compression | yes | yes |
| POJO Serialization | yes | no |
| Load-balancing | no | yes |
| Server Discovery | no | yes |

### Client V2

```xml
<dependency>
    <groupId>com.clickhouse</groupId>
    <artifactId>client-v2</artifactId>
    <version>0.9.8</version>
</dependency>
```

Connect:

```java
Client client = new Client.Builder()
    .addEndpoint("https://clickhouse-cloud-instance:8443/")
    .setUsername(user)
    .setPassword(password)
    .build();
```

Insert (stream of JSONEachRow):

```java
try (InputStream dataStream = getDataStream()) {
    try (InsertResponse response = client.insert(TABLE_NAME, dataStream,
            ClickHouseFormat.JSONEachRow, insertSettings)
            .get(3, TimeUnit.SECONDS)) {
        log.info("Insert finished: {} rows written",
            response.getMetrics().getMetric(ServerMetrics.NUM_ROWS_WRITTEN).getLong());
    }
}
```

Query (materialized):

```java
List<GenericRecord> rows = client.queryAll("SELECT * FROM table WHERE title <> ''");
rows.forEach(row -> {
    double id = row.getDouble("id");
    String title = row.getString("title");
});
```

Query (streaming binary reader):

```java
try (QueryResponse response = client.query(sql).get(3, TimeUnit.SECONDS)) {
    ClickHouseBinaryFormatReader reader = client.newBinaryFormatReader(response);
    while (reader.hasNext()) {
        reader.next();
        double id = reader.getDouble("id");
        String title = reader.getString("title");
    }
}
```

Key builder methods: `addEndpoint(String)`, `setUsername(String)`, `setPassword(String)`,
`setDefaultDatabase(String)`, `setConnectTimeout(long, ChronoUnit)`, `setSocketTimeout(long, ChronoUnit)`,
`setMaxConnections(int)`, `compressServerResponse(boolean)`, `compressClientRequest(boolean)`,
`serverSetting(String, String)`, `setOption(String, String)`.

### JDBC driver

```xml
<dependency>
    <groupId>com.clickhouse</groupId>
    <artifactId>clickhouse-jdbc</artifactId>
    <version>0.9.8</version>
    <classifier>all</classifier>
</dependency>
```

Driver class: `com.clickhouse.jdbc.ClickHouseDriver`

URL format: `jdbc:(ch|clickhouse)[:<protocol>]://endpoint[:port][/<database>][?param1=value1&...]`
Examples: `jdbc:clickhouse:http://localhost:8123`, `jdbc:clickhouse:https://localhost:8443?ssl=true`

```java
Properties properties = new Properties();
properties.setProperty("user", "default");
properties.setProperty("password", "password");
DataSource dataSource = new DataSource(url, properties);
try (Connection conn = dataSource.getConnection()) {
    // use connection
}
```

```java
try (Connection conn = DriverManager.getConnection(url, properties)) {
    // use connection
}
```

Driver properties:

| Property | Default | Purpose |
|---|---|---|
| `disable_frameworks_detection` | `true` | Disable User-Agent framework detection |
| `jdbc_ignore_unsupported_values` | `false` | Suppress unsupported value exceptions |
| `clickhouse.jdbc.v1` | `false` | Use older JDBC implementation |
| `jdbc_resultset_auto_close` | `true` | Auto-close ResultSet with Statement |

Query and batch insert:

```java
try (Statement stmt = conn.createStatement()) {
    ResultSet rs = stmt.executeQuery("select * from numbers(50000)");
    while(rs.next()) {
        // process row
    }
}
```

```java
try (PreparedStatement ps = conn.prepareStatement("INSERT INTO mytable VALUES (?, ?)")) {
    ps.setString(1, "test");
    ps.setObject(2, LocalDateTime.now());
    ps.addBatch();
    ps.executeBatch();
}
```

**JDBC V2 does NOT support:** transactions, response column renaming, multi-statement SQL, named parameters,
streaming data with PreparedStatement.

Type mapping highlights: Int8 -> Byte, Int64 -> Long, String -> VARCHAR, DateTime -> TIMESTAMP,
Array -> `java.sql.Array`, Map -> `java.util.Map`.

## 4. Node.js - @clickhouse/client

Two packages: **`@clickhouse/client`** (Node.js) and **`@clickhouse/client-web`** (browsers and Cloudflare
Workers). Compatibility: Node.js 20.x, 22.x, 24.x (18.x best-effort); ClickHouse 24.8+ officially;
TypeScript 4.5+.

```
npm i @clickhouse/client
```

```typescript
import { createClient } from '@clickhouse/client'

const client = createClient({
  url: process.env.CLICKHOUSE_HOST ?? 'http://localhost:8123',
  username: 'default',
  password: ''
})
```

Core config options: `url` (default `http://localhost:8123`), `username`, `password`, `database` (default
`default`), `request_timeout` (default 30,000 ms), `compression` (gzip for requests/responses),
`clickhouse_settings`.

Query, insert, DDL:

```typescript
const resultSet = await client.query({
  query: 'SELECT * FROM my_table',
  format: 'JSONEachRow'
})
```

```typescript
await client.insert({
  table: 'my_table',
  values: [{ id: 1, name: 'example' }],
  format: 'JSONEachRow'
})
```

```typescript
await client.command({
  query: 'CREATE TABLE IF NOT EXISTS my_table (id UInt64, name String)'
})
```

Method roles: `query` (SELECT/DDL returning data), `insert` (data insertion), `command` (DDL without output),
`exec` (custom queries with stream results). Result consumption: `.text()` (whole response string), `.json()`
(parsed object), `.stream()` (iterative for large datasets).

Formats: JSON variants (`JSONEachRow`, `JSONCompactEachRow`), text (`CSV`, `TabSeparated`), `Parquet`. The
client serializes JSON formats and passes text formats through unchanged.

Documented gotchas:

- Response compression is unavailable with read-only users.
- Large integer types (Int64+, UInt64+) return as **strings** in JSON formats to prevent overflow.
- Decimal types should be **inserted as strings** to avoid precision loss.
- Date/DateTime fields require string formatting for inserts.
- Keep-Alive enabled by default with a 10-connection pool.
- Performance: use streaming for large operations; enable compression selectively (bandwidth vs CPU); consider
  async inserts for high-volume scenarios.

## 5. Rust - clickhouse crate

Crate **`clickhouse`**, docs version **0.12.2** (originally by Paul Loyd). Uses `serde` for row
encoding/decoding and **RowBinary over HTTP**. "Supports compression and decompression (LZ4)" and "provides
convenient mocks for unit testing."

```toml
[dependencies]
clickhouse = "0.12.2"

[dev-dependencies]
clickhouse = { version = "0.12.2", features = ["test-util"] }
```

Cargo features:

- **`lz4`** (default) - LZ4 compression
- **`native-tls`** - HTTPS via OpenSSL
- **`rustls-tls`** - HTTPS without OpenSSL (takes precedence if both enabled)
- **`inserter`** - client-side batching
- **`test-util`** - mocking utilities

**Critical gotcha (quoted):** "When connecting to ClickHouse via an HTTPS url, either the native-tls or
rustls-tls feature should be enabled."

```rust
use clickhouse::Client;

let client = Client::default()
    .with_url("http://localhost:8123")
    .with_user("name")
    .with_password("123")
    .with_database("test");
```

Query with bindings:

```rust
let mut cursor = client
    .query("SELECT ?fields FROM ? WHERE no BETWEEN ? AND ?")
    .bind(Identifier(table_name))
    .bind(500)
    .bind(504)
    .fetch::<MyRow<'_>>()?;
```

Insert:

```rust
let mut insert = client.insert("some")?;
insert.write(&MyRow { no: 0, name: "foo".into() }).await?;
insert.end().await?;
```

Batching inserter (`inserter` feature):

```rust
let mut inserter = client.inserter("some")?
    .with_max_bytes(50_000_000)
    .with_max_rows(750_000)
    .with_period(Some(Duration::from_secs(15)));

inserter.write(&MyRow { no: 0, name: "foo".into() })?;
inserter.commit().await?;
inserter.end().await?;
```

Gotchas:

1. "If end() isn't called, the INSERT is aborted."
2. For clustered setups, use the `wait_end_of_query` option with DDLs.
3. Row definitions must precisely match the ClickHouse schema or `CANNOT_READ_ALL_DATA` errors occur.
4. Set unique `query_id` values when manually specified (UUIDs recommended).

## 6. C# - ClickHouse.Driver

```bash
dotnet add package ClickHouse.Driver
```

Connection string format:

```
Host=localhost;Port=8123;Username=default;Password=secret;Database=mydb
```

```csharp
using ClickHouse.Driver;

using var client = new ClickHouseClient(
    "Host=my.clickhouse;Protocol=https;Port=8443;Username=user");

var version = await client.ExecuteScalarAsync("SELECT version()");
Console.WriteLine(version);
```

APIs:

- **ClickHouseClient** (recommended) - thread-safe, designed for singleton use, internal HTTP connection
  pooling, simple async API.
- **ADO.NET** (alternative) - standard .NET abstractions, required for ORM integration (Dapper, Linq2db); use
  `ClickHouseDataSource` for proper lifetime management.

Scalar, reader, parameterized queries:

```csharp
var count = await client.ExecuteScalarAsync(
    "SELECT count() FROM my_table");
```

```csharp
var reader = await client.ExecuteReaderAsync(
    "SELECT * FROM my_table WHERE id < {max_id:Int64}",
    parameters);

while (reader.Read())
{
    Console.WriteLine($"Id: {reader.GetInt64(0)}");
}
```

```csharp
var parameters = new ClickHouseParameterCollection();
parameters.AddParameter("id", 1L);
parameters.AddParameter("name", "Alice");

await client.ExecuteNonQueryAsync(
    "INSERT INTO my_table (id, name) VALUES ({id:Int64}, {name:String})",
    parameters);
```

Bulk insert (recommended for large datasets):

```csharp
var rows = Enumerable.Range(0, 1_000_000)
    .Select(i => new object[] { (long)i, $"value{i}" });

var columns = new[] { "id", "name" };

long inserted = await client.InsertBinaryAsync(
    "my_table", columns, rows);
```

```csharp
var options = new InsertOptions
{
    BatchSize = 100_000,
    MaxDegreeOfParallelism = 4
};

await client.InsertBinaryAsync("my_table", columns, rows, options);
```

POCO inserts:

```csharp
public class SensorReading
{
    public ulong Id { get; set; }
    public string SensorName { get; set; }
    public double Value { get; set; }
}

client.RegisterBinaryInsertType<SensorReading>();

var readings = Enumerable.Range(0, 100_000)
    .Select(i => new SensorReading { Id = (ulong)i, ... });

await client.InsertBinaryAsync("sensors", readings);
```

Supported .NET versions: **6.0, 8.0, 9.0, 10.0**. Features: full data type support; custom parameter type
mapping/formatting; POCO read/write with attribute-based mapping; OpenTelemetry distributed tracing;
structured logging via Microsoft.Extensions.Logging; per-query compression and transport options; session
management; schema caching for bulk inserts.

Limitations:

- **`ClickHouseBulkCopy` is deprecated; use `InsertBinaryAsync` instead.**
- Sessions serialize requests (no concurrent queries per session).
- `Dynamic` type not supported for writing.
- POCO types require registration before use.

## 7. chDB - embedded ClickHouse in depth

chDB is "an in-process SQL OLAP Engine powered by ClickHouse" (documented core version v25.8.2.1;
Apache License 2.0). Language bindings: Python, Go, Rust, NodeJS, Bun, C and C++.

Key documented features: in-process execution (no external database); Parquet, CSV, JSON, Arrow, ORC and 70+
additional formats; Python `memoryview` to minimize C++/Python copying; native Pandas, Arrow, and DB API 2.0
support; zero dependencies; **DataStore API** - a Pandas-compatible interface with 630+ supported methods
(documented benchmarks on 10M rows: GroupBy 19.93x faster than Pandas; complex pipelines 5.39x;
filter/sort/head 4.40x). Pandas migration is a single import change:

```python
from chdb import datastore as pd
```

Install (Python 3.8+, macOS and Linux, x86_64/ARM64):

```bash
pip install chdb
```

CLI usage:

```bash
python3 -m chdb "SELECT 1, 'abc'" Pretty
python3 -m chdb "SELECT version()" JSON
```

Stateless queries:

```python
import chdb
result = chdb.query("SELECT 1 as id, 'Hello World' as message", "CSV")
print(f"Rows read: {result.rows_read()}")
```

Query S3 directly:

```python
path = 's3://clickhouse-public-datasets/youtube/original/files/youtubedislikes_20211127161229_18654868.1637897329_vid.json.zst'
chdb.query(
  f"""
  SELECT count()
  FROM s3('{path}','JSONLines')
  """
)
```

Output formats - DataFrame (pandas), ArrowTable (PyArrow), JSON/JSONEachRow, CSV/CSVWithNames, Pretty
(debugging), Native (chDB-optimized):

```python
result = chdb.query(
  f"""
  SELECT is_ads_enabled, count()
  FROM s3('{path}','JSONLines')
  GROUP BY ALL
  """,
  output_format="DataFrame"
)
print(type(result))   # <class 'pandas.core.frame.DataFrame'>
```

Sessions (persistent state on disk):

```python
from chdb import session as chs

sess = chs.Session("gettingStarted.chdb")
sess.query("CREATE DATABASE IF NOT EXISTS youtube")
sess.query(f"""
  CREATE TABLE youtube.dislikes
  ORDER BY fetch_date
  EMPTY AS
  SELECT *
  FROM s3('{path}','JSONLines')
  SETTINGS schema_inference_make_columns_nullable=0
  """
)
sess.query(f"""
  INSERT INTO youtube.dislikes
  SELECT *
  FROM s3('{path}','JSONLines')
  SETTINGS schema_inference_make_columns_nullable=0
  """
)
df = sess.query("""
  SELECT uploader, sum(view_count) AS viewCount, sum(like_count) AS likeCount, sum(dislike_count) AS dislikeCount
  FROM youtube.dislikes
  GROUP BY ALL
  ORDER BY viewCount DESC
  LIMIT 10
  """,
  "DataFrame"
)
```

Query a Pandas DataFrame with SQL via the `Python(df)` table function:

```python
df["likeDislikeRatio"] = df["likeCount"] / df["dislikeCount"]
chdb.query(
  """
  SELECT uploader, likeDislikeRatio
  FROM Python(df)
  """,
  output_format="DataFrame"
)
```

Connection API (recommended by the install docs; DB-API 2.0 style):

```python
conn = chdb.connect(":memory:")
cur = conn.cursor()
cur.execute("SELECT number, toString(number) as str FROM system.numbers LIMIT 3")
print(cur.fetchone())
print(cur.column_names())
cur.close()
conn.close()
```

Additional advanced features named in the docs: Sessions (state across operations), streaming queries
(constant memory for large datasets), Python UDFs (custom functions with type annotations), DB-API 2.0
compatibility, PyReader (custom data source implementations).

### Sharing one database directory with clickhouse-local

clickhouse-local launched with persistence writes the same on-disk format a chDB `Session` can open:

```bash
./clickhouse -m --path demo.chdb
```

```python
from chdb import session as chs
sess = chs.Session("demo.chdb")
sess.query("""
SELECT quantilesExact(0, 0.5, 0.75, 0.99)(number) AS quants
FROM foo.randomNumbers
""", "Vertical")
```

**Critical gotcha (quoted):** exit the clickhouse-local CLI before connecting via chDB, because "only one
process can hold a lock on this directory."

When to use which (as documented): clickhouse-local is a CLI/shell tool for ad-hoc file processing and
pipelines; chDB is a library embedded inside your Python/Go/Rust/Node process with DataFrame/Arrow interop.
Note: `--path` is not listed on the official clickhouse-local argument reference - it is documented only in
this chDB guide.

## 8. Other documented clients

- C client - `/docs/integrations/language-clients/c/` (listed in the docs index; details not covered here).
- C++ client library - `/docs/integrations/language-clients/cpp/` (listed; details not covered here).
- Java R2DBC driver - named on the Java index; detail page not covered here.

## Sources

- https://clickhouse.com/docs/integrations/language-clients/python/index.md
- https://clickhouse.com/docs/integrations/language-clients/go/index.md
- https://clickhouse.com/docs/integrations/language-clients/java/index.md
- https://clickhouse.com/docs/integrations/language-clients/java/client
- https://clickhouse.com/docs/integrations/language-clients/java/jdbc.md
- https://clickhouse.com/docs/integrations/language-clients/js/index.md
- https://clickhouse.com/docs/integrations/language-clients/rust/index.md
- https://clickhouse.com/docs/integrations/language-clients/csharp/overview.md
- https://clickhouse.com/docs/chdb/index.md
- https://clickhouse.com/docs/chdb/getting-started.md
- https://clickhouse.com/docs/chdb/install/python.md
- https://clickhouse.com/docs/chdb/guides/clickhouse-local.md
