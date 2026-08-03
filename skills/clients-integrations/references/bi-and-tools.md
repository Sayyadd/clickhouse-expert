# BI tools, dbt, Airflow, Vector, OpenTelemetry, ClickPipes

Contents:

1. [BI tool catalog](#1-bi-tool-catalog)
2. [Grafana](#2-grafana)
3. [Metabase](#3-metabase)
4. [Apache Superset](#4-apache-superset)
5. [Tableau](#5-tableau)
6. [Power BI](#6-power-bi)
7. [dbt-clickhouse](#7-dbt-clickhouse)
8. [Apache Airflow](#8-apache-airflow)
9. [Vector (log shipping)](#9-vector-log-shipping)
10. [OpenTelemetry exporter](#10-opentelemetry-exporter)
11. [ClickPipes overview](#11-clickpipes-overview)

---

## 1. BI tool catalog

From the data-visualization index: "Many of the popular BI and visualization tools connect to ClickHouse.
Some connect to ClickHouse out-of-the-box, while others require a connector to be installed."

- **Official / core integrations:** Apache Superset, Chartbrew, Grafana, Luzmo, Metabase, Power BI
  (Desktop & Service), Tableau (Desktop & Online).
- **Native connectors (community/partner):** Astrato, Databrain, Deepnote, Dot, Explo, Fabi.ai, Hashboard,
  Holistics, Lightdash, Looker, Mitzu, Omni, Querio, Rill, Rocket BI.
- **Connect via the MySQL interface:** AWS QuickSight, Looker Studio, Tableau Online.

The index page carries a compatibility matrix (support method, tested status, docs availability, limitation
notes); check it for per-tool status.

Connection port cheat sheet:

| Tool | Protocol | Typical ports |
|---|---|---|
| Grafana | Native TCP | 9440 (TLS) / 9000 |
| Metabase | HTTP(S) | 8443 (TLS) / 8123 |
| Superset | HTTP(S) via clickhouse-connect | 8443 (TLS) / 8123 |
| Tableau Desktop | JDBC (HTTP) | 8443 (TLS) / 8123 |
| Power BI | ODBC | Host + port required |
| QuickSight / Looker Studio / Tableau Online | MySQL interface | 3306 (Cloud) / `mysql_port` |

## 2. Grafana

Plugin: **ClickHouse data source plugin for Grafana**, officially supported and signed by Grafana Labs.

Connection details: HOST and PORT (typically **9440 with TLS** or **9000 without** - the **native** protocol),
database name, username and password (default user `default`). For ClickHouse Cloud, use the console
"Connect" button and select the **Native** protocol option.

**Security step the docs emphasize** - create a dedicated read-only user:

- Create a `readonly` user profile with appropriate permissions.
- Ensure the user can modify `max_execution_time`.
- For public instances, keep `readonly=1` with a `changeable_in_readonly` constraint rather than `readonly=2`.
- Rationale (quoted): "Grafana doesn't validate that queries are safe. Queries can contain any SQL statement,
  including `DELETE` and `INSERT`."

Install: Grafana **Connections** page -> "Add new connection" -> search "ClickHouse" (by Grafana Labs) ->
Install. Then define the data source: server host address and port, protocol selection, secure connection
toggle, credentials, "Save & test".

Version note: starting with **v4**, configurations and queries auto-upgrade. Migrations from v3 occur upon
opening but are not persisted until resaving in the new version; **downgrading is not possible** after
creating configurations in newer versions.

## 3. Metabase

Driver: **`clickhouse.metabase-driver.jar`** from the official GitHub releases page. Connects over **HTTP(S)**.

1. Create a `plugins` folder alongside `metabase.jar` if absent.
2. Download the driver JAR and place it in `plugins`.
3. Restart Metabase; access it at `http://hostname:3000`.
4. Admin Settings -> "Add a database" -> select **ClickHouse** -> display name -> credentials -> enable SSL if
   required -> Save. Metabase then scans the tables.

| Setting | Details |
|---|---|
| Host & Port | Typically **8443** (TLS) or **8123** (non-TLS) |
| Database Name | Default `default`, or your target database |
| Username & Password | Default username `default` |

## 4. Apache Superset

"Superset uses the `clickhouse-connect` driver to connect to ClickHouse."

```
pip install clickhouse-connect
```

Restart Superset after installing. For Docker installations, add `clickhouse-connect` to the container
configuration.

In Superset: Data -> Databases -> select **ClickHouse Connect** as the database type -> configure SSL on/off ->
host and port (typically **8443** with TLS or **8123** without) -> database name (default `default`) ->
username/password (default user `default`) -> Display Name. Then create a dataset from the database and
tables and build charts (Superset charts typically require a Dimension and a Metric).

## 5. Tableau

Official connector on **Tableau Exchange**; uses the **JDBC driver**.

- Download `clickhouse-jdbc-X.X.X-all-dependencies.jar` (**version 0.9.2 or later**).
- Place it in the Tableau Drivers folder:
  - macOS: `~/Library/Tableau/Drivers`
  - Windows: `C:\Program Files\Tableau\Drivers`

Steps: launch Tableau Desktop -> "More" under server connections -> search "ClickHouse by ClickHouse" ->
install -> restart -> enter connection details (Host/Port typically **8443** TLS or **8123** non-TLS,
Database, credentials). For ClickHouse Cloud, enable SSL.

**Gotcha:** when connecting to a non-default database, set the **initial database field to "default"**, then
select the actual schema in the subsequent step - this works around current connector behavior.

Manual install for older Tableau versions: download the `.taco` file from Tableau Exchange and put it in the
Tableau Repository's `Connectors` folder. QA note: the connector maintains 97% test coverage under the TDVT
framework. Tableau **Online** connects via the **MySQL interface** instead.

## 6. Power BI

Requires Power BI Desktop (**2.137.751.0 or later** recommended) plus ClickHouse connection credentials.

1. **Install the ClickHouse ODBC driver** (latest from the GitHub releases page). Verify via "ODBC Data
   Sources (64-bit)" in Windows and confirm the ClickHouse driver appears.
2. Power BI Desktop -> "Get Data" -> search "ClickHouse" -> native connector.
3. Configure Host and Port (required), Database name, and connectivity mode: **DirectQuery is recommended**
   for querying ClickHouse directly; Import mode works for smaller datasets.
4. Use the Navigator to browse tables and Load.

**Power BI Service (cloud):** requires an **on-premises data gateway** with the ODBC driver installed. Create
a **User DSN** using the **Unicode** driver version with your ClickHouse connection parameters.

**Data type limitation:** `UInt64` and larger unsigned integers exceed Power BI's maximum whole number support
(`Int64`). Use "Transform Data" before loading to reassign those columns to Text or another compatible type.

**Performance guidance:** for billion-row ClickHouse tables, create materialized views at different
aggregation levels (hourly, daily, monthly) rather than querying raw tables directly. For MV design, use the
`clickhouse-expert:materialized-views` skill.

## 7. dbt-clickhouse

**Version requirement (quoted):** "The plugin uses syntax that requires ClickHouse version 25.3 or newer."
**Currently unavailable on dbt Cloud.**

### 7.1 Install and profile

```sh
pip install dbt-core dbt-clickhouse
```

`~/.dbt/profiles.yml`:

```yaml
clickhouse-service:
  target: dev
  outputs:
    dev:
      type: clickhouse
      schema: [default]              # ClickHouse database
      host: [localhost]              # Optional
      port: [8123]                   # Optional (varies by protocol)
      user: [default]                # Optional
      password: []                   # Optional
      secure: True                   # Optional (TLS/HTTPS)
```

`dbt_project.yml`:

```yaml
profile: 'clickhouse-service'
```

Verify with `dbt debug`.

Full profile options:

- Core: `type: clickhouse`, `schema` (database name, default "default"), `driver` ("http" or "native";
  auto-determined if omitted), `host` (default localhost), `port` (defaults vary by driver/security),
  `user` (default "default"), `password`.
- Connection & security: `secure` (TLS/HTTPS bool), `verify` (validate TLS certs, default True),
  `client_cert` (.pem path), `client_cert_key`, `connect_timeout` (default 10 s), `send_receive_timeout`
  (default 300 s).
- Cluster & performance: `cluster`, `cluster_mode` (optimize for replicated databases, default False),
  `threads` (default 1), `reuse_connections` (default True).
- Advanced: `retries` (default 1), `compression` (gzip or type), `custom_settings` (dict of ClickHouse
  settings), `database_engine`, `use_lw_deletes` (default False), `allow_automatic_deduplication`
  (default False), `tcp_keepalive`, `check_exchange` (validate EXCHANGE TABLES support, default True),
  `local_suffix` (default `_local`), `local_db_prefix` (default empty).

### 7.2 Materializations and general config

Core materializations: **view** (default), **table**, **ephemeral**, **incremental**, **materialized_view**
(Beta). ClickHouse-specific / experimental: **distributed_table**, **distributed_incremental**, **dictionary**.

Shared configuration options:

| Option | Purpose | Default |
|---|---|---|
| `engine` | Table engine | `MergeTree()` |
| `order_by` | Sparse index column tuple | `tuple()` |
| `partition_by` | Logical grouping | - |
| `primary_key` | Index expression (defaults to order_by if omitted) | - |
| `settings` | TABLE-level DDL settings | - |
| `query_settings` | User-level settings for INSERT/DELETE | - |
| `ttl` | Time-to-live expression | - |
| `sql_security` | View execution context (`definer`/`invoker`) | - |

Supported table engines: MergeTree (default), HDFS, MaterializedPostgreSQL, S3, EmbeddedRocksDB, Hive.
Experimental: Distributed Table, Dictionary.

Table materialization with indexes and projections:

```sql
{{ config(
    materialized = "table",
    engine = "MergeTree",
    order_by = ["id"],
    partition_by = ["date_column"]
) }}
```

```sql
{{ config(
    materialized = 'table',
    indexes = [{
        'name': 'index_name',
        'definition': 'column_name TYPE minmax GRANULARITY 2'
    }]
) }}
```

```sql
{{ config(
    materialized = 'table',
    projections = [{
        'name': 'projection_name',
        'query': 'SELECT dept, avg(salary) GROUP BY dept'
    }]
) }}
```

Column-level config (requires model contracts):

```yaml
models:
  - name: my_table
    config:
      contract:
        enforced: true
    columns:
      - name: ts
        data_type: timestamp
        codec: ZSTD
      - name: x
        data_type: UInt8
        ttl: ts + INTERVAL 1 DAY
```

### 7.3 Incremental strategies (all five)

Config options:

| Option | Description | Required |
|---|---|---|
| `unique_key` | "Tuple of column names that uniquely identify rows" | Yes (prevents duplicates) |
| `inserts_only` | Deprecated; use `append` strategy instead | No |
| `incremental_strategy` | `delete+insert`, `append`, `insert_overwrite`, `microbatch` | No (default: legacy) |
| `incremental_predicates` | Additional WHERE conditions (**delete+insert only**) | No |

**A) Default (legacy)** - creates a temp table with unaffected records plus new/updated rows, then swaps it
with the existing relation. Safest (original preserved on failure) but slowest (full table copy). No special
requirements.

**B) delete+insert** - uses ClickHouse **lightweight deletes** (experimental feature from v22.8+).
Significantly faster; operates directly on the target table with no intermediate copies. Requirements: enable
`allow_experimental_lightweight_delete=1` server-side **or** set `use_lw_deletes=true` in the dbt profile;
**ClickHouse v23.3+ recommended for production**. Caveat: if the operation fails, the incremental table may
be left in an invalid state.

**C) append** - simply inserts new rows; duplicates are **not** eliminated. Fastest when duplicates are
acceptable or excluded by the incremental query's WHERE clause. Replaces the deprecated `inserts_only`.
No intermediate tables.

```sql
{{ config(
    materialized = "incremental",
    incremental_strategy = "append"
) }}

SELECT * FROM source_table
{% if execute_in_incremental_mode %}
  WHERE timestamp > (SELECT max(timestamp) FROM {{ this }})
{% endif %}
```

**D) insert_overwrite (experimental)** - creates a staging table with the target structure, inserts new
records into staging, then replaces affected partitions in the target. Faster than default, safer than
delete+insert, implements partition immutability. **Requires `partition_by`.** Not fully functional with
distributed materializations. Process: `CREATE TABLE staging AS target` -> `INSERT INTO staging SELECT ...`
-> replace partitions present in staging.

**E) microbatch (dbt-core >= 1.9)** - splits incremental data into time-series batches, built on the
delete+insert foundation. Enables reprocessing failed batches, parallel batch execution, and eliminates
complex backfill logic.

| Option | Description | Required |
|---|---|---|
| `event_time` | Column indicating row occurrence timestamp | Yes |
| `begin` | Starting point for initial builds | No |
| `batch_size` | `hour`, `day`, `month`, `year` | Yes |
| `lookback` | Reprocess X prior batches for late-arriving data | No (default: 1) |
| `concurrent_batches` | Override auto-detect for parallel execution | No |

```sql
{{ config(
    materialized = "incremental",
    incremental_strategy = "microbatch",
    event_time = "timestamp",
    begin = "2023-01-01",
    batch_size = "day"
) }}
```

YAML form for an incremental model:

```yaml
models:
  <resource-path>:
    +materialized: incremental
    +order_by: [id]
    +engine: MergeTree
    +partition_by: [date_col]
    +unique_key: [id]
    +inserts_only: false
```

### 7.4 Distributed materializations (experimental)

```sql
{{
    config(
        materialized = 'distributed_table',
        order_by = 'id, created_at',
        sharding_key = 'cityHash64(id)',
        engine = 'ReplacingMergeTree'
    )
}}

SELECT id, created_at, item FROM {{ source('db', 'table') }}
```

Generates:

```sql
CREATE TABLE db.table_local (
    `id` UInt64,
    `created_at` DateTime,
    `item` String
) ENGINE = ReplacingMergeTree ORDER BY (id, created_at);

CREATE TABLE db.table (
    `id` UInt64,
    `created_at` DateTime,
    `item` String
) ENGINE = Distributed('cluster', 'db', 'table_local', cityHash64(id));
```

`sharding_key` defaults to `rand()`. Uses `insert_distributed_sync = 1` so downstream incremental operations
work correctly. Projections apply to the `_local` tables, not the distributed proxy. You must manually create
the underlying replicated tables per node first. `distributed_incremental` works analogously; only shard
tables are replaced, and the distributed proxy reloads on full-refresh or structure changes.

### 7.5 Snapshots, contracts, constraints

```sql
{{
   config(
     schema = "schema_name",
     unique_key = "id",
     strategy = "timestamp",
     updated_at = "updated_at_column"
   )
}}
```

- Type contracts: only exact type matches supported (`UInt32` != `UInt64`).
- Constraints: only table-level `CHECK` constraints supported.
- Unsupported: primary key, foreign key, unique, and column-level CHECK constraints.

### 7.6 Documented limitations and gotchas

- Concurrency: simultaneous adapter runs may collide using identical internal table names.
- The adapter uses `INSERT INTO SELECT`, which duplicates data on re-runs; petabyte-scale datasets may become
  impractical.
- Schema mapping: ClickHouse lacks schemas; the adapter maps `schema.table` where schema = ClickHouse database.
- Ephemeral models: CTEs placed before `INSERT INTO` statements may fail.
- `settings` applies to CREATE TABLE/VIEW DDL; `query_settings` applies to INSERT/DELETE.
- Use explicit `CAST()` for complex data types to ensure correct type inference with contracts.
- Distributed table inserts automatically use sync mode; may run slower than expected.
- Omitting `unique_key` on incremental models causes duplicate rows.
- **SET-statement warning:** persisting settings via `SET` across queries is unreliable, particularly with
  load-balanced HTTP connections. Recommendation: "use the `custom_settings` property of the DBT profile as a
  best practice, instead of relying on pre-hook SET statements."
- **Read-after-write consistency:** with multiple threads on clusters, ensure all operations target the same
  replica - set `select_sequential_consistency: 1` in `custom_settings` for ClickHouse Cloud, or use sticky
  session routing for self-hosted clusters.
- `disable_on_cluster` model config lets specific models opt out of cluster-based creation.
- `quote_columns` should be explicitly set.

## 8. Apache Airflow

Provider package: **`apache-airflow-providers-clickhousedb`**

```bash
pip install apache-airflow-providers-clickhousedb
```

Optional DataFrame support:

```bash
pip install 'apache-airflow-providers-common-sql[pandas,polars]'
```

Connection fields (Airflow Admin panel, ClickHouse connection type; default connection ID
`clickhouse_default`):

| Field | Example |
|---|---|
| Host | `abc123.clickhouse.cloud` |
| Port | `8443` (TLS) or `8123` (plain) |
| Login | `default` |
| Password | Your password |
| Database | Target schema name |
| Extra | `{"secure": true}` for TLS |

- **Primary operator:** `SQLExecuteQueryOperator` - "exposes ClickHouse through Airflow's common SQL
  framework" for queries without ClickHouse-specific operators.
- **Hook:** `ClickHouseHook` - for "bulk inserts, streaming, or ClickHouse-specific client calls" via Python
  tasks.

Documented DAG example:

```python
from datetime import datetime
from airflow import DAG
from airflow.providers.common.sql.hooks.sql import fetch_all_handler
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator

CLICKHOUSE_CONN_ID = "clickhouse_default"
CLICKHOUSE_TABLE = "airflow_example"

with DAG(
    dag_id="example_clickhouse",
    start_date=datetime(2021, 1, 1),
    default_args={"conn_id": CLICKHOUSE_CONN_ID},
    schedule="@once",
    catchup=False,
) as dag:
    create_table = SQLExecuteQueryOperator(
        task_id="create_table",
        sql=f"""
            CREATE TABLE IF NOT EXISTS {CLICKHOUSE_TABLE} (
                id   UInt32,
                name String,
                ts   DateTime DEFAULT now()
            ) ENGINE = MergeTree()
            ORDER BY id
        """,
    )

    insert_rows = SQLExecuteQueryOperator(
        task_id="insert_rows",
        sql=f"""
            INSERT INTO {CLICKHOUSE_TABLE} (id, name) VALUES
                (1, 'Alice'),
                (2, 'Bob'),
                (3, 'Charlie')
        """,
    )

    read_rows = SQLExecuteQueryOperator(
        task_id="read_rows",
        sql=f"SELECT id, name FROM {CLICKHOUSE_TABLE} ORDER BY id",
        handler=fetch_all_handler,
    )

    drop_table = SQLExecuteQueryOperator(
        task_id="drop_table",
        sql=f"DROP TABLE IF EXISTS {CLICKHOUSE_TABLE}",
    )

    create_table >> insert_rows >> read_rows >> drop_table
```

Hook usage:

```python
from airflow.providers.clickhousedb.hooks.clickhouse import ClickHouseHook

hook = ClickHouseHook(clickhouse_conn_id="clickhouse_default")

hook.bulk_insert_rows(
    table="events",
    rows=[("user1", "click"), ("user2", "view")],
    column_names=["user_id", "action"],
    batch_size=1000,
)

client = hook.get_client()
total = client.query("SELECT count() FROM events").result_rows[0][0]
```

## 9. Vector (log shipping)

Documented scenario: Vector tails Nginx log files and streams them into ClickHouse over the **HTTP** endpoint
(8123) using the `"clickhouse"` sink type.

`vector.toml`:

```toml
[sources.nginx_logs]
type = "file"
include = [ "/var/log/nginx/my_access.log" ]
read_from = "end"

[sinks.clickhouse]
type = "clickhouse"
inputs = ["nginx_logs"]
endpoint = "http://clickhouse-server:8123"
database = "nginxdb"
table = "access_logs"
skip_unknown_fields = true
```

Target table (raw lines as a single `String`; `ORDER BY tuple()` because no primary key is needed initially):

```sql
CREATE DATABASE IF NOT EXISTS nginxdb

CREATE TABLE IF NOT EXISTS nginxdb.access_logs (
  message String
)
ENGINE = MergeTree()
ORDER BY tuple()
```

Workflow: configure Nginx combined log format -> set up Vector source and sink -> insert raw logs -> structure
them with a materialized view that parses raw lines into columns using string functions. You may use the
`Null` table engine for the raw table to avoid storing unprocessed data while still populating the parsed
materialized view (see the `clickhouse-expert:materialized-views` skill).

Note: Fluentd has no dedicated page in the official docs - do not assume documented Fluentd support.

## 10. OpenTelemetry exporter

The OpenTelemetry Collector is "a proxy that receives, processes, and exports telemetry data." Two deployment
roles: **agents** (at the edge - servers, Kubernetes nodes) and **gateways** (standalone services aggregating
events from many agents before sending to ClickHouse).

The ClickHouse exporter requires the **Contrib distribution** of the collector.

```yaml
exporters:
  clickhouse:
    endpoint: tcp://localhost:9000?dial_timeout=10s&compress=lz4&async_insert=1
    traces_table_name: otel_traces
    logs_table_name: otel_logs
    create_schema: true
    timeout: 5s
    database: default
    sending_queue:
      queue_size: 1000
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
```

Receivers:

1. **OTLP receiver** - applications instrumented with OTel SDKs push traces directly.
2. **Filelog receiver** - tails files on disk; handles multiline messages, log rollovers, checkpointing for
   restart robustness, and structure extraction (including container logs).

Default tables created by the exporter: **`otel_logs`** (log records with attributes, severity, trace
correlation) and **`otel_traces`** (span data including parent-child relationships and events). Both use the
**MergeTree** engine with **daily partitioning** and **TTL-based retention**.

Insert optimization (important):

- Minimum **1,000 rows per batch**; recommended **10,000+**; timeout 5 seconds.
- **Asynchronous inserts** (`async_insert=1` in the connection string) are essential when agent collectors
  send directly to ClickHouse - the server buffers data for efficient flushing.

Deployment guidance:

- **Agent-only** - suitable for small/medium deployments; scales to several hundred agents.
- **Gateway pattern** - recommended for larger infrastructures; aggregates events into larger batches.
- **Optional Kafka** - adds complexity but provides replay capability and stronger delivery guarantees; OTel
  agents send via the Kafka exporter, gateway instances consume with the Kafka receiver.
- Resource estimate: gateway instances handling ~60k events/second require ~3 cores and 12 GB RAM.

Status note: the ClickHouse exporter lives in the OpenTelemetry contrib repository and, "although it's in
alpha status, it has been proven reliable."

## 11. ClickPipes overview

ClickPipes is ClickHouse Cloud's **managed integration system** for ingesting data from external sources,
supporting both continuous streaming and one-time loads. Manageable via **web interface, OpenAPI, Terraform**,
and `clickhousectl` (`cloud clickpipe list|get|start|stop|resync|delete|scale|settings|create`).

Sources and maturity:

| Category | Sources | Status |
|---|---|---|
| Streaming | Apache Kafka, Confluent Cloud, Redpanda, AWS MSK, Azure Event Hubs, WarpStream, Amazon Kinesis | Stable |
| Streaming | GCP Pub/Sub | Private Preview |
| Object storage | Amazon S3, Google Cloud Storage, DigitalOcean Spaces, Azure Blob Storage | Stable |
| Databases | Postgres | Stable |
| Databases | MySQL | Public Beta |
| Databases | MongoDB | Private Preview |

Features: AWS IAM authentication for RDS/Aurora (PostgreSQL, MySQL, MariaDB engines); static IP support;
ClickHouse settings customization via custom roles on destination tables; tunable batch sizes, thread counts,
and polling intervals; error handling via separate record-error and system-error tables with **7-day TTL**;
Prometheus-compatible metrics endpoints.

Pricing: billed on **ingested data volume** and **compute resources**; the destination service accrues normal
storage/compute costs on top.

Example creation from `clickhousectl`:

```bash
clickhousectl cloud clickpipe create object-storage <service-id> \
  --name my-s3-pipe \
  --source-url 'https://bucket.s3.us-east-1.amazonaws.com/data/**' \
  --format JSONEachRow \
  --database default --table events \
  --column "event_id:Int64" --column "name:String"
```

```bash
clickhousectl cloud clickpipe scale <service-id> <clickpipe-id> \
  --replicas 2 --cpu-millicores 250 --memory-gb 1
clickhousectl cloud clickpipe settings update <service-id> <clickpipe-id> \
  --streaming-max-insert-wait-ms 10000
```

Boundaries: for Kafka/S3 table-engine ingestion pipelines, use the `clickhouse-expert:data-ingestion` skill.
For Postgres/MySQL CDC migration strategy and ReplacingMergeTree deduplication of CDC data, use the
`clickhouse-expert:migrations` skill.

## Sources

- https://clickhouse.com/docs/integrations/connectors/data-visualization/index.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/grafana/index.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/metabase-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/superset-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/tableau/tableau-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-visualization/powerbi-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/dbt/index.md
- https://clickhouse.com/docs/integrations/dbt/materializations
- https://clickhouse.com/docs/integrations/dbt/features-and-configurations
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/airflow-and-clickhouse.md
- https://clickhouse.com/docs/integrations/connectors/data-ingestion/etl-tools/vector-to-clickhouse.md
- https://clickhouse.com/docs/observability/integrating-opentelemetry
- https://clickhouse.com/docs/integrations/clickpipes/home.md
- https://clickhouse.com/docs/concepts/features/interfaces/cli.md
