# Topology Configuration Sets — Complete XML for 1S2R and 2S2R

Contents:
1. Shared building blocks (users.d, user_directories, logger)
2. 1 shard, 2 replicas (cluster_1S_2R)
3. 2 shards, 2 replicas (cluster_2S_2R) — recommended production layout
4. Keeper node config (both topologies)
5. Docker Compose pattern
6. DDL and verification
7. 2 shards, 1 replica variant

## 1. Shared building blocks

`users.d/users.xml` used by all official cluster examples:

```xml
<?xml version="1.0"?>
<clickhouse replace="true">
    <profiles>
        <default>
            <max_memory_usage>10000000000</max_memory_usage>
            <use_uncompressed_cache>0</use_uncompressed_cache>
            <load_balancing>in_order</load_balancing>
            <log_queries>1</log_queries>
        </default>
    </profiles>
    <users>
        <default>
            <access_management>1</access_management>
            <profile>default</profile>
            <networks>
                <ip>::/0</ip>
            </networks>
            <quota>default</quota>
            <named_collection_control>1</named_collection_control>
            <show_named_collections>1</show_named_collections>
            <show_named_collections_secrets>1</show_named_collections_secrets>
        </default>
    </users>
    <quotas>
        <default>
            <interval>
                <duration>3600</duration>
                <queries>0</queries>
                <errors>0</errors>
                <result_rows>0</result_rows>
                <read_rows>0</read_rows>
                <execution_time>0</execution_time>
            </interval>
        </default>
    </quotas>
</clickhouse>
```

(For hardening beyond this open example, use the `clickhouse-expert:security-access` skill.)

Directory prep pattern (2S2R shown; adjust counts for 1S2R):

```bash
mkdir cluster_2S_2R && cd cluster_2S_2R

for i in {01..03}; do
  mkdir -p fs/volumes/clickhouse-keeper-${i}/etc/clickhouse-keeper
done

for i in {01..04}; do
  mkdir -p fs/volumes/clickhouse-${i}/etc/clickhouse-server/{config.d,users.d}
  touch fs/volumes/clickhouse-${i}/etc/clickhouse-server/config.d/config.xml
  touch fs/volumes/clickhouse-${i}/etc/clickhouse-server/users.d/users.xml
done
```

## 2. 1 shard, 2 replicas (cluster_1S_2R)

2 ClickHouse nodes + 3 Keeper nodes. `config.d/config.xml` for clickhouse-01 (on clickhouse-02
change `display_name` and `<replica>` to `02`):

```xml
<clickhouse replace="true">
    <display_name>cluster_1S_2R node 1</display_name>
    <listen_host>0.0.0.0</listen_host>
    <http_port>8123</http_port>
    <tcp_port>9000</tcp_port>

    <remote_servers>
        <cluster_1S_2R>
            <shard>
                <internal_replication>true</internal_replication>
                <replica>
                    <host>clickhouse-01</host>
                    <port>9000</port>
                </replica>
                <replica>
                    <host>clickhouse-02</host>
                    <port>9000</port>
                </replica>
            </shard>
        </cluster_1S_2R>
    </remote_servers>

    <zookeeper>
        <node><host>clickhouse-keeper-01</host><port>9181</port></node>
        <node><host>clickhouse-keeper-02</host><port>9181</port></node>
        <node><host>clickhouse-keeper-03</host><port>9181</port></node>
    </zookeeper>

    <macros>
        <shard>01</shard>
        <replica>01</replica>
        <cluster>cluster_1S_2R</cluster>
    </macros>
</clickhouse>
```

## 3. 2 shards, 2 replicas (cluster_2S_2R)

4 ClickHouse nodes + 3 Keeper. Shard 1 = clickhouse-01/clickhouse-03; shard 2 =
clickhouse-02/clickhouse-04. `config.d/config.xml` for node 1:

