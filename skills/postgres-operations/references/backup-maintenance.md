# Backup And Maintenance

## Backup Method Matrix

| Method | Type | Scope | PITR | Cross-version restore | Notes |
|---|---|---|---|---|---|
| `pg_dump` | Logical | One database | No | Yes (restore into same or newer major) | Custom (`-Fc`) or directory (`-Fd`) format enables parallel restore and selective objects |
| `pg_dumpall` | Logical | Cluster (plain SQL only) | No | Yes | Use `--globals-only` for roles/tablespaces alongside per-database `pg_dump` |
| `pg_basebackup` | Physical | Cluster | With WAL archiving | No (same major, same architecture) | Simple, single full copy; no incrementals before PG 17 |
| pgBackRest | Physical | Cluster | Yes | No | Full/differential/incremental, parallel, compression, encryption, S3/Azure/GCS repositories, delta restore |
| Barman | Physical | Cluster | Yes | No | Streaming or rsync modes, retention policies |
| Filesystem/volume snapshot | Physical | Cluster | With WAL archiving | No | Must be atomic across all volumes (data + WAL) or coordinated with `pg_backup_start`/`pg_backup_stop` |
| Provider automated backup (RDS, Cloud SQL, Azure) | Physical (managed) | Instance | Yes, within retention window | No | Retention max typically 35 days; use logical exports for portability |

## Common Commands

```bash
# Logical dump, custom format, parallel-restorable
pg_dump -Fc -f app.dump -d appdb
pg_dump -Fd -j 4 -f app_dir_dump -d appdb          # directory format, 4 parallel workers

# Roles and tablespaces (pg_dump never includes them)
pg_dumpall --globals-only > globals.sql

# Restore
pg_restore -d appdb -j 4 app.dump                   # parallel restore
pg_restore -d appdb --clean --if-exists app.dump    # drop and recreate objects
pg_restore -l app.dump                              # list contents; edit list + -L for selective restore

# Physical base backup
pg_basebackup -D /backup/base -Ft -z -Xs -P         # tar, gzip, stream WAL, progress
pg_basebackup --incremental=path/to/manifest ...    # PG 17+ incremental

# pgBackRest typical cycle
pgbackrest --stanza=main backup --type=full
pgbackrest --stanza=main backup --type=incr
pgbackrest --stanza=main restore --type=time "--target=2026-07-01 12:00:00+00"
```

## PITR Workflow

1. Continuous archiving must already be in place: `archive_mode = on` and a tested `archive_command` (or `archive_library`, or streaming to a backup tool).
2. Restore the most recent base backup taken before the target time into a clean data directory.
3. Configure recovery: `restore_command` in `postgresql.conf`, plus a target such as `recovery_target_time`, `recovery_target_lsn`, or `recovery_target_name`.
4. Create `recovery.signal` in the data directory and start the server.
5. PostgreSQL replays WAL to the target and pauses (`recovery_target_action = 'pause'` by default). Verify data, then `SELECT pg_wal_replay_resume();` to promote.
6. After promotion the cluster is on a new timeline; old standbys and archives from the prior timeline need attention.

Monitor archiving health continuously: `pg_stat_archiver` failures mean the PITR chain is broken even if base backups succeed.

## Vacuum Internals Worth Knowing

- Regular `VACUUM` removes dead tuples and updates the free space map; it does not return space to the OS except from trailing empty pages.
- `VACUUM (ANALYZE)` also refreshes planner statistics; autovacuum handles both via separate thresholds.
- Freezing rewrites old XIDs as frozen so the 32-bit XID space can wrap safely. Aggressive (anti-wraparound) vacuum triggers at `autovacuum_freeze_max_age` (default 200M) and cannot be canceled by lock conflicts the way normal autovacuum can.
- `VACUUM FULL` rewrites the table under `ACCESS EXCLUSIVE`; `pg_repack` achieves the same result with only brief locks.
- PG 14+ has an emergency "failsafe" (`vacuum_failsafe_age`, default 1.6B) that skips index vacuuming and cost delays to freeze as fast as possible.

## Autovacuum Tuning Playbook

Global defaults are sized for small tables. A 500M-row table with the default `autovacuum_vacuum_scale_factor = 0.2` waits for 100M dead tuples.

```sql
-- Per-table override for large/high-churn tables
ALTER TABLE big_table SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_cost_limit = 2000
);
```

- Throughput: raise `autovacuum_vacuum_cost_limit` (or lower `autovacuum_vacuum_cost_delay`, default 2ms) before adding workers; workers share the cost budget.
- Workers: raise `autovacuum_naptime`-driven coverage with more `autovacuum_max_workers` only when all workers are consistently busy (requires restart).
- Memory: `maintenance_work_mem` / `autovacuum_work_mem` bounds dead-tuple tracking; too small forces multiple index passes (much less of an issue on PG 17+ with the new TID store).
- Insert-only tables: PG 13+ triggers autovacuum on inserts (`autovacuum_vacuum_insert_scale_factor`) to freeze pages and maintain visibility maps for index-only scans.

## Wraparound Emergency Response

When `age(datfrozenxid)` approaches 2 billion (warnings in logs, or the cluster refuses new XIDs):

1. Do not restart in a loop; find and stop the vacuum blockers (long transactions, prepared transactions, abandoned slots).
2. Run `VACUUM FREEZE` on the tables with the highest `age(relfrozenxid)` first (single-user mode is no longer required or recommended on supported versions).
3. Watch progress with `pg_stat_progress_vacuum`.
4. Afterward, fix the cause: autovacuum starvation, cost limits too low, a table that was `autovacuum_enabled = off`, or an xmin holder.

## Bloat Remediation Ladder

1. Fix the cause (xmin horizon, autovacuum starvation) — otherwise bloat returns.
2. Let plain `VACUUM` reclaim internal free space; table size stops growing and gets reused.
3. `REINDEX CONCURRENTLY` for index bloat (PG 12+).
4. `pg_repack` for table bloat needing an online rewrite.
5. `VACUUM FULL` only with an accepted maintenance window.

## Upgrade Paths

| Path | Downtime | Notes |
|---|---|---|
| Minor version (e.g. 16.3 → 16.4) | Restart only | Replace binaries, restart; read release notes for rare post-update steps |
| `pg_upgrade --link` | Minutes | Same host, hard links; fast but old cluster unusable after new one starts. Always run `--check` first; run `vacuumdb --all --analyze-in-stages` after (PG 18 preserves statistics) |
| `pg_upgrade` (copy) or dump/restore | Hours+ | Safer rollback, needs 2x space or full reload time |
| Logical replication cutover | Near-zero | Old and new clusters run in parallel; sequences must be synchronized manually at cutover; DDL is not replicated |
| Managed in-place upgrade | Provider-defined | Snapshot-based rollback; check extension and parameter compatibility first |

Extension compatibility is the most common upgrade blocker: confirm every extension has a build for the target major version before scheduling.
