---
name: security-access
description: ClickHouse security and access control - enabling SQL-driven RBAC (access_management), CREATE/ALTER USER with all authentication methods, roles, GRANT/REVOKE and the privilege hierarchy, row policies, quotas, settings profiles and constraints, LDAP/Kerberos/SSL-certificate auth, TLS secure ports and openSSL config, interserver credentials, encryption at rest (encrypted disks, AES GCM-SIV codecs), named collections for credentials, and query masking rules. Use when creating users or roles, granting or revoking privileges, restricting rows or hosts, configuring users.xml, hardening network access, or encrypting data at rest.
---

# ClickHouse Security and Access Control

This skill covers the full ClickHouse security surface: SQL-driven RBAC (users, roles,
privileges, row policies, quotas, settings profiles), the legacy `users.xml` config path,
external authenticators (LDAP, Kerberos, SSL X.509), network hardening (secure ports,
openSSL, interserver credentials), encryption at rest, credential hiding via named
collections, and log redaction via query masking rules.

## Access control model

Five access entity types: **user account**, **role**, **row policy**, **settings
profile**, **quota**. Two configuration methods exist simultaneously:

| Method | When |
|---|---|
| SQL-driven workflow (recommended) | Everything created via `CREATE USER/ROLE/...`; stored under `access_control_path` |
| Server config files (`users.xml`, `config.xml`) | Legacy / bootstrap; required to enable SQL mode in the first place |

Hard rule from the docs: "You can't manage the same access entity by both configuration
methods simultaneously."

Settings application priority at login (highest to lowest):
1. User account settings
2. Default role settings
3. Settings profile assignments
4. Server-wide defaults

## Enabling SQL-driven access control

1. Set the `access_control_path` server parameter (config storage directory).
2. Enable on at least one user in `users.xml`:

```xml
<access_management>1</access_management>
<named_collection_control>1</named_collection_control>
<show_named_collections>1</show_named_collections>
<show_named_collections_secrets>1</show_named_collections_secrets>
```

3. Restart nodes, connect as `default`, bootstrap an admin:

```sql
CREATE USER clickhouse_admin IDENTIFIED BY 'password';
GRANT ALL ON *.* TO clickhouse_admin WITH GRANT OPTION;
```

4. Restrict the `default` user and disable its access management. The `default` account
cannot use SQL-driven access control; it is the fallback for undefined usernames and for
internode communication. Production should disable it after configuring admin users with
cluster credentials.

## Choosing an authentication method

| `IDENTIFIED WITH ...` | Use when | Notes |
|---|---|---|
| `sha256_password BY '...'` | Standard password auth | Server hashes for you; `sha256_hash BY '...' [SALT '...']` for pre-computed |
| `bcrypt_password BY '...'` | "Most secure option" | 72-character password limit; costly — avoid for high-frequency auth |
| `double_sha1_password BY '...'` | MySQL-interface clients | `double_sha1_hash` for pre-computed |
| `ldap SERVER 'name'` | Central directory | Not supported in ClickHouse Cloud |
| `kerberos [REALM '...']` | Kerberos/GSS-SPNEGO | HTTP requests only; not in Cloud |
| `ssl_certificate CN '...' \| SAN 'TYPE:...'` | mTLS client identity | Requires `verificationMode` = `strict`; not in Cloud |
| `ssh_key BY KEY '...' TYPE '...'` | SSH-key auth | |
| `http SERVER 'name' [SCHEME 'Basic']` | External HTTP authenticator | |
| `BY 'password'` | Server default password type | |
| `plaintext_password BY '...'` | Avoid | Stored in plain text under `/var/lib/clickhouse/access` |
| `no_password` / `NOT IDENTIFIED` | Never in production | Cannot coexist with any other method |

Multiple auth methods can be combined in one statement
(`CREATE USER user1 IDENTIFIED WITH plaintext_password by '1', bcrypt_password by '2';`).
Downgrade risk: "Versions not supporting multiple auth methods will break affected users."

## Users

```sql
CREATE USER mira HOST IP '127.0.0.1' IDENTIFIED WITH sha256_password BY 'qwerty';
CREATE USER john ROLE role1, role2 DEFAULT ROLE role1;
CREATE USER name1 VALID UNTIL '2025-01-01 12:00:00 UTC';
```

- `HOST` variants: `IP 'addr/cidr'` (recommended for production), `LOCAL`,
  `NAME 'fqdn'`, `REGEXP 'pcre'`, `LIKE 'pattern'`, `ANY` (**default**), or shorthand
  `CREATE USER mira@'127.0.0.1'` / `user@'192.168.%.%'`.
