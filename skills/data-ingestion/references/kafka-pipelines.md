# Kafka pipelines and streaming engines (S3Queue, RabbitMQ, NATS, FileLog)

Contents:
1. Kafka engine — syntax, required + optional settings
2. Error handling and virtual columns
3. Named collections and XML librdkafka config
4. Operations (pause, reconfigure, produce to Kafka)
5. Delivery semantics and throughput tuning
6. Keeper-based offset storage (experimental)
7. ClickPipes for Kafka (Cloud)
8. S3Queue full settings reference
9. RabbitMQ, NATS, FileLog (brief)

## 1. Kafka engine

```sql
CREATE TABLE [IF NOT EXISTS] [db.]table_name [ON CLUSTER cluster]
(
    name1 [type1] [ALIAS expr1],
    name2 [type2] [ALIAS expr2],
    ...
) ENGINE = Kafka()
SETTINGS
    kafka_broker_list = 'host:port',
    kafka_topic_list = 'topic1,topic2,...',
    kafka_group_name = 'group_name',
    kafka_format = 'data_format'
    [, optional_settings...]
```

Required: `kafka_broker_list` (comma-separated brokers), `kafka_topic_list`, `kafka_group_name` (offsets tracked per group — "use the same group name everywhere" to avoid cluster duplicates), `kafka_format` (any SQL FORMAT name, e.g. `JSONEachRow`).

Connection & security:
- `kafka_security_protocol`: `plaintext` | `ssl` | `sasl_plaintext` | `sasl_ssl`
- `kafka_sasl_mechanism`: `GSSAPI` | `PLAIN` | `SCRAM-SHA-256` | `SCRAM-SHA-512` | `OAUTHBEARER` | `AWS_MSK_IAM`
- `kafka_sasl_username` / `kafka_sasl_password`
- `kafka_aws_region` — auto-detected for standard MSK endpoints; set explicitly for PrivateLink aliases / custom DNS

Consumer behaviour (defaults per the engine reference):
- `kafka_num_consumers` — default `1`; max = topic partition count
- `kafka_max_block_size` — max batch (messages) per poll; default = `max_insert_block_size` (1,048,576); guide recommends 500k-1M for throughput
- `kafka_skip_broken_messages` — schema-incompatible message tolerance per block; default `0`
- `kafka_commit_every_batch` — commit per batch instead of once per block; default `0`
- `kafka_commit_on_select` — default `false`
- `kafka_poll_timeout_ms` — default `stream_poll_timeout_ms`
- `kafka_poll_max_batch_size` — default `max_block_size`
- `kafka_flush_interval_ms` — default `stream_flush_interval_ms`
- `kafka_consumer_reschedule_ms` — retry delay when stalled; default `500`
- `kafka_thread_per_consumer` — CONFLICT: engine reference documents default `0`, the integration guide documents default `1`. Always set explicitly; set `1` for parallel flushing.
- `kafka_consumer_acquire_timeout_ms` — default `30000` (consumer acquisition during direct SELECT)
- `background_message_broker_schedule_pool_size` — default `16`; **server-level, requires restart**

Message handling: `kafka_handle_error_mode` (`default`/`stream`/`dead_letter_queue`), `kafka_max_rows_per_message` (rows per message for row-based formats, default `1`).

Schema & compression: `kafka_schema` (for schema formats, e.g. `schema.capnp:Message`), `kafka_schema_registry_skip_bytes` (0-255, default 0), `kafka_compression_codec` (none/gzip/snappy/lz4/zstd), `kafka_compression_level` (default -1).

Other: `kafka_client_id` (empty), `kafka_autodetect_client_rack` (`AWS_ZONE_ID`/`AWS_ZONE_NAME`/`GCP_ZONE`/`CLICKHOUSE`/`AWS_ZONE_NAME_THEN_GCP_ZONE`), `kafka_map_virtual_columns_on_write` (default `false`).

Session-adjacent: `stream_like_engine_allow_direct_select` (required to SELECT directly from a Kafka table), `input_format_skip_unknown_fields` (schema-drift workaround for extra JSON columns).

## 2. Error handling and virtual columns

`kafka_handle_error_mode`:
- `default` — parse failure throws an exception.
- `stream` — exception text and raw message are saved to virtual columns `_error` / `_raw_message`; pipeline keeps flowing. Route them to a quarantine table from a second MV.
- `dead_letter_queue` — error info goes to `system.dead_letter_queue`.

Virtual columns (name explicitly in SELECT; `SELECT *` does not return them):

| Column | Type |
|---|---|
| `_topic` | `LowCardinality(String)` |
| `_key` | `String` |
| `_offset` | `UInt64` |
| `_timestamp` | `Nullable(DateTime)` |
| `_timestamp_ms` | `Nullable(DateTime64(3))` |
| `_partition` | `UInt64` |
| `_headers.name` / `_headers.value` | `Array(String)` |
| `_raw_message`, `_error` | `String` (stream mode only) |

