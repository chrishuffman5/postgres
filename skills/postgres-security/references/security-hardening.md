# Security Hardening

## Role Architecture Pattern

Three role functions, kept separate:

```sql
-- Owner role: owns schema/objects, used only by migrations
CREATE ROLE app_owner NOLOGIN;
-- Privilege group roles
CREATE ROLE app_readwrite NOLOGIN;
CREATE ROLE app_readonly NOLOGIN;
-- Login roles join groups; they own nothing
CREATE ROLE app_service LOGIN PASSWORD '...' IN ROLE app_readwrite;
CREATE ROLE analyst_jane LOGIN IN ROLE app_readonly;

GRANT USAGE ON SCHEMA app TO app_readonly, app_readwrite;
-- Existing objects
GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_readonly;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_readwrite;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA app TO app_readwrite;

-- Future objects: defined FOR the creating role (the migration owner)
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT ON TABLES TO app_readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_readwrite;
```

Offboarding/rotation then touches only login roles. Audit membership with `\du+` or `pg_auth_members`.

### Risky attributes to audit

`SUPERUSER`, `CREATEROLE`, `CREATEDB`, `REPLICATION`, `BYPASSRLS`, membership in `pg_execute_server_program` / `pg_read_server_files` / `pg_write_server_files` (each is effectively host access), and `rolvaliduntil` on service accounts.

## pg_hba.conf

First matching line wins. Order from most to least specific, end with rejections:

```
# TYPE   DATABASE  USER         ADDRESS         METHOD
local    all       postgres                     peer
hostssl  app       app_service  10.0.1.0/24     scram-sha-256
hostssl  all       all          10.0.0.0/8      scram-sha-256
host     all       all          0.0.0.0/0       reject
```

- `hostssl` requires TLS; a plain `host` line permits cleartext. `hostnossl` exists mainly to reject.
- Reload with `SELECT pg_reload_conf();` and verify with `pg_hba_file_rules` (an `error` column flags bad lines that silently fell back).
- `listen_addresses` should be as narrow as the topology allows; the network layer (security groups, firewalls) is the first gate, HBA the second.

## TLS

```ini
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'         # 0600, owned by postgres
ssl_ca_file = 'root.crt'            # to verify client certs
ssl_min_protocol_version = 'TLSv1.2'
```

Server-side `ssl = on` only *offers* TLS. Enforce with `hostssl`-only rules. Clients must use `sslmode=verify-full` (host name checked against cert) to prevent MITM — `require` encrypts but does not authenticate the server. For mutual TLS, add `clientcert=verify-full` to HBA lines. Check live sessions in `pg_stat_ssl`.

## Row-Level Security

```sql
ALTER TABLE tenant_data ENABLE ROW LEVEL SECURITY;
ALTER TABLE tenant_data FORCE ROW LEVEL SECURITY;   -- apply to the owner too

CREATE POLICY tenant_isolation ON tenant_data
  USING (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

- `USING` filters visible rows; `WITH CHECK` constrains written rows. A policy without `WITH CHECK` reuses `USING` — verify that is intended for INSERT/UPDATE.
- Multiple permissive policies OR together; use `AS RESTRICTIVE` policies to AND.
- Bypasses: superuser, `BYPASSRLS` roles, and table owners (unless `FORCE`). Test as the application role.
- Session-variable tenancy (`current_setting`) requires the pooler to reset state per transaction (`SET LOCAL` inside the transaction is the safe form); the second argument `true` makes a missing setting return NULL (rows hidden — fail closed) instead of erroring.
- Performance: policies run per-row; policies containing subqueries can devastate plans. Prefer leakproof-friendly, indexable predicates and check plans with RLS active.

## SECURITY DEFINER Safely

```sql
CREATE FUNCTION admin.reset_counter(id bigint) RETURNS void
LANGUAGE sql SECURITY DEFINER
SET search_path = pg_catalog, pg_temp     -- mandatory hygiene
AS $$ ... $$;

REVOKE EXECUTE ON FUNCTION admin.reset_counter FROM PUBLIC;
GRANT EXECUTE ON FUNCTION admin.reset_counter TO app_service;
```

Without the pinned `search_path`, a caller who can create objects in an earlier schema can shadow tables/operators and run code as the definer. Remember `EXECUTE` is granted to `PUBLIC` by default on new functions — revoke it for anything privileged. `SECURITY INVOKER` views (PG 15+) close the analogous view-owner loophole.

## Auditing With pgaudit

```ini
shared_preload_libraries = 'pgaudit'
pgaudit.log = 'ddl, role, write'      # classes: read, write, function, role, ddl, misc, all
pgaudit.log_relation = on
pgaudit.log_parameter = off           # parameters may contain sensitive data
```

- Session logging covers classes globally; object logging (grant SELECT to a dedicated `pgaudit.role` on specific tables) targets sensitive tables without drowning in volume.
- `pgaudit.log = 'all'` on a busy OLTP system is an outage-by-logging risk; scope it.
- Managed platforms support pgaudit via their extension mechanisms (RDS parameter group, Cloud SQL flags, Azure server parameters).
- Native fallbacks: `log_connections`, `log_disconnections`, `log_statement = 'ddl'`.

## Encryption At Rest And Secrets

- PostgreSQL core has no TDE; at-rest encryption comes from the platform: LUKS/dm-crypt, filesystem, or cloud volume/KMS encryption (default on most managed tiers).
- Column-level: `pgcrypto` (`pgp_sym_encrypt`) with keys held in the application/KMS — never in the same database; note indexes on encrypted values only support equality via deterministic schemes with leak tradeoffs.
- Password/secret hygiene: `\password` (sends pre-hashed), never `ALTER ROLE ... PASSWORD 'x'` through logged channels; `.pgpass`/service files at 0600; prefer IAM/cert/managed identities over static passwords where the platform allows.

## Hardening Checklist

1. `password_encryption = scram-sha-256`; no `md5` or `trust` HBA entries; re-hashed legacy passwords.
2. HBA ordered, TLS-only (`hostssl`) for non-local traffic, ending in reject; `pg_hba_file_rules` clean.
3. TLS with `verify-full` clients; keys 0600; minimum TLS 1.2.
4. `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` (pre-15 clusters) and `REVOKE ALL ON DATABASE app FROM PUBLIC;`.
5. Role trinity in place: owners NOLOGIN, groups hold grants, logins hold membership only; no app role with SUPERUSER/CREATEROLE/BYPASSRLS.
6. Default privileges defined for every role that runs migrations.
7. SECURITY DEFINER functions have pinned `search_path` and revoked PUBLIC execute (`scripts/06`).
8. RLS enabled + FORCE on multi-tenant tables, tested as the app role, pooler state-reset verified.
9. pgaudit (or provider audit) covering DDL and role changes at minimum; logs shipped off-host.
10. Monitoring role uses `pg_monitor`, not superuser; backups run as a dedicated role.
