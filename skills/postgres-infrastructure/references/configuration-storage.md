# Configuration And Storage

## Where Settings Come From

Precedence (later wins): compiled default → `postgresql.conf` → included files → `postgresql.auto.conf` (written by `ALTER SYSTEM`) → command line → per-database/per-role (`ALTER DATABASE/ROLE ... SET`) → session `SET`.

```sql
SELECT name, setting, unit, source, sourcefile, context, pending_restart
FROM pg_settings WHERE source <> 'default' ORDER BY name;

SELECT * FROM pg_file_settings WHERE error IS NOT NULL;  -- config file problems before reload
```

`context` tells you what a change requires: `postmaster` = restart, `sighup` = `pg_reload_conf()`, `superuser`/`user` = settable per session.

## OLTP Starting Template (dedicated 8-core / 32GB / SSD host)

```ini
shared_buffers = 8GB
effective_cache_size = 24GB
work_mem = 32MB
maintenance_work_mem = 1GB
max_connections = 200                # with PgBouncer in front
random_page_cost = 1.1               # SSD/NVMe
effective_io_concurrency = 200       # SSD/NVMe
max_wal_size = 8GB
checkpoint_timeout = 20min
checkpoint_completion_target = 0.9
wal_compression = on
max_worker_processes = 8
max_parallel_workers = 8
max_parallel_workers_per_gather = 2
log_min_duration_statement = 500ms
log_temp_files = 0
log_lock_waits = on
log_checkpoints = on                 # default on in PG 15+
```

Scale proportionally, then correct from evidence: temp files → `work_mem`; requested checkpoints → `max_wal_size`; sustained connection saturation → pooling, not `max_connections`.

Analytics leans differently: fewer, larger sessions; much higher `work_mem`; more parallel workers per gather; consider `max_parallel_maintenance_workers` for index builds.

## Parallel Query Knobs

`max_parallel_workers_per_gather` sets per-query fan-out, bounded by `max_parallel_workers`, bounded by `max_worker_processes` (restart). Each worker gets its own `work_mem` allowance. Tables smaller than `min_parallel_table_scan_size` (8MB) won't parallelize. JIT (`jit = on` by default) helps long analytic queries and can add noticeable planning/compile overhead to short ones — disable per-role for OLTP-only applications if profiles show it.

## Storage

- `random_page_cost = 1.1` (near `seq_page_cost`) on SSD/NVMe and most cloud block storage; the 4.0 default models spinning disks and biases the planner against index scans.
- Separate WAL onto its own volume when commit latency matters — WAL is sequential fsync-bound, data files are random.
- Filesystem: ext4 or xfs, `noatime`. Never disable fsync or use volatile write caches without battery backing.
- Cloud block storage: IOPS/throughput are usually provisioned attributes of the volume, not the instance; burst credits running out looks exactly like a database regression (check provider metrics).
- Data checksums (`initdb --data-checksums` or the cloud default) detect silent corruption cheaply; verify with `pg_checksums --check` offline.
- Tablespaces relocate objects across volumes; on managed services they are generally unavailable or pointless.

## Linux Host Settings

```bash
vm.swappiness = 1-10
vm.overcommit_memory = 2             # dedicated DB host; prevents OOM-kill surprises
vm.nr_hugepages = <sized for shared_buffers>   # with huge_pages = try/on
# Transparent huge pages: set to madvise/never for older kernels; THP defrag stalls hurt
```

Use `pg_test_fsync` to measure the true fsync ceiling; commit rate cannot exceed it (per synchronous commit).

## Containers And Kubernetes

- Set container memory limits with full awareness of the memory model: `shared_buffers` + page cache + per-backend memory all count against the cgroup. The OOM killer SIGKILLs a backend → postmaster restarts everything (crash recovery).
- Use an operator (CloudNativePG, Zalando, Crunchy) rather than a bare StatefulSet: they handle failover, backups, pooling, and safe rolling changes.
- Probes: liveness probes should be cheap process checks (`pg_isready`), not queries; an overloaded database that gets restarted becomes a crash-recovery loop.
- Storage class latency dominates: local NVMe vs network-attached is often 10x on fsync. Run `pg_test_fsync` inside the pod during evaluation.
- `shared_buffers` above ~25% of the container limit is dangerous; leave real headroom for backends.

## PgBouncer Pooling Modes

| Mode | Backend held for | Breaks | Use |
|---|---|---|---|
| session | Client connection lifetime | Nothing | Legacy apps needing session features; least benefit |
| transaction | One transaction | Session `SET`, advisory locks, `LISTEN/NOTIFY`, named prepared statements (unless PgBouncer ≥1.21 `max_prepared_statements`) | Default choice for web/OLTP |
| statement | One statement | Multi-statement transactions | Rare; autocommit-only workloads |

Sizing: `default_pool_size` ≈ active backends the server can actually serve (few × cores); `max_client_conn` absorbs the application-side fan-out. Run PgBouncer close to the app or as a sidecar; it is single-threaded per process — use multiple processes (`so_reuseport`) for very high throughput.

## Extension Loading

`shared_preload_libraries` (restart required) is needed by extensions that hook into shared memory: `pg_stat_statements`, `auto_explain`, `pgaudit`, `pg_cron`, `timescaledb`, `citus`. `CREATE EXTENSION` then activates the SQL surface per database. `session_preload_libraries` can load some (e.g. `auto_explain`) without a restart.