Persisting metadata into the target:

```sql
ALTER TABLE github ADD COLUMN topic String, ADD COLUMN partition UInt64;

CREATE MATERIALIZED VIEW github_mv TO github AS
SELECT *, _topic AS topic, _partition AS partition
FROM github_queue;
```

Producing with metadata mapping (`kafka_map_virtual_columns_on_write = 1`): columns named `_key` (String), `_timestamp` (DateTime), `_headers.name`/`_headers.value` (Array(String)) map to message key/timestamp/headers and are excluded from the payload only if their types match.

## 3. Named collections and XML config

```xml
<named_collections>
    <cluster_1>
        <kafka_broker_list>c1-kafka-1:9094,c1-kafka-2:9094,c1-kafka-3:9094</kafka_broker_list>
        <kafka_topic_list>cluster_1_clickhouse_topic</kafka_topic_list>
        <kafka_group_name>cluster_1_clickhouse_consumer</kafka_group_name>
        <kafka_format>JSONEachRow</kafka_format>
        <kafka_commit_every_batch>0</kafka_commit_every_batch>
        <kafka_num_consumers>1</kafka_num_consumers>
        <kafka_thread_per_consumer>1</kafka_thread_per_consumer>
        <kafka>
            <security_protocol>SASL_SSL</security_protocol>
            <sasl_mechanism>PLAIN</sasl_mechanism>
            <sasl_username>kafka-client</sasl_username>
            <sasl_password>kafkapassword1</sasl_password>
        </kafka>
    </cluster_1>
</named_collections>
```

```sql
CREATE TABLE kafka_testing.first_kafka_table ON CLUSTER LAB_CLICKHOUSE_CLUSTER
(
    `id` UInt32, `first_name` String, `last_name` String
) ENGINE = Kafka(cluster_1);
```

SQL-side named collection also works:

```sql
CREATE NAMED COLLECTION kafka_creds AS
  kafka_broker_list = 'localhost:9092',
  kafka_topic_list = 'topic',
  kafka_group_name = 'group1',
  kafka_format = 'JSONEachRow';

CREATE TABLE queue (timestamp UInt64, level String, message String)
ENGINE = Kafka(kafka_creds);
```

Documented benefit: settings changes without altering SQL table definitions; centralized review.

librdkafka pass-through under `<kafka>` (option names use underscores instead of dots — `check_crcs` for `check.crcs`); supports global, `<kafka_topic>`, `<consumer>` and `<producer>` scopes:

```xml
<kafka>
    <debug>cgrp</debug>
    <statistics_interval_ms>3000</statistics_interval_ms>
    <consumer>
        <auto_offset_reset>smallest</auto_offset_reset>
        <kafka_topic><name>logs</name><fetch_min_bytes>100000</fetch_min_bytes></kafka_topic>
    </consumer>
    <producer>
        <kafka_topic><name>logs</name><retry_backoff_ms>250</retry_backoff_ms></kafka_topic>
    </producer>
    <!-- AWS MSK IAM --> <use_environment_credentials>true</use_environment_credentials>
    <!-- Kerberos -->
    <security_protocol>SASL_PLAINTEXT</security_protocol>
    <sasl_kerberos_keytab>/path/to/keytab</sasl_kerberos_keytab>
    <sasl_kerberos_principal>user/host@REALM</sasl_kerberos_principal>
</kafka>
```

Debugging: `<kafka><debug>all</debug></kafka>`; auth/connection errors appear only in `/var/log/clickhouse-server/clickhouse-server.err.log`, not in query responses.

## 4. Operations

```sql
-- pause/resume consumption (offsets preserved)
DETACH TABLE github_queue;
ATTACH TABLE github_queue;

-- change engine settings: drop + recreate the Kafka table; the MV persists
DROP TABLE github_queue;
CREATE TABLE github_queue (...) ENGINE = Kafka(...)
SETTINGS kafka_num_consumers = 4, kafka_thread_per_consumer = 1;

-- ClickHouse -> Kafka (produce)
INSERT INTO github_queue SELECT * FROM github LIMIT 100 FORMAT JSONEachRow;

CREATE TABLE github_out_queue (...) ENGINE = Kafka('host:port', 'output_topic', 'group', 'JSONEachRow');
CREATE MATERIALIZED VIEW github_out_mv TO github_out_queue AS
SELECT file_time, event_type, actor_login FROM github;
```

When changing the target table, disable the MV first (DETACH / `ALTER MATERIALIZED VIEW`) "to avoid discrepancies between the target table and the data from the view". Multiple MVs can attach to one Kafka table; they receive new records in blocks, not by re-reading the topic.

