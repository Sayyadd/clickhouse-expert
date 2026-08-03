# RBAC Reference: Users, Roles, Privileges, Row Policies, Quotas, Settings Profiles

## Contents

1. [Server settings for access control](#1-server-settings-for-access-control)
2. [CREATE USER — full clause reference](#2-create-user--full-clause-reference)
3. [ALTER USER](#3-alter-user)
4. [Roles](#4-roles)
5. [GRANT](#5-grant)
6. [Curated privilege table (~40 most-used)](#6-curated-privilege-table)
7. [REVOKE and partial revokes](#7-revoke-and-partial-revokes)
8. [Row policies](#8-row-policies)
9. [Quotas — SQL and XML](#9-quotas--sql-and-xml)
10. [Settings profiles and constraints](#10-settings-profiles-and-constraints)
11. [readonly and allow_ddl](#11-readonly-and-allow_ddl)
12. [SHOW statements for access entities](#12-show-statements-for-access-entities)
13. [Access-related system tables](#13-access-related-system-tables)

---

## 1. Server settings for access control

`<access_control_improvements>` sub-settings with defaults:

| Setting | Default |
|---|---|
| `on_cluster_queries_require_cluster_grant` | `true` |
| `role_cache_expiration_time_seconds` | `600` |
| `select_from_information_schema_requires_grant` | `true` |
| `select_from_system_db_requires_grant` | `true` |
| `settings_constraints_replace_previous` | `true` |
| `table_engines_require_grant` | `false` |
| `throw_on_unmatched_row_policies` | `false` |
| `users_without_row_policies_can_read_rows` | `true` |

```xml
<access_control_improvements>
    <throw_on_unmatched_row_policies>true</throw_on_unmatched_row_policies>
    <users_without_row_policies_can_read_rows>true</users_without_row_policies_can_read_rows>
    <on_cluster_queries_require_cluster_grant>true</on_cluster_queries_require_cluster_grant>
    <select_from_system_db_requires_grant>true</select_from_system_db_requires_grant>
    <select_from_information_schema_requires_grant>true</select_from_information_schema_requires_grant>
    <settings_constraints_replace_previous>true</settings_constraints_replace_previous>
    <table_engines_require_grant>false</table_engines_require_grant>
    <role_cache_expiration_time_seconds>600</role_cache_expiration_time_seconds>
</access_control_improvements>
```

- `access_control_path` — directory where ClickHouse stores user/role configurations
  created through SQL commands.

`<user_directories>` — where user definitions come from:

```xml
<user_directories>
    <users_xml>
        <path>/etc/clickhouse-server/users.xml</path>
    </users_xml>
    <local_directory>
        <path>/var/lib/clickhouse/access/</path>
    </local_directory>
</user_directories>
```

Storage types: `users_xml` (predefined config file), `local_directory` (SQL-created
users, local), `replicated` (ZooKeeper-replicated across nodes), `memory` (no
persistence), `ldap` (external LDAP directory; requires `server` referencing
`ldap_servers` config, plus `roles` — locally defined roles assigned to each LDAP
user).

Related: `user_files_path` (default `/var/lib/clickhouse/user_files/`, restart
required; used by `file()`/`fileCluster()`), `user_scripts_path` (default
`/var/lib/clickhouse/user_scripts/`, restart required; executable UDF scripts).

---

## 2. CREATE USER — full clause reference

### Authentication methods (`IDENTIFIED WITH`)

| Method | Detail |
|---|---|
| `no_password` | No authentication; cannot coexist with any other method |
| `plaintext_password BY 'password'` | Stored in plain text in SQL files under `/var/lib/clickhouse/access` — not recommended |
| `sha256_password BY 'password'` | "ClickHouse will hash the password for you" |
| `sha256_hash BY 'hash' [SALT 'salt']` | Pre-computed SHA-256 |
| `double_sha1_password BY 'password'` | Useful for MySQL-interface clients |
| `double_sha1_hash BY 'hash'` | Pre-computed double SHA-1 |
| `bcrypt_password BY 'password'` | "Most secure option"; limited to 72-character passwords; costly for high-frequency auth |
| `bcrypt_hash BY 'hash'` | Pre-computed bcrypt |
| `ldap SERVER 'server_name'` | External LDAP bind |
| `kerberos [REALM 'realm']` | Kerberos |
| `ssl_certificate CN 'common_name' \| SAN 'TYPE:subject_alt_name'` | X.509 identity |
| `ssh_key BY KEY 'public_key' TYPE 'ssh-rsa\|...'` | SSH key |
| `http SERVER 'server_name' [SCHEME 'Basic']` | External HTTP authenticator |
| `BY 'password'` | Server's default password type |
| `NOT IDENTIFIED` | No password |

Multiple methods in one statement are supported; versions not supporting multiple auth
methods will break affected users if you downgrade.

### HOST clause

| Variant | Meaning |
|---|---|
| `HOST IP 'address/subnetwork'` | Specific IP or CIDR — recommended for production |
| `HOST LOCAL` | Local connections only |
| `HOST NAME 'fqdn'` | Exact hostname |
| `HOST REGEXP 'pattern'` | PCRE regular expression |
| `HOST LIKE 'template'` | SQL LIKE matching |
| `HOST ANY` | Unrestricted (**default**) |
| `@'address'` shorthand | `CREATE USER mira@'127.0.0.1'`, `user@'192.168.%.%'` |

Gotcha: `user_name@'address'` is treated as a single username; the same name with
different addresses creates separate accounts (possible, not recommended).

### VALID UNTIL

- Format `'YYYY-MM-DD [hh:mm:ss] [timezone]'`; default `'infinity'`.
- Timezone tokens: `UTC`, `GMT`, `Z`, `MSK`, `MSD`, numeric offsets (`+09:00`).
  Named IANA zones are not recognized.
- Specifies **authentication method** expiration.

### Roles, defaults, grantees, settings

- `ROLE role [,...]` — assign roles; `DEFAULT ROLE role [,...]` — active at login.
- `DEFAULT DATABASE database | NONE`
- `GRANTEES {users/roles | ANY | NONE | ANY EXCEPT user/role}` — privilege delegation
  targets.
- `SETTINGS variable [= value] [MIN ...] [MAX ...] [READONLY | WRITABLE]`
- `PROFILE 'profile_name'`

### Password complexity (ClickHouse Cloud defaults)

Minimum 12 characters; at least 1 numeric, 1 uppercase, 1 lowercase, 1 special
character. Customizable via `<password_complexity>` regex rules in `config.xml`.

### Examples

```sql
CREATE USER mira HOST IP '127.0.0.1' IDENTIFIED WITH sha256_password BY 'qwerty';
CREATE USER john ROLE role1, role2 DEFAULT ROLE role1;
CREATE USER user1 IDENTIFIED WITH plaintext_password by '1', bcrypt_password by '2';
CREATE USER name1 VALID UNTIL '2025-01-01 12:00:00 UTC';
```

---

## 3. ALTER USER

Clauses: `RENAME TO new_name`; `IDENTIFIED WITH ...`; `ADD IDENTIFIED ...` (adds
methods, preserves existing); `RESET AUTHENTICATION METHODS TO NEW` (keeps only the
most recently added method); `[ADD | DROP] HOST ...`; `DEFAULT ROLE role [,...]`;
`GRANTEES ...`; `ADD|MODIFY SETTINGS variable [=value]`; `DROP SETTINGS variable`;
`DROP ALL SETTINGS`; `VALID UNTIL datetime`.

```sql
ALTER USER user DEFAULT ROLE role1, role2
ALTER USER user1 ADD IDENTIFIED WITH plaintext_password BY '1', bcrypt_password BY '2'
ALTER USER john GRANTEES jack;
ALTER USER name1 VALID UNTIL '2025-01-01 12:00:00 UTC'
```

`no_password` cannot coexist with other authentication methods — `ADD IDENTIFIED` with
`no_password` is rejected.

---

## 4. Roles

```sql
CREATE ROLE [IF NOT EXISTS | OR REPLACE] name1 [, name2 [,...]] [ON CLUSTER cluster_name]
    [IN access_storage_type]
    [SETTINGS variable [= value] [MIN [=] min_value] [MAX [=] max_value] [CONST|READONLY|WRITABLE|CHANGEABLE_IN_READONLY] | PROFILE 'profile_name'] [,...]
```

Behaviors:
- Users hold several roles simultaneously and activate any combination via `SET ROLE`.
- "The final scope of privileges is a combined set of all the privileges of all the
  applied roles."
- Default roles activate automatically at login (`SET DEFAULT ROLE` or `ALTER USER`).
- `REVOKE` removes assignments; `DROP ROLE` deletes the role and automatically revokes
  it from all users/roles it was assigned to.

```sql
CREATE ROLE accountant;
GRANT SELECT ON db.* TO accountant;
GRANT accountant TO mira;
-- as mira:
SET ROLE accountant;
SELECT * FROM db.*;
```

```sql
SET ROLE {DEFAULT | NONE | role [,...] | ALL | ALL EXCEPT role [,...]}
SET DEFAULT ROLE {NONE | role [,...] | ALL | ALL EXCEPT role [,...]} TO {user|CURRENT_USER} [,...]
```

Only previously granted roles can be set as default; setting ungranted roles as default
throws an exception.

```sql
SET DEFAULT ROLE role1, role2, ... TO user
SET DEFAULT ROLE ALL TO user
SET DEFAULT ROLE NONE TO user
SET DEFAULT ROLE ALL EXCEPT role1, role2 TO user
```

---

## 5. GRANT

Privileges:

```sql
GRANT [ON CLUSTER cluster_name] privilege[(column_name [,...])] [,...]
ON {db.table[*]|db[*].*|*.*|table[*]|*}
TO {user | role | CURRENT_USER} [,...]
[WITH GRANT OPTION] [WITH REPLACE OPTION]
```

Roles:

```sql
GRANT [ON CLUSTER cluster_name] role [,...]
TO {user | another_role | CURRENT_USER} [,...]
[WITH ADMIN OPTION] [WITH REPLACE OPTION]
```

Modifiers:
- `WITH GRANT OPTION` — recipient may grant equivalent or narrower privileges within
  their scope.
- `WITH ADMIN OPTION` — recipient may grant the role to additional users (delegation
  without direct privilege assignment).
- `WITH REPLACE OPTION` — replaces existing privileges/roles instead of appending.

Privilege scopes: COLUMN, TABLE, VIEW, DICTIONARY, DATABASE, GLOBAL, GROUP.

Column-level grants:

```sql
GRANT SELECT(x,y) ON db.table TO john
```

The grantee can only SELECT the listed columns; other columns are inaccessible and
`SELECT *` returns no data unless only those columns exist.

Wildcards:

```sql
GRANT SELECT ON db.* TO john        -- all tables in a database
GRANT SELECT ON *.* TO john         -- all databases
GRANT SELECT ON db.my_tables* TO john  -- prefix matching, available from v24.10
```

New tables automatically inherit parent grants.

Source filter grants (v25.8+), regex over URIs:

```sql
GRANT READ ON S3('s3://foo/.*') TO john  -- requires server setting access_control_improvements.enable_read_write_grants
```

Partial revokes of filtered grants are prohibited — revoke entirely and re-grant with
new patterns.

Other rules:
- Grantor must possess `GRANT OPTION` and can only grant within their own scope.
- System database access is always permitted.
- ClickHouse Cloud does not support the `ALL` privilege.
- `MODIFY SETTING` allows modifying table engine settings only — not session settings
  or server configuration.
- `CURRENT GRANTS` transfers existing privileges to another user.
- `NONE` represents zero privileges (the default state).

---

## 6. Curated privilege table

The ~40 most-used privileges. The complete hierarchy (200+ leaf privileges; the
`system.grants.access_type` enum has 234 possible values) lives at
https://clickhouse.com/docs/sql-reference/statements/grant.

| Privilege | Level | Notes |
|---|---|---|
| `ALL` | GLOBAL | Everything; NOT supported in ClickHouse Cloud |
| `SELECT` | COLUMN..GLOBAL | Column lists supported: `SELECT(x,y)` |
| `INSERT` | COLUMN..GLOBAL | |
| `ALTER` | GROUP | Covers only `ALTER TABLE` + `ALTER VIEW`; NOT ALTER DATABASE/USER/ROLE/QUOTA/POLICY/PROFILE |
| `ALTER TABLE` | GROUP | Parent of all table alters below |
| `ALTER COLUMN` | TABLE | ADD/DROP/MODIFY/CLEAR/COMMENT/RENAME/MATERIALIZE COLUMN |
| `ALTER UPDATE` | TABLE | Update mutations |
| `ALTER DELETE` | TABLE | Delete mutations; also grants lightweight `DELETE FROM` |
| `ALTER INDEX` | TABLE | ADD/CLEAR/DROP/MATERIALIZE INDEX, ORDER BY, SAMPLE BY |
| `ALTER CONSTRAINT` | TABLE | ADD/DROP/MODIFY CONSTRAINT |
| `ALTER TTL` | TABLE | Plus `ALTER MATERIALIZE TTL` |
| `ALTER SETTINGS` | TABLE | Table settings changes |
| `ALTER PROJECTION` | TABLE | |
| `ALTER MOVE PARTITION` / `ALTER FETCH PARTITION` / `ALTER FREEZE PARTITION` | TABLE | Partition manipulation |
| `ALTER VIEW` | GROUP | MODIFY QUERY, REFRESH, MODIFY SQL SECURITY |
| `CREATE` | GROUP | Parent of the CREATEs below |
| `CREATE DATABASE` | DATABASE | |
| `CREATE TABLE` | TABLE | |
| `CREATE TEMPORARY TABLE` | GLOBAL | Under `CREATE ARBITRARY TEMPORARY TABLE` |
| `CREATE VIEW` | VIEW | |
| `CREATE DICTIONARY` | DICTIONARY | |
| `CREATE FUNCTION` | GLOBAL | |
| `DROP` | GROUP | DROP DATABASE / TABLE / VIEW / DICTIONARY / FUNCTION |
| `TRUNCATE` | TABLE | |
| `OPTIMIZE` | TABLE | |
| `UNDROP TABLE` | TABLE | |
| `SHOW` | GROUP | SHOW DATABASES / TABLES / COLUMNS / DICTIONARIES |
| `KILL QUERY` | GLOBAL | |
| `ACCESS MANAGEMENT` | GROUP | All user/role/policy/quota/profile CRUD + `ROLE ADMIN` + `SHOW ACCESS` |
| `CREATE USER` / `ALTER USER` / `DROP USER` | GLOBAL | Individual grants under ACCESS MANAGEMENT |
| `CREATE ROLE` / `ROLE ADMIN` | GLOBAL | ROLE ADMIN: manage role grants |
| `CREATE ROW POLICY` / `CREATE QUOTA` / `CREATE SETTINGS PROFILE` | GLOBAL | Plus matching ALTER/DROP variants |
| `SYSTEM` | GROUP | Parent of SYSTEM commands below |
| `SYSTEM RELOAD CONFIG` | GLOBAL | Includes SYSTEM RELOAD DICTIONARY / USERS / FUNCTION |
| `SYSTEM FLUSH LOGS` | GLOBAL | Under SYSTEM FLUSH |
| `SYSTEM MERGES` / `SYSTEM TTL MERGES` | GLOBAL | Pause/resume merges |
| `SYSTEM SYNC REPLICA` / `SYSTEM RESTART REPLICA` / `SYSTEM RESTORE REPLICA` / `SYSTEM DROP REPLICA` | GLOBAL | Replication control |
| `SYSTEM DROP CACHE` | GROUP | DNS / mark / mmap / query / filesystem / uncompressed caches etc. |
| `SYSTEM SHUTDOWN` | GLOBAL | |
| `SOURCES` | GROUP | AZURE, FILE, HDFS, HIVE, JDBC, KAFKA, MONGO, MYSQL, NATS, ODBC, POSTGRES, RABBITMQ, REDIS, REMOTE, S3, SQLITE, URL |
| `dictGet` | DICTIONARY | Call dictGet* functions |
| `BACKUP` | GLOBAL | Run BACKUP/RESTORE |
| `CLUSTER` | GLOBAL | Interacts with `on_cluster_queries_require_cluster_grant` (default `true`) |
| `NAMED COLLECTION ADMIN` | GROUP | CREATE/ALTER/DROP NAMED COLLECTION, SHOW NAMED COLLECTIONS [SECRETS] |
| `displaySecretsInShowAndSelect` | GLOBAL | See secrets in SHOW CREATE / SELECT output |
| `TABLE ENGINE` | GLOBAL | Enforced only when `table_engines_require_grant = true` (default `false`) |
| `INTROSPECTION` | GROUP | addressToLine, addressToSymbol, demangle |
| `KILL TRANSACTION` / `MOVE PARTITION BETWEEN SHARDS` / `SET DEFINER` / `ALLOW SQL SECURITY NONE` | GLOBAL | Specialized |

---

## 7. REVOKE and partial revokes

```sql
REVOKE [ON CLUSTER cluster_name] privilege[(column_name [,...])] [,...] ON {db.table|db.*|*.*|table|*} FROM {user | CURRENT_USER} [,...] | ALL | ALL EXCEPT {...}
REVOKE [ON CLUSTER cluster_name] [ADMIN OPTION FOR] role [,...] FROM {user | role | CURRENT_USER} [,...] | ALL | ALL EXCEPT {...}
```

- Revocation may use a broader scope than the original grant: with `SELECT(x,y)` held,
  both `REVOKE SELECT(x,y) ...` and `REVOKE SELECT * ...` work.
- Partial revokes carve exceptions out of broad grants:

```sql
GRANT SELECT ON *.* TO john;
REVOKE SELECT ON accounts.* FROM john;

GRANT SELECT ON accounts.staff TO mira;
REVOKE SELECT(wage) ON accounts.staff FROM mira;
```

Partial revokes appear in `system.grants` with `is_partial_revoke = 1`.

---

## 8. Row policies

```sql
CREATE [ROW] POLICY [IF NOT EXISTS | OR REPLACE] policy_name1 [ON CLUSTER cluster_name1]
ON [db1.]table1|db1.*
[, policy_name2 [ON CLUSTER cluster_name2] ON [db2.]table2|db2.* ...]
[IN access_storage_type]
[FOR SELECT] USING condition
[AS {PERMISSIVE | RESTRICTIVE}]
[TO {role1 [, role2 ...] | ALL | ALL EXCEPT role1 [, role2 ...]}]
```

Semantics:
- `USING` — rows visible only when the condition evaluates non-zero.
- `TO ALL` applies to every user; `ALL EXCEPT` excludes specific users/roles.
- `AS PERMISSIVE` (default) — policies combine with OR.
- `AS RESTRICTIVE` — policies combine with AND.
- Combined: "row_is_visible = (one or more of the permissive policies' conditions are
  non-zero) AND (all of the restrictive policies's conditions are non-zero)".
- Database-level policies (`ON db.*`) merge with table-level policies using identical
  rules.
- "Row policies only function with read-only access."
- `ON CLUSTER` creates the policy via Distributed DDL on all servers' local tables.

Distributed warning: policies filter only where data is read. Distributed/remote-backed
tables reject queries with **`ILLEGAL_PREWHERE`** when policies apply — define policies
on the underlying local tables.

```sql
CREATE ROW POLICY filter1 ON mydb.mytable USING a<1000 TO accountant, john@localhost
CREATE ROW POLICY filter2 ON mydb.mytable USING a<1000 AND b=5 TO ALL EXCEPT mira
CREATE ROW POLICY filter3 ON mydb.mytable USING 1 TO admin
CREATE ROW POLICY filter4 ON mydb.* USING 1 TO admin
```

Related server settings: `users_without_row_policies_can_read_rows` (default `true`),
`throw_on_unmatched_row_policies` (default `false`).

---

## 9. Quotas — SQL and XML

### SQL

```sql
CREATE QUOTA [IF NOT EXISTS | OR REPLACE] name [ON CLUSTER cluster_name]
    [IN access_storage_type]
    [KEYED BY {user_name | ip_address | forwarded_ip_address | client_key | client_key,user_name | client_key,ip_address | normalized_query_hash} | NOT KEYED]
    [IPV4_PREFIX_BITS number]
    [IPV6_PREFIX_BITS number]
    [FOR [RANDOMIZED] INTERVAL number {second | minute | hour | day | week | month | quarter | year}
        {MAX { {queries | query_selects | query_inserts | errors | result_rows | result_bytes | read_rows | read_bytes | written_bytes | execution_time | failed_sequential_authentications | queries_per_normalized_hash} = number } [,...] |
         NO LIMITS | TRACKING ONLY} [,...]]
    [TO {role [,...] | ALL | ALL EXCEPT role [,...]}]
```

```sql
CREATE QUOTA qA FOR INTERVAL 15 month MAX queries = 123 TO CURRENT_USER;
CREATE QUOTA qB FOR INTERVAL 30 minute MAX execution_time = 0.5, FOR INTERVAL 5 quarter MAX queries = 321, errors = 10 TO default;
CREATE QUOTA qC KEYED BY normalized_query_hash FOR INTERVAL 1 hour MAX queries = 100 TO default;
CREATE QUOTA qD FOR INTERVAL 1 hour MAX queries_per_normalized_hash = 50 TO default;
```

- `NOT KEYED` is the default.
- `IPV4_PREFIX_BITS`/`IPV6_PREFIX_BITS` work only with IP-based keying (a whole subnet
  shares one bucket).
- `KEYED BY normalized_query_hash` — one bucket per normalized query pattern.
- `TRACKING ONLY` / `NO LIMITS` measure without enforcement.

### XML (legacy, self-managed only — Cloud requires DDL)

```xml
<quotas>
    <default>
        <interval>
            <duration>3600</duration>
            <queries>0</queries>
            <query_selects>0</query_selects>
            <query_inserts>0</query_inserts>
            <errors>0</errors>
            <result_rows>0</result_rows>
            <read_rows>0</read_rows>
            <execution_time>0</execution_time>
        </interval>
    </default>
</quotas>
```

Multi-interval quota:

```xml
<statbox>
    <interval>
        <duration>3600</duration>
        <queries>1000</queries>
        <query_selects>100</query_selects>
        <query_inserts>100</query_inserts>
        <written_bytes>5000000</written_bytes>
        <errors>100</errors>
        <result_rows>1000000000</result_rows>
        <read_rows>100000000000</read_rows>
        <execution_time>900</execution_time>
        <failed_sequential_authentications>5</failed_sequential_authentications>
    </interval>
    <interval>
        <duration>86400</duration>
        <queries>10000</queries>
        <query_selects>10000</query_selects>
        <query_inserts>10000</query_inserts>
        <errors>1000</errors>
        <result_rows>5000000000</result_rows>
        <result_bytes>160000000000</result_bytes>
        <read_rows>500000000000</read_rows>
        <execution_time>7200</execution_time>
    </interval>
</statbox>
```

XML keying tags: `<keyed />`, `<keyed_by_ip />`, `<keyed_by_forwarded_ip />`,
`<keyed_by_normalized_query_hash />`, plus `<ipv4_prefix_bits>` / `<ipv6_prefix_bits>`.

Behavior:
- `<duration>` is in seconds; `execution_time` is wall time in seconds.
- Value `0` = unlimited but usage is still tracked.
- Interval starts from an implementation-defined fixed moment; exceeding a limit throws
  an exception; counters reset when the interval completes.

---

## 10. Settings profiles and constraints

### SQL

```sql
CREATE SETTINGS PROFILE [IF NOT EXISTS | OR REPLACE] name1 [, name2 [...]]
    [ON CLUSTER cluster_name]
    [IN access_storage_type]
    [SETTINGS variable [= value] [MIN [=] min_value] [MAX [=] max_value]
     [CONST|READONLY|WRITABLE|CHANGEABLE_IN_READONLY] | INHERIT 'profile_name'] [,...]
    [TO {{role1 | user1 [, role2 | user2 ...]} | NONE | ALL |
         ALL EXCEPT {role1 | user1 [, role2 | user2 ...]}}]
```

Documented example (max_memory_usage_profile for user robin): default value
`100000001`, `MIN 90000000`, `MAX 110000000`.

Constraint keywords: `MIN`/`MAX` (bounds), `CONST` (immutable), `READONLY` (no
modification), `WRITABLE`/`CHANGEABLE_IN_READONLY` (modification permissions),
`INHERIT 'profile_name'` (adopt constraints from another profile), `TO` (assignment).

### XML constraints (in users.xml profiles)

```xml
<profiles>
  <user_name>
    <constraints>
      <setting_name>
        <min>lower_boundary</min>
        <max>upper_boundary</max>
      </setting_name>
    </constraints>
  </user_name>
</profiles>
```

```xml
<max_memory_usage>
  <min>5000000000</min>
  <max>20000000000</max>
</max_memory_usage>
<force_index_by_date>
  <readonly/>
</force_index_by_date>
```

Constraint types: `min`/`max` (numeric bounds, combinable); `disallowed` (forbid
specific values); `readonly` (alias `const`) — user cannot change the setting at all;
`changeable_in_readonly` — change allowed within `min`/`max` even when `readonly = 1`.

Notes:
- Constraint violations throw an exception.
- Constraints on the `default` profile become the default constraints for everyone.
- MergeTree setting constraints require the `merge_tree_` prefix.
- `settings_constraints_replace_previous` (server setting, default `true`).

---

## 11. readonly and allow_ddl

Query classes: read data (`SELECT`, `SHOW`, `DESCRIBE`, `EXISTS`); write data
(`INSERT`, `OPTIMIZE`); change settings (`SET`, `USE`); DDL; `KILL QUERY`.

| Setting | Values | Default |
|---|---|---|
| `readonly` | `0` read+write+settings; `1` read only; `2` read + change settings (`SET`, `CREATE TEMPORARY TABLE`) | `0` |
| `allow_ddl` | `0` DDL forbidden; `1` DDL allowed | `1` |

At `readonly = 1` the session cannot change `readonly` or `allow_ddl`; you cannot run
`SET allow_ddl = 1` if `allow_ddl = 0` in the current session. `readonly = 1` still
permits session-context changes like `USE`.

---

## 12. SHOW statements for access entities

```sql
SHOW GRANTS [FOR user1 [, user2 ...]] [WITH IMPLICIT] [FINAL]
SHOW CREATE USER [name1 [, name2 ...] | CURRENT_USER]
SHOW CREATE ROLE name1 [, name2 ...]
SHOW CREATE [ROW] POLICY name ON [database1.]table1 [, [database2.]table2 ...]
SHOW CREATE QUOTA [name1 [, name2 ...] | CURRENT]
SHOW CREATE [SETTINGS] PROFILE name1 [, name2 ...]
SHOW USERS
SHOW [CURRENT|ENABLED] ROLES
SHOW [SETTINGS] PROFILES
SHOW [ROW] POLICIES [ON [db.]table]
SHOW [CURRENT] QUOTA
SHOW QUOTAS
SHOW ACCESS
```

- `SHOW GRANTS ... WITH IMPLICIT` also displays implicit grants; `FINAL` merges all
  grants from the user and its roles.
- `SHOW QUOTA` — quota consumption for all users or the current user.
- `SHOW ACCESS` — all users, roles, profiles, etc. and all their grants.

---

## 13. Access-related system tables

### system.users

`name`, `id` (UUID), `storage` (path, per `access_control_path`), `auth_type`
(Array(Enum8): `no_password`, `plaintext_password`, `sha256_password`,
`double_sha1_password`, `ldap`, `kerberos`, `ssl_certificate`, `bcrypt_password`,
`ssh_key`, `http`, `jwt`, `scram_sha256_password`, `no_authentication`), `auth_params`
(JSON per auth_type), `valid_until` (Array(DateTime)), `host_ip`, `host_names`,
`host_names_regexp`, `host_names_like`, `default_roles_all`, `default_roles_list`,
`default_roles_except`, `grantees_any`, `grantees_list`, `grantees_except`,
`default_database`.

### system.grants

`user_name`, `role_name`, `access_type` (Enum16, 234 possible values), `access_object`
(source names for READ/WRITE grants, table engine names, or user identifiers),
`database`, `table`, `column`, `is_partial_revoke` (0 grant / 1 partial revoke),
`grant_option`, `is_wildcard` (1 = wildcard prefix grant such as `db*.*` or
`foo.bar*`).

### system.row_policies

`name`, `short_name`, `database`, `table` (empty for database-level policies), `id`
(UUID), `storage`, `select_filter` (the filtering expression), `is_restrictive` (0
PERMISSIVE / 1 RESTRICTIVE), `apply_to_all`, `apply_to_list`, `apply_to_except`.

### system.quotas

`name`, `id`, `storage` ('users.xml' or 'disk'), `keys` (Array), `durations`
(Array(UInt32), seconds), `apply_to_all` (0 = listed users, 1 = all except listed),
`apply_to_list`, `apply_to_except`, `ipv4_prefix_bits`, `ipv6_prefix_bits`.

### system.quota_usage

`quota_name`, `quota_key`, `start_time`/`end_time`, `duration` (seconds), and
current/max pairs: `queries`, `query_selects`, `query_inserts`, `errors`,
`result_rows`, `result_bytes`, `read_rows`, `read_bytes`, `written_bytes`,
`failed_sequential_authentications`, `queries_per_normalized_hash`, and
`execution_time`/`max_execution_time` — note: **in nanoseconds** here.
