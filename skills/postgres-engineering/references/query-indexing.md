# Query And Indexing

## Reading EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, SETTINGS, VERBOSE) SELECT ...;
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) SELECT ...;   -- for tooling
```

- `ANALYZE` executes the statement. Wrap DML in `BEGIN; ... ROLLBACK;` when testing writes.
- Per-node cost is inclusive of children; find the hot node by exclusive actual time, and multiply `actual time` by `loops`.
- `BUFFERS` shows shared hit/read/dirtied/written — reads are the I/O story; `shared read` dominating means the working set misses cache.
- `SETTINGS` (PG 12+) prints non-default planner settings that shaped the plan.
- Estimated vs actual rows is the single most diagnostic pair: bad estimates cascade into wrong join strategies and orders.

### Estimate failure → fix mapping

| Failure | Fix |
|---|---|
| Stale statistics after bulk load | `ANALYZE table;` and check `autovacuum_analyze_scale_factor` for the table |
| Correlated columns (city + zip) | `CREATE STATISTICS s (dependencies) ON city, zip FROM t; ANALYZE t;` |
| Skewed values not in MCV list | `ALTER TABLE t ALTER COLUMN c SET STATISTICS 1000; ANALYZE t;` |
| GROUP BY multi-column misestimate | `CREATE STATISTICS s (ndistinct) ON a, b FROM t;` |
| Expression predicates (`lower(email)`) | Expression index (which also collects stats) or PG 14+ extended statistics on the expression |
| Parameterized generic plan gone bad | `plan_cache_mode = force_custom_plan` for the session, or rewrite; check with `EXPLAIN (GENERIC_PLAN)` on PG 16+ |

## SARGability

An index on `created_at` is unusable for `WHERE date(created_at) = '2026-07-01'` — the function wraps the column. Rewrite as a range:

```sql
WHERE created_at >= '2026-07-01' AND created_at < '2026-07-02'
```

Same trap: `WHERE id::text = ?`, `WHERE amount * 1.1 > ?`, leading-wildcard `LIKE '%x'` (needs `pg_trgm` GIN). Casts on the *parameter* side are fine.

## Index Recipes

```sql
-- Composite: equality columns first, then range/sort
CREATE INDEX ON orders (customer_id, created_at DESC);

-- Partial: hot subset only
CREATE INDEX ON jobs (created_at) WHERE status = 'pending';

-- Covering: avoid heap fetches for a hot query
CREATE INDEX ON orders (customer_id) INCLUDE (total, status);

-- Expression: makes the predicate SARGable
CREATE INDEX ON users (lower(email));

-- JSONB containment (@>, ?), smaller/faster with jsonb_path_ops for @> only
CREATE INDEX ON events USING gin (payload jsonb_path_ops);

-- Scalar inside JSONB queried with =/range: expression B-tree beats GIN
CREATE INDEX ON events (((payload->>'user_id')::bigint));

-- Trigram for LIKE '%term%' / ILIKE
CREATE EXTENSION pg_trgm;
CREATE INDEX ON products USING gin (name gin_trgm_ops);

-- Full text
CREATE INDEX ON docs USING gin (to_tsvector('english', body));

-- BRIN for big, physically time-ordered tables
CREATE INDEX ON metrics USING brin (recorded_at);

-- Production index builds: always CONCURRENTLY (no long lock; cannot run in a transaction)
CREATE INDEX CONCURRENTLY ...;
REINDEX INDEX CONCURRENTLY ...;
-- A failed CONCURRENTLY build leaves an INVALID index — drop and retry.
```

Uniqueness on large existing tables: `CREATE UNIQUE INDEX CONCURRENTLY`, then `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE USING INDEX ...`.

## Join Strategies

| Strategy | Best when | Degrades when |
|---|---|---|
| Nested Loop | Outer side small, inner side indexed | Outer misestimated small but is large |
| Hash Join | Equality join, one side fits in `work_mem` | Hash side spills to disk (`Batches > 1`) |
| Merge Join | Both sides sorted (or cheaply sortable), range joins | Sorts spill |

The planner picks by estimates — fixing a wrong join strategy almost always means fixing the row estimates that fed it, not forcing with `enable_*` flags (session-level `enable_*` is a diagnostic tool, not a fix).

## Partitioning

Declarative partitioning (range, list, hash) pays off when:

- Retention is "drop old data" — `DROP TABLE` / `DETACH PARTITION CONCURRENTLY` beats `DELETE` by orders of magnitude.
- Queries prune to a few partitions via the partition key in the predicate.
- Vacuum on one giant table can't keep up; partitions vacuum in parallel.

Rules of thumb:

- Keep partition counts moderate (hundreds, not tens of thousands); planning cost grows with partition count.
- The partition key must be in every UNIQUE/PRIMARY KEY constraint.
- Use `pg_partman` for automated partition creation/retention.
- Default partitions catch stragglers but block adding overlapping partitions later; monitor them.
- Partition-wise join/aggregate (`enable_partitionwise_join/aggregate`) are off by default; enable when joining large partitioned tables on the key.

## Schema Design Notes

- Use `bigint` (or `bigint GENERATED ALWAYS AS IDENTITY`) for surrogate keys; `int` exhaustion is a classic outage.
- `text` and `varchar(n)` perform identically; length limits are a constraint choice, not a performance one.
- Prefer `timestamptz` over `timestamp`; store UTC, render at the edge.
- `numeric` is exact but slow; use `bigint` cents for money-at-scale or `double precision` where approximation is fine.
- Foreign keys need a supporting index on the referencing side — PostgreSQL does not create one automatically (`scripts/05`).
- Wide, frequently-updated rows fight TOAST and HOT updates: updates touching indexed columns can't be HOT and amplify index churn.
- Enum types are cheap but altering them has restrictions; a lookup table or `text + CHECK` is more flexible.