- `VALID UNTIL 'YYYY-MM-DD [hh:mm:ss] [tz]'` — authentication-method expiration.
  Timezone tokens: `UTC`, `GMT`, `Z`, `MSK`, `MSD`, numeric offsets like `+09:00`.
  Named IANA zones are NOT recognized. Default `'infinity'`.
- `GRANTEES {user|role|ANY|NONE|ANY EXCEPT ...}` — who this user may grant to.
- `DEFAULT DATABASE db | NONE`, `SETTINGS var = value [MIN ...] [MAX ...]
  [READONLY|WRITABLE]`, `PROFILE 'name'`.

Key `ALTER USER` moves:

```sql
ALTER USER user1 ADD IDENTIFIED WITH plaintext_password BY '1', bcrypt_password BY '2';
ALTER USER user1 RESET AUTHENTICATION METHODS TO NEW;  -- keep only the newest method
ALTER USER user DEFAULT ROLE role1, role2;
ALTER USER john GRANTEES jack;
```

## Roles

```sql
CREATE ROLE accountant;
GRANT SELECT ON db.* TO accountant;
GRANT accountant TO mira;
```

```sql
SET ROLE {DEFAULT | NONE | role [,...] | ALL | ALL EXCEPT role [,...]}
SET DEFAULT ROLE {NONE | role [,...] | ALL | ALL EXCEPT role [,...]} TO {user|CURRENT_USER} [,...]
```

- Final privilege scope = union of all activated roles.
- Only previously granted roles can be set as default (else an exception is thrown).
- `DROP ROLE` automatically revokes the role from all users/roles it was assigned to.

## GRANT / REVOKE

```sql
GRANT [ON CLUSTER cluster_name] privilege[(column_name [,...])] [,...]
ON {db.table[*]|db[*].*|*.*|table[*]|*}
TO {user | role | CURRENT_USER} [,...]
[WITH GRANT OPTION] [WITH REPLACE OPTION]
```

- `WITH GRANT OPTION` — recipient may grant equal-or-narrower privileges.
- `WITH ADMIN OPTION` (role grants) — recipient may grant the role to others.
- `WITH REPLACE OPTION` — replaces existing privileges instead of appending.
- A granter must hold `GRANT OPTION` and already possess the privileges being granted.
- Privilege scopes: COLUMN, TABLE, VIEW, DICTIONARY, DATABASE, GLOBAL, GROUP.

Column-level grant, wildcards, source filters:

```sql
GRANT SELECT(x,y) ON db.table TO john;      -- other columns invisible to john
GRANT SELECT ON db.* TO john;               -- all tables in db
GRANT SELECT ON db.my_tables* TO john;      -- prefix wildcard, v24.10+
GRANT READ ON S3('s3://foo/.*') TO john;    -- source filter grant, v25.8+ (needs access_control_improvements.enable_read_write_grants)
```

New tables automatically inherit parent wildcard grants. Partial revokes of filtered
(v25.8) grants are prohibited — revoke entirely and re-grant.

Partial revokes (broader-scope revoke over a narrower grant, or carve-outs):

```sql
GRANT SELECT ON *.* TO john;
REVOKE SELECT ON accounts.* FROM john;

GRANT SELECT ON accounts.staff TO mira;
REVOKE SELECT(wage) ON accounts.staff FROM mira;
```

Inspect with `SHOW GRANTS [FOR user] [WITH IMPLICIT] [FINAL]` and `system.grants`
(`is_partial_revoke`, `grant_option`, `is_wildcard` columns).

Top-level privilege groups (full curated table in `references/rbac-reference.md`; the
complete tree lives at clickhouse.com/docs/sql-reference/statements/grant):

| Group | Contains |
|---|---|
| `SELECT`, `INSERT`, `OPTIMIZE`, `TRUNCATE`, `UNDROP TABLE` | Data read/write basics |
| `ALTER` | `ALTER TABLE` (columns, indexes, TTL, partitions, UPDATE/DELETE mutations) + `ALTER VIEW` |
| `CREATE` / `DROP` | Databases, tables, views, dictionaries, functions |
| `ACCESS MANAGEMENT` | CREATE/ALTER/DROP USER, ROLE, ROW POLICY, QUOTA, SETTINGS PROFILE; ROLE ADMIN; SHOW ACCESS |
| `SHOW` | SHOW DATABASES/TABLES/COLUMNS/DICTIONARIES |
| `SYSTEM` | SYSTEM RELOAD/FLUSH/MERGES/SYNC REPLICA/DROP CACHE/SHUTDOWN ... |
| `SOURCES` | S3, KAFKA, MYSQL, POSTGRES, REMOTE, URL, FILE, ODBC, JDBC, ... |
| `NAMED COLLECTION ADMIN` | Named collection CRUD + SHOW NAMED COLLECTIONS SECRETS |
| Standalone | `BACKUP`, `CLUSTER`, `KILL QUERY`, `dictGet`, `displaySecretsInShowAndSelect`, `TABLE ENGINE`, `INTROSPECTION` |