## 5. Delivery semantics and throughput tuning

- **At-least-once**: duplicates possible if messages were inserted but offsets not committed before connection loss, or if a rebalance hits mid-block. Mitigations: ReplicatedMergeTree targets (block-identity dedup), `insert_quorum` at the user-profile level (docs mention it for higher guarantees; its default/semantics are not documented on the pages read — verify with `SELECT value, description FROM system.settings WHERE name = 'insert_quorum'`), or accept rare duplicates.
- Documented throughput target: "A single table engine should achieve approximately 100k rows/second" (varies with message size/format).
- Tuning order: (1) increase `kafka_max_block_size` to 500k-1M; (2) `kafka_thread_per_consumer = 1` for parallel flushing; (3) scale `kafka_num_consumers` across the cluster (same consumer group), not on one node; (4) monitor consumer lag. Partitions must be >= total consumers (1:1 mapping).
- Constraints: no DEFAULT-valued columns on the Kafka table (add at MV level); block formation depends on `max_insert_block_size` and flush intervals; `background_message_broker_schedule_pool_size` requires a server restart.

## 6. Keeper-based offset storage (experimental)

Gated by `allow_experimental_kafka_offsets_storage_in_keeper`. Extra settings (specify both or neither): `kafka_keeper_path` (use `{uuid}` to avoid collisions), `kafka_replica_name` (use `{replica}`). Offsets persist in Keeper with dedup on restart. Limitations: rapid drop/recreate or shared Keeper paths cause issues; repeatable reads forbid consuming multiple partitions on one thread — multiple consumers require `kafka_thread_per_consumer` enabled.

## 7. ClickPipes for Kafka (ClickHouse Cloud)

Recommended over the Kafka engine on Cloud ("natively supports private network connections, scaling ingestion and cluster resources independently, and comprehensive monitoring"). Sources (all Stable): Apache Kafka, Confluent Cloud, Redpanda, AWS MSK, Azure Event Hubs, WarpStream. Formats: JSON, AvroConfluent, Protobuf. Virtual columns (8): `_key`, `_topic`, `_partition`, `_offset`, `_timestamp` (DateTime64(3) recommended), `_header_keys`, `_header_values` (parallel arrays), `_raw_message` (JSON recommended). Avro records -> Tuple, arrays -> Array; Protobuf `oneof` -> named Tuple by default.

## 8. S3Queue full settings reference

```sql
CREATE TABLE s3_queue_engine_table (name String, value UInt32)
    ENGINE = S3Queue(path, [NOSIGN | aws_access_key_id, aws_secret_access_key,]
                     format, [compression], [headers], [extra_credentials])
    SETTINGS mode = 'unordered', ...
```

Before 24.7 all settings except `mode`, `after_processing`, `keeper_path` need the `s3queue_` prefix; from 24.7 the prefix is optional.

| Setting | Default | Description |
|---|---|---|
| `mode` | required since 24.6 (`ordered` was the default before 24.6; from 24.6 it must be set explicitly) | `ordered`: lexicographic; files sorting before the max processed name are ignored; minimal Keeper state. `unordered`: full processed set tracked in ZooKeeper. |
| `after_processing` | `keep` | `keep` / `delete` / `move` / `tag`. `move` needs `after_processing_move_prefix` (same bucket) or `after_processing_move_uri` + `after_processing_move_access_key_id` + `after_processing_move_secret_access_key` (other bucket), plus `after_processing_move_preserve_path`. `tag` needs `after_processing_tag_key`/`after_processing_tag_value`. Retries: `after_processing_retries` (10). |
| `keeper_path` | `/` | Keeper metadata path; macros such as `{database}` supported |
| `loading_retries` | `10` | Retry attempts for failed files |
| `processing_threads_num` | CPU count or 16 | Unordered mode parallelism |
| `parallel_inserts` | `false` | |
| `enable_logging_to_queue_log` | `true` | Writes `system.s3queue_log` |
| `last_processed_path` | `""` | Starting point |
| `tracked_files_limit` | `1000` | Max ZooKeeper nodes (unordered) |
| `tracked_file_ttl_sec` | `0` | TTL for tracked files (0 = forever) |
| `polling_min_timeout_ms` / `polling_max_timeout_ms` | `1000` / `600000` | Poll interval bounds |
| `polling_backoff_ms` | `30000` | Extra backoff when no files found |
| `cleanup_interval_min_ms` / `cleanup_interval_max_ms` | `60000` / `60000` | Ordered-mode cleanup |
| `buckets` | `0` | Ordered mode 24.6+: logical processing units for distributed processing |
| `list_objects_batch_size` | `1000` | |
| `enable_hash_ring_filtering` | `0` | Hash-ring file filtering for distributed processing |
| `max_processed_files_before_commit` | `100` | |
| `max_processed_rows_before_commit` / `max_processed_bytes_before_commit` / `max_processing_time_sec_before_commit` | `0` | 0 = unlimited |

