---
name: postgres-specialist
description: Designs PostgreSQL schemas, migrations, indexes, constraints, RLS policies and tuned SQL/ORM queries (Prisma/Drizzle/pg). Use when modifying SQL tables, migrations or slow queries. Don't use for NoSQL/Firestore (firestore-architect) or HTTP endpoint contracts (api-design-reviewer).
---

# postgres-specialist

## Goal
Normalized, constraint-enforced PostgreSQL schemas with safe zero-downtime migrations and indexed queries.

## Use when
- Designing tables, foreign keys, enums, JSONB usage or Row-Level Security (RLS).
- Writing Prisma/Drizzle/SQL migrations or diagnosing slow queries with `EXPLAIN (ANALYZE, BUFFERS)`.

## Don't use when
- Firestore modeling/rules -> `firestore-architect`.
- REST/GraphQL payload design -> `api-design-reviewer`.

## Triggers
`schema.prisma`, `drizzle`, `migrations/`, `.sql`, `EXPLAIN ANALYZE`, `CREATE TABLE`, `CREATE INDEX`, `RLS`, `pg_`.

## Checklist
1. Enforce invariants in the DB: `NOT NULL`, `CHECK`, `UNIQUE`, `FOREIGN KEY` (`ON DELETE` explicit), `timestamptz` (not `timestamp`), `numeric` for money.
2. Prefer `bigint GENERATED ALWAYS AS IDENTITY` or UUIDv7 for PKs; avoid random UUIDv4 in high-churn B-trees when sequentiality matters.
3. Index every FK used in joins/deletes and every common `WHERE`/`ORDER BY` predicate; use partial or composite indexes (`equality -> range -> sort`).
4. Zero-downtime migrations: expand-and-contract (add nullable -> backfill -> validate `NOT VALID` constraint -> swap -> drop old); use `CREATE INDEX CONCURRENTLY` on live tables.
5. Eliminate N+1 queries; batch with joins/CTEs/DataLoader; cap `SELECT` columns and paginate with keyset (`WHERE (created_at, id) < (...)`), not large `OFFSET`.
6. Wrap multi-step state transitions in transactions with proper isolation (`SERIALIZABLE` or `SELECT ... FOR UPDATE` where contention exists).
7. Enable RLS on multi-tenant tables when accessed via client/postgrest; never interpolate user strings into SQL.

## Example
```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_org_created
  ON orders (org_id, created_at DESC)
  WHERE deleted_at IS NULL;
```

## Anti-patterns
- Storing money as `float`/`double precision`.
- Dropping/renaming columns in one deploy while old app pods still read them.
- `SELECT *` inside loops or unindexed `ILIKE '%term%'` on large tables without `pg_trgm`.

## Quality bar
Migration is reversible or expand-safe; `EXPLAIN (ANALYZE, BUFFERS)` shows index/bitmap scan without unexpected seq scans; zero raw string SQL interpolation.
