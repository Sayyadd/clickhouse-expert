# Network Security and Encryption at Rest

## Contents

1. [Secure ports](#1-secure-ports)
2. [openSSL configuration](#2-openssl-configuration)
3. [Certificate generation](#3-certificate-generation)
4. [Interserver settings and credential rotation](#4-interserver-settings-and-credential-rotation)
5. [Encrypted disks](#5-encrypted-disks)
6. [Column encryption codecs](#6-column-encryption-codecs)
7. [Named collections](#7-named-collections)
8. [Query masking rules and data masking](#8-query-masking-rules-and-data-masking)

---

## 1. Secure ports

| Config tag | Example value | Effect |
|---|---|---|
| `<https_port>` | `8443` | HTTPS interface; **disables `<http_port>`** |
| `<tcp_port_secure>` | `9440` | Native TCP over TLS; **disables `<tcp_port>`**; server-settings index shows default `9440` |
| `<interserver_https_port>` | `9010` | Inter-node communication over TLS; **disables `<interserver_http_port>`**; default `0` |
| ClickHouse Keeper secure port | `9281` | Keeper TLS |

Also from the server-settings index: `listen_try` default `0`; `listen_backlog`
default `4096`; `interserver_http_port` default `0`.

Note: `8443`/`9010` appear in the TLS guides as example values, not defaults.

---

## 2. openSSL configuration

Complete `<openSSL>` example:

```xml
<openSSL>
    <server>
        <certificateFile>/etc/clickhouse-server/server.crt</certificateFile>
        <privateKeyFile>/etc/clickhouse-server/server.key</privateKeyFile>
        <dhParamsFile>/etc/clickhouse-server/dhparam.pem</dhParamsFile>
        <verificationMode>none</verificationMode>
        <loadDefaultCAFile>true</loadDefaultCAFile>
        <cacheSessions>true</cacheSessions>
        <disableProtocols>sslv2,sslv3</disableProtocols>
        <preferServerCiphers>true</preferServerCiphers>
    </server>
    <client>
        <loadDefaultCAFile>true</loadDefaultCAFile>
        <cacheSessions>true</cacheSessions>
        <disableProtocols>sslv2,sslv3</disableProtocols>
        <preferServerCiphers>true</preferServerCiphers>
        <invalidCertificateHandler>
            <name>RejectCertificateHandler</name>
        </invalidCertificateHandler>
    </client>
</openSSL>
```

Key parameters:

| Parameter | Purpose |
|---|---|
| `certificateFile` | PEM-format certificate path |
| `privateKeyFile` | Secret key file location |
| `verificationMode` | Certificate checking method (`none`, `relaxed`, `strict`, `once`) |
| `disableProtocols` | Prohibited protocols (e.g. `sslv2,sslv3`) |
| `caConfig` | Trusted CA certificates path |

Verification modes:

| Mode | Behavior |
|---|---|
| `none` | No peer identity verification; encryption only |
| `relaxed` | Verifies presented certificates but doesn't require them |
| `once` | Server-side: validates client cert on initial handshake only |
| `strict` | Full certificate validation; production-recommended (required for SSL user auth) |

Client-section invalid-certificate handlers: `RejectCertificateHandler` or
`AcceptCertificateHandler`.

TLS-guide style server paths and hardened client section:

```xml
<certificateFile>/etc/clickhouse-server/certs/chnode1.crt</certificateFile>
<privateKeyFile>/etc/clickhouse-server/certs/chnode1.key</privateKeyFile>
<caConfig>/etc/clickhouse-server/certs/marsnet_ca.crt</caConfig>
```

```xml
<loadDefaultCAFile>false</loadDefaultCAFile>
<invalidCertificateHandler><name>RejectCertificateHandler</name></invalidCertificateHandler>
```

Keeper: a standalone ClickHouse Keeper needs its own `<openSSL>` block using
`/etc/clickhouse-keeper/certs/`; the embedded Keeper reuses the server's OpenSSL
settings.

---

## 3. Certificate generation

Self-signed CA + node certificate (testing only — production should use PKI-issued
certificates):

```bash
openssl genrsa -out marsnet_ca.key 2048
openssl req -x509 -subj "/CN=marsnet.local CA" -nodes -key marsnet_ca.key -days 1095 -out marsnet_ca.crt
openssl req -newkey rsa:2048 -nodes -subj "/CN=chnode1" \
  -addext "subjectAltName = DNS:chnode1.marsnet.local,IP:192.168.1.221" \
  -keyout chnode1.key -out chnode1.csr
openssl x509 -req -in chnode1.csr -out chnode1.crt -CA marsnet_ca.crt -CAkey marsnet_ca.key -days 365 -copy_extensions copy
```

Store certificates in `/etc/clickhouse-server/certs/` owned by
`clickhouse:clickhouse`.

---

## 4. Interserver settings and credential rotation

- `interserver_http_port` — UInt64, default `0`. Port for exchanging data between
  ClickHouse servers: `<interserver_http_port>9009</interserver_http_port>`
- `interserver_http_host` — String, default empty; hostname other servers use to
  reach this server. Derived via `hostname -f` if unset:
  `<interserver_http_host>example.clickhouse.com</interserver_http_host>`
- `interserver_http_credentials` — authentication for replication connections;
  **must match across all cluster replicas**. Sub-tags: `user`, `password`,
  `allow_empty` (permit unauthenticated connections when `true`; default `false`),
  `old` (previous credentials during rotation; multiple `old` sections allowed).
  Applies to **both HTTP and HTTPS**.

Initial rollout (allow empty so mixed states keep replicating):

```xml
<interserver_http_credentials>
    <user>admin</user>
    <password>111</password>
    <allow_empty>true</allow_empty>
</interserver_http_credentials>
```

Rotation (new password active, old still accepted):

```xml
<interserver_http_credentials>
    <user>admin</user>
    <password>222</password>
    <old>
        <user>admin</user>
        <password>111</password>
    </old>
</interserver_http_credentials>
```

---

## 5. Encrypted disks

`type: encrypted` wraps another disk (local, S3, HDFS): encrypts on write, decrypts on
read. Transparent — users interact with encrypted disks like standard ones.

```xml
<disks>
  <disk1>
    <type>local</type>
    <path>/path1/</path>
  </disk1>
  <disk2>
    <type>encrypted</type>
    <disk>disk1</disk>
    <path>path2/</path>
    <key>_16_ascii_chars_</key>
  </disk2>
</disks>
```

Required parameters: `type` (= `encrypted`), `disk` (underlying storage disk), `key`
(encryption/decryption key; alternatively `key_hex`).

Optional parameters:

| Parameter | Default | Purpose |
|---|---|---|
| `path` | Root directory | Storage location on the underlying disk |
| `current_key_id` | — | Which key encrypts new data |
| `algorithm` | `AES_128_CTR` | `AES_128_CTR` (16-byte key), `AES_192_CTR` (24-byte), `AES_256_CTR` (32-byte) |

Key rotation over S3:

```xml
<clickhouse>
    <storage_configuration>
        <disks>
            <disk_s3>
                <type>s3</type>
                <endpoint>...</endpoint>
            </disk_s3>
            <disk_s3_encrypted>
                <type>encrypted</type>
                <disk>disk_s3</disk>
                <algorithm>AES_128_CTR</algorithm>
                <key_hex id="0">00112233445566778899aabbccddeeff</key_hex>
                <key_hex id="1">ffeeddccbbaa99887766554433221100</key_hex>
                <current_key_id>1</current_key_id>
            </disk_s3_encrypted>
        </disks>
    </storage_configuration>
</clickhouse>
```

All listed keys can decrypt (seamless rotation); `current_key_id` selects the key for
new writes; key length must match the algorithm.

---

## 6. Column encryption codecs

Two codecs: `AES_128_GCM_SIV` (AES-128, RFC 8452 GCM-SIV mode) and `AES_256_GCM_SIV`
(AES-256, GCM-SIV mode).

Warnings from the docs:
- "Encryption only makes sense at the end of codec pipelines, because encrypted data
  usually can't be compressed in any meaningful way." Compress first, encrypt last.
- Deterministic encryption with a fixed nonce: identical plaintext produces identical
  ciphertext — "an adversary who can read the disk can see this equivalence."

Server-side key configuration:

```xml
<encryption_codecs>
    <aes_128_gcm_siv>
        <key>1234567812345678</key>
    </aes_128_gcm_siv>
</encryption_codecs>
```

- Hex key: `<key_hex>00112233445566778899aabbccddeeff</key_hex>`
- From environment: `<key_hex from_env="ENVVAR"></key_hex>`
- Multiple keys with unique ids + `<current_key_id>` for the active one; all listed
  keys support decryption.
- Optional 12-byte nonce: `<nonce>012345678910</nonce>` or
  `<nonce_hex>abcdefabcdef</nonce_hex>`.

"Storing keys in the configuration file is not recommended. It isn't secure." Use
symlinked config files on secure storage (or `from_env`).

For general-purpose and specialized compression codecs (`LZ4`, `ZSTD`, `Delta`,
`DoubleDelta`, `Gorilla`, `T64`, ...) use the `clickhouse-expert:schema-design` skill.

---

## 7. Named collections

Hide credentials (S3, MySQL, PostgreSQL, Kafka) from non-admin users and prevent
exposure in query logs.

DDL:

```sql
CREATE NAMED COLLECTION name AS
key_1 = 'value' OVERRIDABLE,
key_2 = 'value2' NOT OVERRIDABLE,
url = 'https://connection.url/'
```

```sql
ALTER NAMED COLLECTION collection2 SET key1=4, key3='value3'
ALTER NAMED COLLECTION collection2 DELETE key2
DROP NAMED COLLECTION collection2
```

- `OVERRIDABLE` lets queries override the parameter; `NOT OVERRIDABLE` forbids it;
  without keywords the `allow_named_collection_override_by_default` setting decides.
- DDL management requires the `named_collection_control` privilege (enabled via
  configuration files, alongside `show_named_collections` /
  `show_named_collections_secrets`).
- Seeing secret values in `SHOW CREATE` / `SELECT` output additionally requires the
  `displaySecretsInShowAndSelect` privilege.

XML alternative (`/etc/clickhouse-server/config.d/named_collections.xml`):

```xml
<clickhouse>
  <named_collections>
    <name>
      <key_1 overridable="true">value</key_1>
      <key_2 overridable="false">value_2</key_2>
    </name>
  </named_collections>
</clickhouse>
```

Storage backends via `named_collections_storage` server config: `local`,
`keeper`/`zookeeper`, and encrypted variants `local_encrypted`, `keeper_encrypted`.

Typical keys per integration: S3 (`access_key_id`, `secret_access_key`, `format`,
`url`); MySQL (`user`, `password`, `host`, `port`, `database`); PostgreSQL (`user`,
`password`, `host`/`hostname`, `port`, `database`, `schema`); Kafka
(`kafka_broker_list`, `kafka_topic_list`, `kafka_group_name`, `kafka_format`).

---

## 8. Query masking rules and data masking

### query_masking_rules (server config, OSS)

Regex-based redaction applied **before storage** to: server logs, `system.query_log`,
`system.text_log`, `system.processes`, and logs sent to clients. Prevents leakage of
names, emails, personal identifiers, credit card numbers.

```xml
<query_masking_rules>
    <rule>
        <name>hide SSN</name>
        <regexp>(^|\D)\d{3}-\d{2}-\d{4}($|\D)</regexp>
        <replace>000-00-0000</replace>
    </rule>
</query_masking_rules>
```

| Field | Purpose |
|---|---|
| `name` | Rule identifier (optional) |
| `regexp` | RE2-compatible pattern (required) |
| `replace` | Substitution string (optional; defaults to six asterisks) |

Notes:
- Rules apply to entire queries (catches sensitive data even in malformed queries).
- Distributed queries: configure EVERY server separately, otherwise unmasked data is
  transmitted.
- `system.events` counts matches via `QueryMaskingRulesMatch`.
- Masks logs only, NOT query results.

### Data masking approaches (masking results, not logs)

1. **Masking policies (ClickHouse Cloud, v25.12+)** — native dynamic masking at query
   time:

```sql
CREATE MASKING POLICY [IF NOT EXISTS | OR REPLACE] policy_name ON [database.]table
    UPDATE column1 = expression1 [, column2 = expression2 ...]
    [WHERE condition]
    TO {role1 [, role2 ...] | ALL | ALL EXCEPT role1 [, role2 ...]}
    [PRIORITY priority_number]
```

   Example transformations: `UPDATE email = '***masked***'`,
   `UPDATE email = concat(substring(email, 1, 3), '***@***.***')`. `WHERE` masks only
   matching rows; `PRIORITY` orders multiple policies on the same column (higher first,
   default 0); users without an applicable policy see original data. Drop with
   `DROP MASKING POLICY [IF EXISTS] name ON [database.]table [ON CLUSTER cluster_name]`.

2. **String replacement functions** — `replaceRegexpOne`, `replaceRegexpAll`, e.g.
   `replaceRegexpAll(email, '^(.{2})[^@]*(@.*)$', '\\1****\\2')`.
3. **Masked views** — `VIEW` objects with transformation logic; role-based access to
   the view vs the base table.
4. **MATERIALIZED columns** — store masked versions alongside originals; combine with
   `EPHEMERAL` columns to avoid persisting the unmasked value.