```xml
<clickhouse replace="true">
    <logger>
        <level>debug</level>
        <log>/var/log/clickhouse-server/clickhouse-server.log</log>
        <errorlog>/var/log/clickhouse-server/clickhouse-server.err.log</errorlog>
        <size>1000M</size>
        <count>3</count>
    </logger>
    <display_name>cluster_2S_2R node 1</display_name>
    <listen_host>0.0.0.0</listen_host>
    <http_port>8123</http_port>
    <tcp_port>9000</tcp_port>
    <user_directories>
        <users_xml>
            <path>users.xml</path>
        </users_xml>
        <local_directory>
            <path>/var/lib/clickhouse/access/</path>
        </local_directory>
    </user_directories>
    <distributed_ddl>
        <path>/clickhouse/task_queue/ddl</path>
    </distributed_ddl>
    <remote_servers>
        <cluster_2S_2R>
            <shard>
                <internal_replication>true</internal_replication>
                <replica><host>clickhouse-01</host><port>9000</port></replica>
                <replica><host>clickhouse-03</host><port>9000</port></replica>
            </shard>
            <shard>
                <internal_replication>true</internal_replication>
                <replica><host>clickhouse-02</host><port>9000</port></replica>
                <replica><host>clickhouse-04</host><port>9000</port></replica>
            </shard>
        </cluster_2S_2R>
    </remote_servers>
    <zookeeper>
        <node><host>clickhouse-keeper-01</host><port>9181</port></node>
        <node><host>clickhouse-keeper-02</host><port>9181</port></node>
        <node><host>clickhouse-keeper-03</host><port>9181</port></node>
    </zookeeper>
    <macros>
        <shard>01</shard>
        <replica>01</replica>
    </macros>
</clickhouse>
```

Macro assignment per node: node 1 shard 01/replica 01; node 3 shard 01/replica 02; node 2 shard
02/replica 01; node 4 shard 02/replica 02.

## 4. Keeper node config (both topologies)

`/etc/clickhouse-keeper/keeper_config.xml` — `server_id` must be unique per node (1, 2, 3):

```xml
<clickhouse replace="true">
    <logger>
        <level>information</level>
        <log>/var/log/clickhouse-keeper/clickhouse-keeper.log</log>
        <errorlog>/var/log/clickhouse-keeper/clickhouse-keeper.err.log</errorlog>
        <size>1000M</size>
        <count>3</count>
    </logger>
    <listen_host>0.0.0.0</listen_host>
    <keeper_server>
        <tcp_port>9181</tcp_port>
        <server_id>1</server_id>
        <log_storage_path>/var/lib/clickhouse/coordination/log</log_storage_path>
        <snapshot_storage_path>/var/lib/clickhouse/coordination/snapshots</snapshot_storage_path>
        <coordination_settings>
            <operation_timeout_ms>10000</operation_timeout_ms>
            <session_timeout_ms>30000</session_timeout_ms>
            <raft_logs_level>information</raft_logs_level>
        </coordination_settings>
        <raft_configuration>
            <server><id>1</id><hostname>clickhouse-keeper-01</hostname><port>9234</port></server>
            <server><id>2</id><hostname>clickhouse-keeper-02</hostname><port>9234</port></server>
            <server><id>3</id><hostname>clickhouse-keeper-03</hostname><port>9234</port></server>
        </raft_configuration>
    </keeper_server>
</clickhouse>
```

## 5. Docker Compose pattern (excerpt)

```yaml
version: '3.8'
services:
  clickhouse-01:
    image: "clickhouse/clickhouse-server:latest"
    user: "101:101"
    container_name: clickhouse-01
    hostname: clickhouse-01
    volumes:
      - ${PWD}/fs/volumes/clickhouse-01/etc/clickhouse-server/config.d/config.xml:/etc/clickhouse-server/config.d/config.xml
      - ${PWD}/fs/volumes/clickhouse-01/etc/clickhouse-server/users.d/users.xml:/etc/clickhouse-server/users.d/users.xml
    ports:
      - "127.0.0.1:8123:8123"
      - "127.0.0.1:9000:9000"
    depends_on:
      - clickhouse-keeper-01
      - clickhouse-keeper-02
      - clickhouse-keeper-03

  clickhouse-keeper-01:
    image: "clickhouse/clickhouse-keeper:latest-alpine"
    user: "101:101"
    container_name: clickhouse-keeper-01
    hostname: clickhouse-keeper-01
    volumes:
      - ${PWD}/fs/volumes/clickhouse-keeper-01/etc/clickhouse-keeper/keeper_config.xml:/etc/clickhouse-keeper/keeper_config.xml
    ports:
      - "127.0.0.1:9181:9181"
```

