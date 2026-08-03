# External Authentication and Legacy users.xml

## Contents

1. [Legacy users.xml — full template](#1-legacy-usersxml--full-template)
2. [Password hash generation](#2-password-hash-generation)
3. [TOTP, SSH keys, multiple auth methods](#3-totp-ssh-keys-multiple-auth-methods)
4. [Per-user network restrictions and XML row filters](#4-per-user-network-restrictions-and-xml-row-filters)
5. [Roles and grants in XML](#5-roles-and-grants-in-xml)
6. [LDAP](#6-ldap)
7. [Kerberos](#7-kerberos)
8. [SSL X.509 certificate authentication](#8-ssl-x509-certificate-authentication)

---

## 1. Legacy users.xml — full template

```xml
<users>
    <user_name>
        <!-- Authentication method (choose one or use auth_methods) -->
        <password></password>
        <!-- Or -->
        <password_sha256_hex></password_sha256_hex>
        <!-- Or -->
        <password_double_sha1_hex></password_double_sha1_hex>
        <!-- Or -->
        <ssh_keys>
            <ssh_key>
                <type>ssh-ed25519</type>
                <base64_key>...</base64_key>
            </ssh_key>
        </ssh_keys>

        <!-- Multiple authentication methods -->
        <auth_methods>
            <method1>
                <password></password>
            </method1>
            <method2>
                <password_sha256_hex></password_sha256_hex>
            </method2>
        </auth_methods>

        <!-- TOTP configuration -->
        <time_based_one_time_password>
            <secret>JBSWY3DPEHPK3PXP</secret>
            <period>30</period>
            <digits>6</digits>
            <algorithm>SHA1</algorithm>
        </time_based_one_time_password>

        <!-- Access and settings -->
        <access_management>0|1</access_management>
        <networks incl="networks" replace="replace"></networks>
        <profile>profile_name</profile>
        <quota>default</quota>
        <default_database>default</default_database>

        <!-- Row-level filtering -->
        <databases>
            <database_name>
                <table_name>
                    <filter>expression</filter>
                </table_name>
            </database_name>
        </databases>

        <!-- Grant privileges -->
        <grants>
            <query>GRANT SELECT ON system.*</query>
        </grants>
    </user_name>
</users>
```

Key per-user settings: `access_management` (0/1), `profile`, `quota`,
`default_database`.

---

## 2. Password hash generation

Plaintext (avoid):

```xml
<password>qwerty</password>
```

SHA-256:

```xml
<password_sha256_hex>65e84be33532fb784c48129675f9eff3a682b27168c0ea744b2cf58ee02337c5</password_sha256_hex>
```

```bash
PASSWORD=$(base64 < /dev/urandom | head -c8); echo "$PASSWORD"; echo -n "$PASSWORD" | sha256sum | tr -d '-'
```

Double SHA-1 (MySQL compatibility):

```xml
<password_double_sha1_hex>08b4a0f1de6ad37da17359e592c8d74788a83eb0</password_double_sha1_hex>
```

```bash
PASSWORD=$(base64 < /dev/urandom | head -c8); echo "$PASSWORD"; echo -n "$PASSWORD" | sha1sum | tr -d '-' | xxd -r -p | sha1sum | tr -d '-'
```

---

## 3. TOTP, SSH keys, multiple auth methods

### TOTP (RFC 6238)

Users provide `--password password+345123` or a separate `--one-time-password 345123`.

Secret generation and QR code:

```bash
base32 -w32 < /dev/urandom | head -1
qrencode -t ansiutf8 'otpauth://totp/ClickHouse?issuer=ClickHouse&secret=JBSWY3DPEHPK3PXP'
```

### SSH key auth

```xml
<ssh_key>
    <type>ssh-ed25519</type>
    <base64_key>AAAAC3NzaC1lZDI1NTE5AAAAIDNf0r6vRl24Ix3tv2IgPmNPO2ATa2krvt80DdcTatLj</base64_key>
</ssh_key>
```

Supported types: `ssh-ed25519`, `ssh-rsa`, `ecdsa-sha2-nistp256`.

### Multiple auth methods

```xml
<auth_methods>
    <primary>
        <password>plaintext_pass</password>
    </primary>
    <secondary>
        <password_sha256_hex>...</password_sha256_hex>
    </secondary>
    <ldap_auth>
        <ldap>
            <server>ldap_server</server>
        </ldap>
    </ldap_auth>
</auth_methods>
```

Supported `auth_methods` types: `password`, `password_sha256_hex`,
`password_scram_sha256_hex`, `password_double_sha1_hex`, `ldap`, `kerberos`,
`ssl_certificates`, `ssh_keys`, `http_authentication`.

---

## 4. Per-user network restrictions and XML row filters

```xml
<networks>
    <ip>213.180.204.3</ip>
    <ip>10.0.0.1/8</ip>
    <ip>::1</ip>
    <host>example01.host.ru</host>
    <host_regexp>^example\d\d-\d\d-\d\.host\.ru$</host_regexp>
</networks>
```

Allow all networks (insecure without a firewall): `<ip>::/0</ip>`.
Localhost only: `<ip>::1</ip>` + `<ip>127.0.0.1</ip>`.

Legacy row-level filters (predecessor of SQL row policies):

```xml
<databases>
    <database_name>
        <table1>
            <filter>id = 1000</filter>
        </table1>
    </database_name>
</databases>
```

Filter expressions must produce `UInt8`; XML filters are **incompatible with
PREWHERE** operations.

---

## 5. Roles and grants in XML

```xml
<roles>
    <test_role>
        <grants>
            <query>GRANT SHOW ON *.*</query>
            <query>REVOKE SHOW ON system.*</query>
            <query>GRANT CREATE ON *.* WITH GRANT OPTION</query>
        </grants>
    </test_role>
</roles>
```

Grant a role to a user in XML:

```xml
<users>
    <user_name>
        <grants>
            <query>GRANT test_role</query>
        </grants>
    </user_name>
</users>
```

---

## 6. LDAP

Not supported in ClickHouse Cloud.

### Server definition (`<ldap_servers>` in config.xml)

Each server needs a unique name. Parameters:

| Parameter | Detail |
|---|---|
| `host` | LDAP hostname or IP (**mandatory**) |
| `port` | Default **636** (TLS) or **389** (plain) |
| `bind_dn` | DN template with `{user_name}` placeholder substitution |
| `verification_cooldown` | Auth caching period in seconds; `0` disables caching |
| `enable_tls` | `yes` (LDAPS), `no` (plain), `starttls` (legacy StartTLS) |
| `tls_minimum_protocol_version` | Default `tls1.2` |
| `tls_require_cert` | `never`, `allow`, `try`, `demand` (default `demand`) |
| `tls_cert_file`, `tls_key_file`, `tls_ca_cert_file`, `tls_ca_cert_dir` | TLS material |
| `tls_cipher_suite` | OpenSSL notation |
| `follow_referrals` | Boolean |
| `search_limit` | Max search results, default **256** |

Optional `<user_dn_detection>` (Active Directory scenarios): `base_dn` (template with
`{user_name}`/`{bind_dn}`), `search_filter` (XML-escaped LDAP filter), `scope`
(`base`, `one_level`, `children`, `subtree`).

### Mode 1 — external authenticator for locally defined users

Users exist locally (users.xml or SQL) but authenticate via LDAP "simple bind" using
the `bind_dn` template.

```xml
<my_user>
    <ldap>
        <server>my_ldap_server</server>
    </ldap>
</my_user>
```

```sql
CREATE USER my_user IDENTIFIED WITH ldap SERVER 'my_ldap_server';
```

### Mode 2 — LDAP external user directory

Undefined users authenticate against LDAP with no local definition. Configured in
`<user_directories>` of config.xml. Parameters: `server` (referenced LDAP server name,
**mandatory**) and `roles` (locally defined roles assigned to all LDAP users).

`<role_mapping>` subsection for dynamic role assignment from LDAP search results (search `scope` defaults to `subtree`):

| Parameter | Detail |
|---|---|
| `base_dn` | Search base; `{user_name}`, `{bind_dn}`, `{user_dn}` substitution |
| `search_filter` | XML-escaped LDAP filter, same placeholders |
| `scope` | `base`, `one_level`, `children`, `subtree` |
| `attribute` | LDAP attribute to extract; default **`cn`** |
| `prefix` | String stripped from results before treating them as ClickHouse role names |

Multiple `role_mapping` sections may coexist in one `ldap` directory entry.

---

## 7. Kerberos

Not supported in ClickHouse Cloud.

config.xml parameters (all optional):
- `principal` — canonical service principal name acquired and used when accepting
  security contexts
- `realm` — restrict authentication to requests whose initiator's realm matches
- `keytab` — path to service keytab file (or set the `KRB5_KTNAME` environment
  variable)

```xml
<clickhouse>
    <kerberos />
</clickhouse>
```

```xml
<kerberos>
    <principal>HTTP/clickhouse.example.com@EXAMPLE.COM</principal>
</kerberos>
```

```xml
<kerberos>
    <realm>EXAMPLE.COM</realm>
</kerberos>
```

Per user (users.xml):

```xml
<users>
    <my_user>
        <kerberos>
            <realm>EXAMPLE.COM</realm>
        </kerberos>
    </my_user>
</users>
```

SQL:

```sql
CREATE USER my_user IDENTIFIED WITH kerberos REALM 'EXAMPLE.COM'
CREATE USER my_user IDENTIFIED WITH kerberos
```

Limitations:
- Only ONE `<kerberos>` section permitted — multiple sections disable authentication.
- `principal` and `realm` cannot be specified at the same time.
- GSS-SPNEGO works **exclusively with HTTP requests**.
- Works only as an external authenticator for users already defined in users.xml or
  access control paths.
- Kerberos cannot be combined with any other authentication mechanism for the same
  user — the presence of a password section alongside forces shutdown.

---

## 8. SSL X.509 certificate authentication

Not supported in ClickHouse Cloud. Requires openSSL `verificationMode` = `strict`
(mandatory certificate validation for incoming connections). Users are identified by
the certificate's `Common Name` or `subjectAltName extension` field; one wildcard `*`
is supported (e.g. `URI:spiffe://foo.com/*/bar`).

users.xml mapping:

```xml
<users>
    <user_name_1>
        <ssl_certificates>
            <common_name>host.domain.com:example_user</common_name>
        </ssl_certificates>
    </user_name_1>
    <user_name_2>
        <ssl_certificates>
            <subject_alt_name>DNS:host.domain.com</subject_alt_name>
        </ssl_certificates>
    </user_name_2>
</users>
```

Notes:
- Reissuing/revoking certificates does not affect ClickHouse configuration — the
  mapping is by name string.
- `caConfig` must be properly configured for SSL chain-of-trust validation.
- Works across `https`, `native`, `mysql`, and `postgresql` interfaces.

### Practical workflow

CSR and signing:

```bash
openssl req -newkey rsa:2048 -nodes -subj "/CN=<my_host>:<my_user>" \
  -keyout <my_cert_name>.key -out <my_cert_name>.csr
openssl x509 -req -in <my_cert_name>.csr -out <my_cert_name>.crt
```

User creation:

```sql
CREATE USER cert_user IDENTIFIED WITH ssl_certificate CN 'chnode1.marsnet.local:cert_user';
GRANT ALL ON *.* TO cert_user WITH GRANT OPTION;
```

clickhouse-client config:

```xml
<openSSL>
    <client>
        <certificateFile>my_cert_name.crt</certificateFile>
        <privateKeyFile>my_cert_name.key</privateKeyFile>
        <caConfig>my_ca_cert.crt</caConfig>
    </client>
</openSSL>
```

HTTP test with curl:

```bash
echo 'SHOW TABLES' | curl 'https://chnode1:8443' \
  --cert chnode1_cert_user.crt --key chnode1_cert_user.key \
  --cacert marsnet_ca.crt \
  -H "X-ClickHouse-SSL-Certificate-Auth: on" \
  -H "X-ClickHouse-User: cert_user" --data-binary @-
```