ClickHouse Cloud does not support the `ALL` privilege.

## Row policies

```sql
CREATE ROW POLICY filter1 ON mydb.mytable USING a<1000 TO accountant, john@localhost
CREATE ROW POLICY filter2 ON mydb.mytable USING a<1000 AND b=5 TO ALL EXCEPT mira
CREATE ROW POLICY filter4 ON mydb.* USING 1 TO admin
```

- `AS PERMISSIVE` (default): multiple policies combine with **OR**.
- `AS RESTRICTIVE`: combine with **AND**. Combined:
  `row_is_visible = (>=1 permissive condition non-zero) AND (all restrictive conditions non-zero)`.
- Database-level (`ON db.*`) policies merge with table-level policies by the same rules.
- "Row policies only function with read-only access."
- Distributed/remote-backed tables **reject queries with `ILLEGAL_PREWHERE`** when
  policies apply — define policies on the underlying local tables instead.

## Quotas

```sql
CREATE QUOTA qB FOR INTERVAL 30 minute MAX execution_time = 0.5,
                FOR INTERVAL 5 quarter MAX queries = 321, errors = 10 TO default;
CREATE QUOTA qC KEYED BY normalized_query_hash FOR INTERVAL 1 hour MAX queries = 100 TO default;
```

Keying: `user_name | ip_address | forwarded_ip_address | client_key |
client_key,user_name | client_key,ip_address | normalized_query_hash` or `NOT KEYED`
(default). `TRACKING ONLY` measures without enforcing. XML quotas exist for self-managed
(see references) — **ClickHouse Cloud requires the DDL syntax**.

## Settings profiles and constraints

```sql
CREATE SETTINGS PROFILE max_memory_usage_profile
    SETTINGS max_memory_usage = 100000001 MIN 90000000 MAX 110000000
    TO robin;
```

Constraint keywords: `MIN`/`MAX`, `CONST`, `READONLY`, `WRITABLE`,
`CHANGEABLE_IN_READONLY`, `INHERIT 'profile'`. Violations throw an exception.
Constraints on the `default` profile become server-wide default constraints.
MergeTree setting constraints need the `merge_tree_` prefix.

Related query-permission settings: `readonly` (0 = all, 1 = read only, 2 = read +
`SET`/`CREATE TEMPORARY TABLE`; default 0) and `allow_ddl` (default 1). With
`readonly = 1` the user cannot change `readonly` or `allow_ddl` in that session.

## Network security quickstart

```xml
<https_port>8443</https_port>                      <!-- disables <http_port> -->
<tcp_port_secure>9440</tcp_port_secure>            <!-- disables <tcp_port> -->
<interserver_https_port>9010</interserver_https_port>  <!-- disables <interserver_http_port> -->
```

Replication authentication between servers — must match on all replicas:

```xml
<interserver_http_credentials>
    <user>admin</user>
    <password>111</password>
</interserver_http_credentials>
```

Full openSSL `<server>`/`<client>` blocks, verification modes, and certificate
generation are in `references/network-encryption.md`.

## Encryption at rest

Encrypted disk wraps any other disk (local, S3, HDFS); encrypts on write, decrypts on
read, transparent to users:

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

Algorithms: `AES_128_CTR` (default, 16-byte key), `AES_192_CTR` (24), `AES_256_CTR`
(32). Multiple `key_hex id="N"` entries + `<current_key_id>` give seamless key rotation.

Column encryption codecs `AES_128_GCM_SIV` / `AES_256_GCM_SIV`: place only at the END
of a codec pipeline (encrypted data does not compress), keys configured server-side in
`<encryption_codecs>`. With a fixed nonce, identical plaintext produces identical
ciphertext — an adversary reading the disk can see the equivalence.

## Named collections and query masking

```sql
CREATE NAMED COLLECTION name AS
key_1 = 'value' OVERRIDABLE,
key_2 = 'value2' NOT OVERRIDABLE,
url = 'https://connection.url/'
```

Named collections hide credentials (S3, MySQL, PostgreSQL, Kafka) from non-admin users
and prevent exposure in query logs. Requires the `named_collection_control` privilege.

