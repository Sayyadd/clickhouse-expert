---
name: clients-integrations
description: ClickHouse client interfaces and ecosystem integrations - clickhouse-client CLI flags/TLS/config, the new clickhousectl unified CLI, HTTP interface (X-ClickHouse-* headers, sessions, compression, custom handlers), MySQL and PostgreSQL wire protocols, language clients (Python clickhouse-connect, Go clickhouse-go, Java client-v2/JDBC, Node.js @clickhouse/client, Rust, C#), chDB embedded engine, clickhouse-local, BI tools (Grafana, Metabase, Superset, Tableau, Power BI), dbt-clickhouse incremental strategies, Airflow, Vector log shipping, OpenTelemetry exporter, ClickPipes. Use when connecting an application, driver, CLI, BI tool, or pipeline to ClickHouse, choosing ports and protocols, or debugging client-side errors.
---

# ClickHouse Clients and Integrations

Every documented way to talk to ClickHouse: `clickhouse-client`, the new `clickhousectl` unified CLI, the HTTP interface,
MySQL/PostgreSQL wire-protocol ports, official language clients (Python, Go, Java, Node.js, Rust, C#), serverless
engines (`clickhouse-local`, chDB), and the ecosystem around them (BI, dbt, Airflow, Vector, OpenTelemetry, ClickPipes).

## Interface decision guide

| Need | Use | Ports |
|---|---|---|
| Interactive SQL / shell scripting against a server | `clickhouse-client` (native TCP) | 9000 plain, 9440 TLS |
| curl, load balancers, most language clients | HTTP interface | 8123 HTTP, 8443 HTTPS |
| MySQL-only tools (Looker Studio, Tableau Online, QuickSight) | MySQL wire protocol | `mysql_port` (e.g. 9004) self-managed; 3306 on Cloud |
| PostgreSQL clients without a ClickHouse driver | PostgreSQL wire protocol (NOT available in ClickHouse Cloud) | `postgresql_port` (e.g. 9005) |
| SQL on local/remote files without a server | `clickhouse-local` | - |
| Embedded analytics inside an app process (Python/Go/Rust/Node/Bun/C/C++) | chDB | - |
| Manage local CH versions/servers + Cloud services/ClickPipes | `clickhousectl` (`chctl`) | - |

Other documented interfaces (names only, per the interfaces overview): JDBC driver, ODBC driver, C++ client
library, a gRPC protocol "specially designed for ClickHouse", Apache Arrow Flight, and embedded browser UIs
`/play`, `/dashboard`, `/binary`, `/clickstack` (the embedded ClickStack "isn't meant for production").

**Docs reorganization note:** `/docs/concepts/features/interfaces/cli` now documents the new **`clickhousectl`**
unified CLI. The classic `clickhouse-client` is documented at `/docs/concepts/features/interfaces/client`.

## clickhouse-client

Native command-line client for executing SQL directly against a server, interactively or in batch. Supports all
output formats (Pretty, CSV, JSON, ...).

Install (also installs `clickhouse-local` - same binary):

```bash
curl https://clickhouse.com/ | sh
sudo ./clickhouse install
```

### Connecting

```bash
clickhouse-client --host server
```

| Option | Purpose | Default |
|---|---|---|
| `--port` | Server connection port | 9440 (TLS) or 9000 |
| `-s` / `--secure` | Enable TLS | Auto-detected |
| `-u` / `--user` | Database username | `default` |
| `--password` | User password | Prompted if omitted |
| `--connection` | Preconfigured connection name | - |

Connection-string form (MongoDB/PostgreSQL-style URI):
`clickhouse:[//[user[:password]@][hosts_and_ports]][/database][?query_parameters]`

### Interactive vs batch mode

Interactive: REPL with history in `~/.clickhouse-client-history`; default output format **PrettyCompact**;
multiline via `-m` (backslash continuation); exit with `exit`, `quit`, `q`, `:q`, `logout`; built-in `help`.
Aliases: `\l` = SHOW DATABASES, `\d` = SHOW TABLES, `\c <DATABASE>` = USE DATABASE, `.` = repeat last query.
AI SQL generation: prefix a prompt with `??` (needs `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`).

Batch (default output format TabSeparated):

```bash
clickhouse-client "SELECT sum(number) FROM numbers(10)"
echo "SELECT 1" | clickhouse-client
```

Query parameters - syntax `{<name>:<data_type>}` where the type can be any ClickHouse type or `Identifier`:

```bash
clickhouse-client --param_parName="[1, 2]" --query "SELECT {parName: Array(UInt16)}"
```

### Full flag reference

General:

| Option | Description | Default |
|---|---|---|
| `--help` | Display usage | - |
| `-V` / `--version` | Print version | - |
| `--verbose` | Increase verbosity | - |
| `--prompt <prompt>` | Custom prompt | Server display_name |
| `--history_file` | History file path | - |
| `--history_max_entries` | Max history entries | 1,000,000 |

Query:

| Option | Description |
|---|---|
| `-q` / `--query <query>` | Execute query in batch mode |
| `--queries-file <path>` | Execute queries from file |
| `-m` / `--multiline` | Allow multiline queries (semicolon-terminated) |
| `--param_<name>=<value>` | Parameter substitution |
| `--inline-insert-data` | Send INSERT VALUES as query text |

Formatting:

| Option | Description | Default |
|---|---|---|
| `-f` / `--format <format>` | Output format | TabSeparated |
| `-E` / `--vertical` | Vertical format output | - |
| `--echo [bool]` | Print queries before execution | true (interactive) |
| `--echo-formatted [bool]` | Format echoed queries | true (interactive) |
| `--highlight [bool]` | Syntax highlighting | true |
| `--hints [bool]` | Autocompletion hints | true |
| `--pager <command>` | Pipe output (e.g. `less`) | - |

Execution details:

| Option | Description | Default |
|---|---|---|
| `--progress` | Show query progress | tty (interactive) |
| `--progress-table` | Progress table display | tty (interactive) |
| `-t` / `--time` | Print execution time | - |
| `--chime [N]` | Alert on completion after N seconds | 5 sec |
| `--memory-usage` | Print memory usage | none |
| `--hardware-utilization` | Show hardware info in progress | - |
| `--stacktrace` | Print exception stack traces | - |

### Configuration files

Search order:

1. File given by `-c` / `--config-file`
2. `./clickhouse-client.[xml|yaml|yml]`
3. `$XDG_CONFIG_HOME/clickhouse/config.[xml|yaml|yml]`
4. `~/.clickhouse-client/config.[xml|yaml|yml]`
5. `/etc/clickhouse-client/config.[xml|yaml|yml]`

TLS + credentials config:

```xml
<config>
    <user>username</user>
    <password>password</password>
    <secure>true</secure>
    <openSSL>
      <client>
        <caConfig>/etc/ssl/cert.pem</caConfig>
      </client>
    </openSSL>
</config>
```

Named connections (select with `--connection <name>`) are defined in the same config under
`<connections_credentials><connection>` with `<name>`, `<hostname>`, `<port>`, `<secure>`, `<user>`,
`<password>` elements.

Environment variables: `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_HOST`. Command-line arguments and
connection strings override environment variables.

## clickhousectl (chctl) essentials

"A unified CLI for managing ClickHouse locally and in the cloud, plus associated services like PostgreSQL and
ClickPipes." Distinct from `clickhouse-client`. Install: `curl https://clickhouse.com/cli | sh` (installs
`~/.local/bin/clickhousectl` + `chctl` alias; macOS/Linux, aarch64/x86_64).

- Local versions: `clickhousectl local install latest`, `local list [--remote]`, `local use <version>`.
- Local server: `local server start [--name NAME]` (HTTP 8123 / TCP 9000, auto-assigns free ports); query via
  `local client [--query "SQL" | --queries-file file.sql]`.
- Cloud: `cloud auth login --api-key KEY --api-secret SECRET`, then
  `clickhousectl cloud service query --name my-service --query "SELECT 1"` (API-key auth = read+write; OAuth =
  read-only). ClickPipes: `cloud clickpipe list|get|start|stop|resync|delete|scale|settings|create`.
- `--json` output (auto-enabled in coding-agent contexts); exit codes 0 success / 1 error / 2 cancelled /
  4 auth required; telemetry on by default (`clickhousectl telemetry disable` or `DO_NOT_TRACK=1`).

## HTTP interface quickstart

Ports 8123 (HTTP) / 8443 (HTTPS). Health check: `GET /` or `GET /ping` returns `Ok.`. Play UI at
`http://localhost:8123/play`. **GET requests are read-only** - data modification requires POST. Default
response format is TabSeparated (override with a `FORMAT` clause or `default_format` parameter).

```bash
curl 'http://localhost:8123/?query=SELECT%201'
echo 'CREATE TABLE t (a UInt8) ENGINE = Memory' | curl 'http://localhost:8123/' --data-binary @-
echo 'INSERT INTO t VALUES (1),(2),(3)' | curl 'http://localhost:8123/' --data-binary @-
curl -H 'X-ClickHouse-User: user' -H 'X-ClickHouse-Key: password' 'http://localhost:8123/' -d @-
```

Sessions: add `session_id=<id>` (default timeout 60 s, adjustable with `session_timeout`). Parameterized:
`-F 'query=select {p1:UInt8} + {p2:UInt8}' -F "param_p1=3" -F "param_p2=4"`. Full header/parameter tables,
compression, custom handlers: see `references/http-interface.md`.

## MySQL wire protocol

Self-managed - enable in server config, then look for the log line "Listening for MySQL compatibility protocol":

```xml
<clickhouse>
    <mysql_port>9004</mysql_port>
</clickhouse>
```

```bash
mysql --protocol tcp -h 127.0.0.1 -u default -P 9004 default
```

ClickHouse Cloud: in the console click `Connect`, switch the dropdown to `MySQL`, and toggle it on - this exposes
port **3306** and creates a built-in user `mysql4<subdomain>` (subdomain = first segment of your hostname) with
the same password as the default user. Additional Cloud MySQL users must follow `mysql4<subdomain>_<username>`:

```sql
CREATE USER mysql4foobar_team1 IDENTIFIED WITH double_sha1_password BY 'password';
GRANT SELECT ON system.query_log TO mysql4foobar_team1;
```

Restrictions (documented): "prepared queries aren't supported"; some types transmit as strings; "SSL
implementation might not be fully compatible". Passwords must use **double SHA1** (SHA256 may fail with some
clients). Cancel with `KILL QUERY connection_id`. Validated with Looker Studio, Tableau Online, QuickSight.

