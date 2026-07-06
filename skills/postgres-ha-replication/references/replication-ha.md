# Replication And HA

## Mode Comparison

| Dimension | Physical (streaming) | Logical (pub/sub) |
|---|---|---|
| Unit | Whole cluster, byte-identical | Selected tables/databases, row changes |
| Cross-version | Same major only | Across majors (core of low-downtime upgrades) |
| Standby usable | Read-only queries (`hot_standby`) | Fully writable (conflicts possible) |
| DDL | Replicated automatically (it's WAL) | Not replicated; coordinate manually |
| Sequences | Replicated | Not replicated (sync at cutover) |
| Large objects | Replicated | Not replicated |
| Typical use | HA, DR, read scaling | Upgrades, CDC, selective sharing, consolidation |

## Setting Up Streaming Replication

Primary: `wal_level = replica` (default), `max_wal_senders`, a replication-privileged role, and an `pg_hba.conf` `replication` entry.

```bash
# Build a standby (also creates the slot)
pg_basebackup -h primary -U replicator -D /var/lib/postgresql/data \
  -Xs -P -R --slot=standby1 --create-slot
```

`-R` writes `primary_conninfo` and `primary_slot_name` into `postgresql.auto.conf` and creates `standby.signal`. Prefer slots over `wal_keep_size`, and cap them with `max_slot_wal_keep_size`.

Monitoring queries:

```sql
-- Primary
SELECT application_name, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replay_lag,
       write_lag, flush_lag, replay_lag FROM pg_stat_replication;
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;

-- Standby
SELECT pg_is_in_recovery(),
       pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(),
       now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

## Standby Query Conflicts

Replay can require canceling standby queries (vacuum cleanup, lock conflicts, tablespace drops). Controls:

- `max_standby_streaming_delay` (default 30s): how long replay waits for conflicting queries. Longer = friendlier reads, more lag.
- `hot_standby_feedback = on`: standby exports its xmin to the primary so vacuum doesn't remove rows the standby still needs — kills cancellations but causes primary bloat under long standby queries.
- `pg_stat_database_conflicts` on the standby shows what kind of conflicts are occurring.

Reporting-heavy standbys often warrant a dedicated replica with long delay settings, separate from the HA failover target.

## Failover Procedure (native)

1. **Fence the old primary first** — stop it, block its VIP, or otherwise guarantee it cannot accept writes. Split-brain is the failure mode everything else exists to prevent.
2. Pick the most-caught-up standby: highest `pg_last_wal_receive_lsn()`.
3. Promote: `pg_ctl promote` or `SELECT pg_promote();`. The standby ends recovery and starts a new timeline.
4. Reroute clients (VIP, DNS, proxy/pooler config, or `target_session_attrs=read-write` multi-host conninfo).
5. Repoint surviving standbys at the new primary (`primary_conninfo`; `recovery_target_timeline = 'latest'` is the default).
6. Reintroduce the old primary as a standby with `pg_rewind` (requires `wal_log_hints = on` or data checksums, and the old primary shut down cleanly) or rebuild from backup.
7. Recreate replication slots and verify archiving on the new primary; pre-PG-17 physical slots do not carry over.

## Orchestrators

| Tool | Model | Notes |
|---|---|---|
| Patroni | DCS-based (etcd/Consul/K8s API) leader election; template for CloudNativePG-style operators | De facto standard; handles fencing via DCS leases, config management, switchover API; pair with HAProxy/pgbouncer or client multi-host |
| repmgr | Daemon + command suite | Simpler; witness node for quorum; weaker fencing guarantees than DCS-based designs |
| pg_auto_failover | Monitor node + keeper agents | Simple 3-node (primary/standby/monitor) formations |
| CloudNativePG / Zalando / Crunchy operators | Kubernetes operators | Manage failover, backups, and pooling declaratively in K8s |
| Cloud multi-AZ (RDS, Cloud SQL, Azure HA) | Provider-managed | Failover is a black box with published RTOs; you configure, not operate |

An orchestrator supplies the four things core PostgreSQL does not: failure detection, leader election, fencing, and client rerouting. Ad-hoc scripts that promote without fencing are the leading cause of split-brain.

## Logical Replication

```sql
-- Publisher (wal_level = logical)
CREATE PUBLICATION app_pub FOR TABLE orders, customers;   -- or FOR ALL TABLES
-- Subscriber
CREATE SUBSCRIPTION app_sub
  CONNECTION 'host=pub dbname=app user=repl'
  PUBLICATION app_pub;   -- creates a logical slot on the publisher and copies initial data
```

Operational rules:

- Tables need `REPLICA IDENTITY` (a primary key by default) for UPDATE/DELETE. `REPLICA IDENTITY FULL` works but is expensive.
- DDL does not replicate: apply schema changes on the subscriber first (additive) and coordinate.
- Adding tables to a publication requires `ALTER SUBSCRIPTION ... REFRESH PUBLICATION` on the subscriber.
- Sequences do not replicate; synchronize with `setval()` at cutover.
- Apply errors (constraint violations) stop the subscription; monitor `pg_stat_subscription` and `pg_stat_subscription_stats`, fix or skip the transaction (`ALTER SUBSCRIPTION ... SKIP` on PG 15+), and set `disable_on_error` where appropriate.
- Version highlights: row/column filters (15), apply from standby + parallel apply of large transactions (16), failover slots (17).
- The subscriber's slot on the publisher pins WAL and catalog xmin exactly like any slot — a paused subscription is a retention incident.

## DR Beyond Replication

Replication alone is not DR: it happily replicates a `DROP TABLE`. A complete posture is replication (availability) + PITR backups (mistakes) + tested runbooks (people). A delayed replica (`recovery_min_apply_delay`) gives a fast undo window for operator error but delays failover use.
