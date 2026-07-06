# Logging And Explain

## Recommended Logging Baseline

```ini
log_min_duration_statement = 500ms   # slow-statement capture; tune to workload volume
log_lock_waits = on                  # waits longer than deadlock_timeout (1s default)
log_checkpoints = on                 # default on in PG 15+
log_autovacuum_min_duration = 10s    # expensive autovacuum runs
log_temp_files = 0                   # every spill, with size
log_connections = on                 # connection churn visibility (volume permitting)
log_line_prefix = '%m [%p] %q%u@%d app=%a '   # self-managed; managed platforms fix this
```

`log_min_duration_statement` logs statements that finish slower than the threshold; it cannot see statements still running (use `pg_stat_activity`) or ones that never finish (canceled/killed).

For retrospective analysis, pgBadger turns these logs into a report of top queries, waits, checkpoints, temp files, and connection patterns — the log-based complement to `pg_stat_statements`.

## auto_explain

Captures the actual plan of slow statements in the log — the only way to see the plan a *past* slow execution used, including parameter-specific plan choices.

```ini
session_preload_libraries = 'auto_explain'   # or shared_preload_libraries
auto_explain.log_min_duration = 1s
auto_explain.log_buffers = on
auto_explain.log_format = json
auto_explain.log_analyze = on        # real row counts/timing; adds overhead
auto_explain.sample_rate = 0.1       # sample when analyze overhead matters
auto_explain.log_nested_statements = on   # plans inside functions
```

`log_analyze = on` instruments every statement that runs (overhead applies whether or not it ends up logged); use `sample_rate` or narrow windows on busy systems. Supported on RDS, Cloud SQL, and Azure via their parameter mechanisms.

## EXPLAIN Safety

`EXPLAIN` without `ANALYZE` estimates only. `EXPLAIN ANALYZE` executes the statement. For data-changing statements, side effects happen unless wrapped:

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE ...;
ROLLBACK;
```

Prefer `EXPLAIN (ANALYZE, BUFFERS, SETTINGS)` for statements safe to run. Add `VERBOSE` when output columns, partition pruning, or function calls matter; `FORMAT JSON` for tooling. PG 16+ `EXPLAIN (GENERIC_PLAN)` shows the parameterized generic plan without executing — useful for prepared-statement plan regressions.