## PostgreSQL wire protocol

```xml
<clickhouse>
    <postgresql_port>9005</postgresql_port>
</clickhouse>
```

```bash
psql -p 9005 -h 127.0.0.1 -U alice default
```

Startup log line: "Listening for PostgreSQL compatibility protocol". Limitations: psql "requires a login with a
password" (so no passwordless `default` login); "The PostgreSQL protocol currently only supports plain-text
passwords". SCRAM-SHA-256 works via `password_scram_sha256_hex` in `users.xml` (`num_iterations=4096` required);
the port shares SSL settings with other protocols. **Not supported in ClickHouse Cloud** (Managed Postgres instead).

## Language clients at a glance

| Language | Package | Transport | Ports |
|---|---|---|---|
| Python | `clickhouse-connect` (docs version 1.6.0) | HTTP | 8123 / 8443 |
| Go | `github.com/ClickHouse/clickhouse-go/v2` (low-level: `ch-go`) | Native TCP or HTTP | 9000/9440 or 8123/8443 |
| Java | `com.clickhouse:client-v2` 0.9.8; JDBC `com.clickhouse:clickhouse-jdbc` 0.9.8 (`all` classifier) | HTTP/HTTPS | 8123 / 8443 |
| Node.js | `@clickhouse/client` (browser/Workers: `@clickhouse/client-web`) | HTTP | 8123 |
| Rust | `clickhouse` crate 0.12.2 | RowBinary over HTTP | 8123 |
| C# | `ClickHouse.Driver` | HTTP(S) | 8123 / 8443 |