`query_masking_rules` redact secrets from server logs, `system.query_log`,
`system.text_log`, `system.processes` and client-visible logs before storage:

```xml
<query_masking_rules>
    <rule>
        <name>hide SSN</name>
        <regexp>(^|\D)\d{3}-\d{2}-\d{4}($|\D)</regexp>
        <replace>000-00-0000</replace>
    </rule>
</query_masking_rules>
```

Masking rules affect logs only, not query results (OSS). For distributed queries every
server must be configured separately.

## Common pitfalls

- **Privileges are NOT automatically revoked when tables are deleted** — issue explicit
  `REVOKE ALL`.
- `GRANT ALTER ON *.*` only covers top-level `ALTER TABLE` / `ALTER VIEW`. `ALTER
  DATABASE`, `ALTER USER`, `ALTER ROLE`, `ALTER QUOTA`, `ALTER POLICY`, `ALTER PROFILE`
  must be granted individually.
- `user_name@'address'` is a **single username**; the same name with different addresses
  creates distinct accounts (possible, not recommended).
- `no_password` cannot coexist with any other auth method (also blocks
  `ALTER USER ... ADD IDENTIFIED` with `no_password`).
- Row policies on Distributed/remote tables fail with `ILLEGAL_PREWHERE`; legacy XML
  row filters are likewise incompatible with PREWHERE.
- Kerberos: only ONE `<kerberos>` section allowed (multiple sections disable auth);
  `principal` and `realm` cannot be set together; cannot combine with any other auth
  mechanism for the same user.
- `TABLE ENGINE` grants are only enforced when
  `access_control_improvements.table_engines_require_grant` is `true` (default `false`).
- ClickHouse Cloud: no `ALL` privilege, no XML quotas, no LDAP/Kerberos/SSL-certificate
  auth.
- Storing encryption keys in config files "isn't secure" — load via
  `<key_hex from_env="ENVVAR">` or symlinked config files on secure storage.
- Reissuing/revoking SSL certificates does not affect ClickHouse configuration — mapping
  is by CN/SAN string only.

For backing up access entities (users/roles/quotas exported as SQL) use the
`clickhouse-expert:backup-restore` skill. For DELETE/TTL/mutation permissions in
practice, see the `clickhouse-expert:data-management` skill.

## When to read the references

Read `references/rbac-reference.md` for the curated ~40-privilege table, full
CREATE/ALTER USER, GRANT/REVOKE, row policy, quota (SQL + XML), settings profile and
constraint grammars, `access_control_improvements` settings, SHOW statements and
access-related system tables.
Read `references/external-auth.md` for legacy users.xml authentication (password
hashes, TOTP, SSH keys, multiple auth methods, per-user networks, XML roles and row
filters) plus LDAP, Kerberos and SSL X.509 configuration.
Read `references/network-encryption.md` for secure ports, complete openSSL config,
certificate generation, interserver credential rotation, encrypted disks, encryption
codecs, named collections and query masking / data masking detail.

## Sources

- https://clickhouse.com/docs/operations/access-rights
- https://clickhouse.com/docs/reference/settings/server-settings/settings/access-control
- https://clickhouse.com/docs/sql-reference/statements/create/user
- https://clickhouse.com/docs/sql-reference/statements/alter/user
- https://clickhouse.com/docs/sql-reference/statements/create/role
- https://clickhouse.com/docs/sql-reference/statements/set-role
- https://clickhouse.com/docs/sql-reference/statements/grant
- https://clickhouse.com/docs/sql-reference/statements/revoke
- https://clickhouse.com/docs/sql-reference/statements/create/row-policy
- https://clickhouse.com/docs/sql-reference/statements/create/quota
- https://clickhouse.com/docs/operations/quotas
- https://clickhouse.com/docs/sql-reference/statements/create/settings-profile
- https://clickhouse.com/docs/operations/settings/constraints-on-settings
- https://clickhouse.com/docs/operations/settings/permissions-for-queries
- https://clickhouse.com/docs/operations/settings/settings-users
- https://clickhouse.com/docs/operations/external-authenticators/ldap
- https://clickhouse.com/docs/operations/external-authenticators/kerberos
- https://clickhouse.com/docs/operations/external-authenticators/ssl-x509
- https://clickhouse.com/docs/guides/sre/configuring-ssl
- https://clickhouse.com/docs/operations/storing-data
- https://clickhouse.com/docs/operations/named-collections
- https://clickhouse.com/docs/reference/settings/server-settings/settings/query