Repeat for each server and Keeper node, adjusting names, hostnames, host ports, and mounted
config paths.

## 6. DDL and verification

```bash
docker-compose up -d
docker exec -it clickhouse-01 clickhouse-client
docker exec -it clickhouse-keeper-01 /bin/sh -c 'echo mntr | nc 127.0.0.1 9181'
```

```sql
SELECT cluster, shard_num, replica_num, host_name, port FROM system.clusters;
```

1S2R tables (bare ReplicatedMergeTree relies on `default_replica_path`/`default_replica_name`):

```sql
CREATE DATABASE IF NOT EXISTS uk ON CLUSTER cluster_1S_2R;

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
ON CLUSTER cluster_1S_2R
(
    price UInt32,
    date Date,
    postcode1 LowCardinality(String),
    postcode2 LowCardinality(String),
    type Enum8('terraced' = 1, 'semi-detached' = 2, 'detached' = 3, 'flat' = 4, 'other' = 0),
    is_new UInt8,
    duration Enum8('freehold' = 1, 'leasehold' = 2, 'unknown' = 0),
    addr1 String,
    addr2 String,
    street LowCardinality(String),
    locality LowCardinality(String),
    town LowCardinality(String),
    district LowCardinality(String),
    county LowCardinality(String)
)
ENGINE = ReplicatedMergeTree
ORDER BY (postcode1, postcode2, addr1, addr2);

SELECT count(*) FROM uk.uk_price_paid_local;   -- run on both nodes to verify replication
```

2S2R tables (explicit path + Distributed front table):

```sql
CREATE DATABASE IF NOT EXISTS uk ON CLUSTER cluster_2S_2R;

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
ON CLUSTER cluster_2S_2R
( /* same columns as above */ )
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{database}/{table}/{shard}', '{replica}')
ORDER BY (postcode1, postcode2, addr1, addr2);

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_distributed
ON CLUSTER cluster_2S_2R
ENGINE = Distributed('cluster_2S_2R', 'uk', 'uk_price_paid_local', rand());
```

Ingest example from the guide (URL table function into the Distributed table):

```sql
INSERT INTO uk.uk_price_paid_distributed
SELECT
    toUInt32(price_string) AS price,
    parseDateTimeBestEffortUS(time) AS date,
    splitByChar(' ', postcode)[1] AS postcode1,
    splitByChar(' ', postcode)[2] AS postcode2,
    transform(a, ['T', 'S', 'D', 'F', 'O'], ['terraced', 'semi-detached', 'detached', 'flat', 'other']) AS type,
    b = 'Y' AS is_new,
    transform(c, ['F', 'L', 'U'], ['freehold', 'leasehold', 'unknown']) AS duration,
    addr1, addr2, street, locality, town, district, county
FROM url(
    'http://prod1.publicdata.landregistry.gov.uk.s3-website-eu-west-1.amazonaws.com/pp-complete.csv',
    'CSV',
    'uuid_string String, price_string String, time String, postcode String, a String, b String, c String, addr1 String, addr2 String, street String, locality String, town String, district String, county String, d String, e String'
) SETTINGS max_http_get_redirects=10;
```

Failure behavior (1S2R): the surviving replica serves reads and writes while Keeper maintains
coordination; the offline node automatically syncs missing data on recovery, no manual steps.

## 7. 2 shards, 1 replica variant

```xml
<remote_servers>
    <cluster_2S_1R>
        <shard>
            <replica><host>clickhouse-01</host><port>9000</port></replica>
        </shard>
        <shard>
            <replica><host>clickhouse-02</host><port>9000</port></replica>
        </shard>
    </cluster_2S_1R>
</remote_servers>
```

Macros: node 1 `<shard>01</shard>`, node 2 `<shard>02</shard>`, both `<replica>01</replica>`.
Local tables can be plain MergeTree; front them with
`ENGINE = Distributed('cluster_2S_1R', 'uk', 'uk_price_paid_local', rand())`. Trade-off: halves
per-node storage and parallelizes queries, but losing one host stops query serving.

Sources: https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/1-shard-2-replicas ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/2-shards-2-replicas ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/2-shards-1-replica ·
https://clickhouse.com/docs/architecture/cluster-deployment ·
https://clickhouse.com/docs/architecture/horizontal-scaling