The docs note `clickhouse-connect` is distinct from the older `clickhouse-driver` package (no current docs page
describes clickhouse-driver's API - do not assume it). Minimal Python pattern: `clickhouse_connect.get_client()`
-> `client.command()` for DDL -> `client.insert(table, rows, column_names=[...])` -> `client.query(sql)` with
`.result_rows` -> `client.close()`. Full documented connect + query + insert examples for every language:
`references/language-clients.md`.

## clickhouse-local

"An easy-to-use version of ClickHouse that is ideal for developers who need to perform fast processing on local
and remote files using SQL without having to install a full database server." Same binary as clickhouse-client.
Not for production serving (no replication/sharding/HA). Default database `_local`; temp data in a unique temp dir.

Query files directly (format auto-detected from extension, or use `file('reviews.tsv', 'TabSeparated')`; globs
`'reviews*.jsonl'`, `'review_?.csv'`, `'review_{1..3}.csv'` supported):

```bash
./clickhouse local -q "SELECT * FROM 'reviews.tsv'"
./clickhouse local -q "DESCRIBE file('reviews.tsv')"
./clickhouse local -q "SELECT count() FROM s3('https://example.com/data.parquet')"
```

Format conversion and pipelines:

```bash
clickhouse-local --input-format JSONLines --output-format CSV --query "SELECT * FROM table" < data.json > data.csv
clickhouse-local --copy < data.json > data.csv
ps aux | tail -n +2 | awk '{ printf("%s\t%s\n", $1, $4) }' \
    | clickhouse-local --structure "user String, mem Float64" \
        --query "SELECT user, round(sum(mem), 2) as memTotal FROM table GROUP BY user ORDER BY memTotal DESC"
```

Full documented arguments: `-S/--structure` (table structure for input data), `--input-format` (default TSV),
`-F/--file` (data path, default stdin), `-q/--query` (repeatable; `;`-delimited; mutually exclusive with
`--queries-file`), `--queries-file` (repeatable; mutually exclusive with `--query`), `--multiquery/-n`,
`-N/--table` (output table name, default `table`), `-f/--format/--output-format` (default TSV),
`-d/--database` (default `_local`), `--stacktrace`, `--echo [bool]`, `--echo-formatted [bool]`,
`--echo-query-id [bool]`, `--echo-query-separator <string>`, `--highlight/--hilite <bool>`, `--hints <bool>`,
`--verbose`, `--logger.console`, `--logger.log`, `--logger.level`, `--ignore-error`, `-c/--config-file`
(server-format config, empty by default), `--no-system-tables`, `--help`, `-V/--version`.
Interactive commands: `ls` (list files in working dir), `clear`.

Note: `--path` is NOT in the official clickhouse-local argument list. It appears only in the chDB guide
(`./clickhouse -m --path demo.chdb`) as the persistence mechanism - treat semantics beyond that as unverified.

Lightweight server mode (listeners are **unauthenticated by default** - bind only to loopback unless you
configure auth via `users.xml`):

```bash
clickhouse-local --listen_host 127.0.0.1 --tcp_port 9000 --http_port 8123 \
    --query "SYSTEM START LISTEN TCP; SYSTEM START LISTEN HTTP;"
```

For clickhouse-local as a migration ETL pivot (`mysql()` -> `remoteSecure()`), use the `clickhouse-expert:migrations` skill.

## chDB (embedded ClickHouse)

chDB is "an in-process SQL OLAP Engine powered by ClickHouse" (documented core version v25.8.2.1, Apache 2.0).
Bindings: Python, Go, Rust, NodeJS, Bun, C and C++. Python requires 3.8+, macOS/Linux x86_64/ARM64.

```bash
pip install chdb
```

```python
import chdb
result = chdb.query("SELECT 1 as id, 'Hello World' as message", "CSV")
print(f"Rows read: {result.rows_read()}")
```

Persistent state via sessions:

```python
from chdb import session as chs
sess = chs.Session("gettingStarted.chdb")
sess.query("CREATE DATABASE IF NOT EXISTS youtube")
```

CLI form: `python3 -m chdb "SELECT 1, 'abc'" Pretty`. Output formats: DataFrame, ArrowTable, JSON/JSONEachRow,
CSV/CSVWithNames, Pretty, Native. The `Python(df)` table function queries in-memory Pandas DataFrames with SQL.

**chDB vs clickhouse-local (as documented):** clickhouse-local is a CLI/shell tool for ad-hoc file processing
and pipelines; chDB is a library embedded inside your process with DataFrame/Arrow interop. They share the same
on-disk database format (`--path` dir / `Session(path)`) but "only one process can hold a lock on this
directory" - exit clickhouse-local before opening the same directory from chDB.

## Ecosystem quick map

- **BI:** Grafana (native protocol 9440/9000, official signed plugin), Metabase (HTTP 8443/8123, driver JAR),
  Superset (uses `clickhouse-connect`), Tableau (JDBC 0.9.2+ JAR), Power BI (ODBC; DirectQuery recommended).
  AWS QuickSight, Looker Studio, Tableau Online connect via the MySQL interface.
- **dbt:** `pip install dbt-core dbt-clickhouse`. "The plugin uses syntax that requires ClickHouse version 25.3
  or newer." Incremental strategies: default (legacy), `delete+insert`, `append`, `insert_overwrite`
  (experimental), `microbatch` (dbt-core >= 1.9). Not available on dbt Cloud.
- **Airflow:** `pip install apache-airflow-providers-clickhousedb`; `SQLExecuteQueryOperator` + `ClickHouseHook`.
- **Vector:** sink type `"clickhouse"` over HTTP 8123 for log shipping.
- **OpenTelemetry:** ClickHouse exporter in the Collector **Contrib** distribution; creates `otel_logs` /
  `otel_traces` MergeTree tables; batch 1,000+ rows (10,000+ recommended), `async_insert=1` for agent-direct.
- **ClickPipes:** ClickHouse Cloud managed ingestion (Kafka-family, Kinesis, object storage, Postgres CDC
  Stable, MySQL CDC Public Beta, MongoDB Private Preview); managed via web console, OpenAPI, Terraform,
  `clickhousectl`. For Kafka/S3 engine pipelines, use the `clickhouse-expert:data-ingestion` skill; for CDC
  migration strategy, use the `clickhouse-expert:migrations` skill.

## Common pitfalls

- **HTTP 200 does not guarantee query success**: responses stream, so errors can appear in the body after
  headers are sent. Use `wait_end_of_query=1` to buffer the whole response, and
  `http_write_exception_in_output_format=1` to embed exceptions inside valid JSON/XML output.
- MySQL protocol users need **double SHA1** passwords; prepared queries are not supported.
- PostgreSQL protocol: plain-text passwords only, no passwordless `default` login via psql, not in Cloud.
- Rust: HTTPS requires enabling the `native-tls` or `rustls-tls` cargo feature; "If end() isn't called, the
  INSERT is aborted"; row structs must match the schema exactly or `CANNOT_READ_ALL_DATA` occurs.
- Node.js: Int64+/UInt64+ come back as **strings** in JSON formats; insert Decimals and Date/DateTime as
  strings; response compression is unavailable with read-only users.
- Java JDBC V2 does not support transactions, response column renaming, multi-statement SQL, named parameters,
  or streaming with PreparedStatement.
- C#: `ClickHouseBulkCopy` is deprecated - use `InsertBinaryAsync`; sessions serialize requests.
- dbt: omitting `unique_key` on incremental models causes duplicate rows; `SET`-based settings are unreliable
  over load-balanced HTTP - use profile `custom_settings` instead.
- Grafana: create a dedicated read-only user - "Grafana doesn't validate that queries are safe."
- `--echo` takes an optional value: a bare `--echo` swallows a following positional query; use `--echo -q "..."`.

For server-side operational use of clients (query_log analysis, monitoring), use the
`clickhouse-expert:operations-monitoring` skill.

## When to read the references

- Read `references/language-clients.md` for full connect + query + insert examples and gotchas per language (Python clickhouse-connect, Go clickhouse-go, Java client-v2 + JDBC, Node.js, Rust, C#) plus chDB in depth.
- Read `references/http-interface.md` for the complete X-ClickHouse-* header and URL parameter tables, compression, sessions, roles, error handling, and custom `http_handlers` configuration.
- Read `references/bi-and-tools.md` for BI tool connection details (Grafana, Metabase, Superset, Tableau, Power BI), the full dbt-clickhouse profile/materialization/incremental-strategy reference, Airflow, Vector, the OpenTelemetry exporter, and ClickPipes.

## Sources

- https://clickhouse.com/docs/concepts/features/interfaces/client.md
- https://clickhouse.com/docs/concepts/features/interfaces/cli.md
- https://clickhouse.com/docs/concepts/features/interfaces/http.md
- https://clickhouse.com/docs/concepts/features/interfaces/overview.md
- https://clickhouse.com/docs/concepts/features/interfaces/mysql.md
- https://clickhouse.com/docs/concepts/features/interfaces/postgresql.md
- https://clickhouse.com/docs/concepts/features/tools-and-utilities/clickhouse-local.md
- https://clickhouse.com/docs/chdb/index.md
- https://clickhouse.com/docs/chdb/getting-started.md
- https://clickhouse.com/docs/chdb/guides/clickhouse-local.md
- https://clickhouse.com/docs/integrations/language-clients/python/index.md
- https://clickhouse.com/docs/integrations/language-clients/go/index.md
- https://clickhouse.com/docs/integrations/language-clients/java/index.md
- https://clickhouse.com/docs/integrations/language-clients/js/index.md
- https://clickhouse.com/docs/integrations/language-clients/rust/index.md
- https://clickhouse.com/docs/integrations/language-clients/csharp/overview.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/index.md
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/dbt/index.md
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/airflow-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/vector-to-clickhouse.md
- https://clickhouse.com/docs/observability/integrating-opentelemetry
- https://clickhouse.com/docs/integrations/clickpipes/home.md