Virtual columns: `_path`, `_file`, `_size`, `_time`. Introspection: `system.s3queue_metadata_cache` (in-memory current state), `system.s3queue_log` (persistent history; needs the `<s3queue_log>` server-config section), `system.s3_queue_settings` (24.10+).

Duplication/loss risks: retries via `loading_retries`, ZooKeeper session expiry in multi-server setups, abnormal termination (mitigate with `use_persistent_processing_nodes = 1`, 25.8+); ordered mode with multiple servers does not support `loading_retries`; power-loss window between Keeper commit and part sync — set `fsync_after_insert = 1` on the target MergeTree (and `fsync_part_directory = 1` when MVs are used).

AzureQueue: same settings model (unprefixed), plus `after_processing_move_connection_string` and `after_processing_move_container`; virtual columns `_path`, `_file`; log table `system.azure_queue_log`.

## 9. RabbitMQ, NATS, FileLog (brief)

All three follow the same pattern: engine table = stream, MV = pump, MergeTree = storage; `handle_error_mode = 'stream'` exposes `_raw_message`/`_error`.

RabbitMQ:

```sql
CREATE TABLE queue (key UInt64, value UInt64)
ENGINE = RabbitMQ SETTINGS
    rabbitmq_host_port = 'localhost:5672',
    rabbitmq_exchange_name = 'exchange1',
    rabbitmq_exchange_type = 'headers',            -- direct|fanout|topic|headers|consistent_hash
    rabbitmq_routing_key_list = 'format=logs,type=report,year=2020',
    rabbitmq_format = 'JSONEachRow',
    rabbitmq_num_consumers = 5;
```

Key defaults: `rabbitmq_exchange_type` `fanout`, `rabbitmq_num_consumers` 1, `rabbitmq_num_queues` 1, `rabbitmq_persistent` 0, `rabbitmq_vhost` `/`, `rabbitmq_max_rows_per_message` 1. Virtual columns: `_exchange_name`, `_channel_id`, `_delivery_tag`, `_redelivered`, `_message_id`, `_timestamp`. Column DEFAULT/MATERIALIZED/ALIAS expressions are ignored. `consistent_hash` requires the RabbitMQ plugin.

NATS:

```sql
CREATE TABLE queue (key UInt64, value UInt64)
ENGINE = NATS SETTINGS
    nats_url = 'localhost:4222',
    nats_subjects = 'subject1,subject2',   -- wildcards foo.*.bar, baz.>
    nats_format = 'JSONEachRow';
```

Key defaults: `nats_num_consumers` 1, `nats_reconnect_wait` 2000ms, `nats_startup_connect_tries` 5, `nats_max_rows_per_message` 1. TLS: `nats_secure = 1` (cert verification via `CLICKHOUSE_NATS_TLS_SECURE`). Multi-subject publish requires `SETTINGS stream_like_engine_insert_queue = 'subject2'` on INSERT. JetStream: set `nats_stream` + `nats_consumer_name` after creating a durable pull consumer. Virtual column: `_subject`.

FileLog (tail local log files as a stream):

```sql
CREATE TABLE logs (line String)
ENGINE = FileLog('path_to_logs', 'format_name')
SETTINGS handle_error_mode = 'default';
```

Path must be inside `user_files`; each line = one record; "delivered records are tracked automatically, so each record in a log file is only counted once". Settings: `poll_timeout_ms` (defaults to `stream_poll_timeout_ms`), `poll_max_batch_size`, `max_block_size`, `max_threads` (default max(1, cores/4)), directory-watch backoff `poll_directory_watch_events_backoff_init` 500 / `_max` 32000 / `_factor` 2. Virtual columns: `_filename`, `_offset` (+ `_raw_record`, `_error` in stream mode).

Sources: https://clickhouse.com/docs/reference/engines/table-engines/integrations/kafka , https://clickhouse.com/docs/integrations/kafka/kafka-table-engine , https://clickhouse.com/docs/integrations/connectors/data-ingestion/kafka/kafka-table-engine-named-collections , https://clickhouse.com/docs/integrations/clickpipes/kafka/reference , https://clickhouse.com/docs/reference/engines/table-engines/integrations/s3queue , https://clickhouse.com/docs/reference/engines/table-engines/integrations/azure-queue , https://clickhouse.com/docs/reference/engines/table-engines/integrations/rabbitmq , https://clickhouse.com/docs/reference/engines/table-engines/integrations/nats , https://clickhouse.com/docs/reference/engines/table-engines/special/filelog
