# Managed PostgreSQL

Managed services patch, back up, and monitor parts of the stack, but the application still owns schema design, query tuning, roles, extensions, connection management, and restore objectives.

## Responsibility And Capability Matrix

| Capability | RDS | Aurora | Cloud SQL | AlloyDB | Azure Flexible | Supabase | Neon |
|---|---|---|---|---|---|---|---|
| Superuser | No (`rds_superuser`) | No | No (`cloudsqlsuperuser`) | No | No (`azure_pg_admin`) | No (`postgres` role, limited) | No (`neon_superuser`) |
| Parameter changes | Parameter groups | Cluster + instance groups | Flags | Flags | Server parameters | Limited (dashboard/API) | Limited |
| Extensions | Allowlist per version | Allowlist | Allowlist | Allowlist | Allowlist | Curated list, many preinstalled | Allowlist |
| Logical replication out | Yes (parameter) | Yes | Yes (flag) | Yes | Yes | Yes | Yes |
| Physical replica you control | Read replicas (managed) | Readers (managed) | Read replicas | Read pools | Read replicas | No | Branches/read replicas (managed) |
| PITR window | ≤35 days | ≤35 days | ≤35 days | ≤35 days | ≤35 days | Plan-dependent | History retention, plan-dependent |
| Log access | CloudWatch/API | CloudWatch/API | Cloud Logging | Cloud Logging | Azure Monitor | Dashboard/API | Console/API |
| Query telemetry | Performance Insights | Performance Insights | Query Insights | Query/System Insights | Query Store-style Insights | pg_stat_statements + dashboard | pg_stat_statements |

Confirm specifics against current provider docs — allowlists, retention caps, and tiers change frequently.

## AWS RDS PostgreSQL

- Parameter groups: `static` parameters need a reboot; `dynamic` apply immediately. The default group is immutable — always run with a custom group so parameters can change.
- Storage: gp3/io2 volumes have provisioned IOPS/throughput; exhausted gp2 burst credits or an EBS ceiling look like database slowness with clean `pg_stat_*` output. Check CloudWatch `VolumeReadIOPS`/queue depth.
- Performance Insights is a wait-event sampler — it maps directly onto the wait-first workflow in `postgres-monitoring`.
- Multi-AZ: classic standby (invisible, failover via DNS flip, ~60-120s) or Multi-AZ DB cluster (two readable standbys, faster failover). Failover changes the endpoint's target — clients must reconnect and re-resolve DNS.
- RDS Proxy provides managed pooling with IAM auth; it is transaction-pooling-like with session pinning behaviors worth checking under prepared statements.

## Aurora PostgreSQL

- Storage is a distributed, replicated log-structured layer across 3 AZs; there are no full-page writes or conventional checkpoints, and `shared_buffers` survives restarts in some configurations. Do not tune WAL/checkpoint knobs by stock reasoning.
- Readers share the writer's storage: "replica lag" is cache-invalidation lag (typically ms), not WAL shipping — but a reader can still serve stale reads and long reader queries can conflict.
- Endpoints: cluster (writer), reader (load-balanced), custom, and instance endpoints. Failover promotes a reader in place (usually well under 60s if a reader exists).
- Fast clones and snapshot restores are copy-on-write — cheap test environments from production data.
- Billing modes (Standard vs I/O-Optimized) change whether heavy I/O workloads are economical.

## Google Cloud SQL And AlloyDB

- Cloud SQL: flags map to parameters (some require restart), extension allowlist per version, maintenance windows cause brief restarts. HA is regional: synchronous disk-level replication with automatic failover — there is no readable standby in the HA pair; use read replicas for scaling.
- Access patterns: Auth Proxy / language connectors give IAM-based, TLS-wrapped connectivity; IAM database authentication maps principals to roles.
- Query Insights provides normalized query telemetry comparable to Performance Insights.
- AlloyDB: PostgreSQL-compatible with a separated storage layer and an in-memory **columnar engine** that can transform analytic scan plans — verify plans with the columnar engine's views, not assumptions.

## Azure Database For PostgreSQL Flexible Server

- Single Server is retired; Flexible Server is the target for anything new.
- Server parameters split static/dynamic like RDS; burstable tiers (B-series) deplete CPU credits and mimic query regressions.
- Zone-redundant HA runs a synchronous standby in another zone — failover is a couple of minutes and the standby is not readable; read replicas are separate and asynchronous.
- Entra ID (AAD) auth maps identities to roles with token-based login; storage autogrow prevents disk-full outages but watch cost.
- Maintenance windows are schedulable; minor version patching causes a failover-or-restart event.

## Supabase

- A Supabase project is one PostgreSQL database wrapped with platform services: PostgREST (auto REST API), GoTrue (`auth` schema), Storage, Realtime (logical-decoding based).
- Security model is **RLS-first**: the anon/service API keys map to roles, and every exposed table needs RLS policies. A table without RLS exposed via the API is a public table.
- Do not modify `auth`/`storage`/`realtime` schemas directly; use platform APIs and migrations.
- Supavisor is the platform pooler; use the pooled connection string (port 6543, transaction mode) for serverless/app traffic and the direct string (5432) for migrations and session-dependent tooling.
- Platform migrations (CLI `supabase db push`/`migration`) are the sanctioned schema-change path in team environments.

## Neon

- Compute and storage are separated: computes autosuspend when idle (cold start latency on next connection) and resize on demand; storage is a page-server + WAL-safekeeper layer.
- Branching creates instant copy-on-write databases from any point in history — the primary tool for preview environments and safe testing; history retention drives how far PITR/branching can reach back.
- Two connection string flavors: direct and pooled (PgBouncer). Serverless drivers (HTTP/WebSocket) exist for edge runtimes.
- No superuser; extension list is curated. Long-idle connections meet autosuspend — applications must tolerate reconnects.

## Migration Notes

- Extension audit first: anything not on the target's allowlist blocks or reshapes the plan (common troublemakers: `pg_cron` availability, PostGIS versions, custom C extensions — impossible on managed).
- Collation: crossing glibc versions or glibc→ICU changes text sort order; indexes on text columns must be reindexed after restore/replication to a different OS base, or corruption-like symptoms follow.
- Logical-replication migrations: confirm the source allows `wal_level = logical` (parameter/flag), create replica identities, plan sequence synchronization (`setval`) and a verification pass (row counts, checksums via `pg_dump --schema-only` diff plus sampled data checks) before cutover.
- DMS-style services (AWS DMS, Azure DMS, GCP Database Migration Service) handle initial load + CDC but have type/LOB handling limitations — validate LOB-heavy and exotic-type tables explicitly.
- Time the cutover rehearsal: DNS/connection-string flips, pooler drain, sequence sync, and smoke tests, with a measured rollback path.
