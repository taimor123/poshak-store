# Migration Strategy — Poshak

How schema changes travel from idea to production without breaking a live store.

## Tooling & flow
`prisma migrate` exclusively. Flow: edit [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) → edit `schema.prisma` → `prisma migrate dev --name descriptive_name` locally → migration SQL reviewed like code (it IS code) → CI applies to a Neon preview branch + runs integration tests → merge → **CI runs `prisma migrate deploy` against prod before the app deploy** ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)).

## Rules

1. **Forward-only.** No `migrate down` in prod; a bad migration is fixed by a new forward migration. Rollback = restore from backup only in disasters ([BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md)).
2. **Expand → migrate → contract** for anything touching live data:
   - Expand: add nullable column/new table (deploy N).
   - Migrate: backfill via script/migration; app writes both when needed (deploy N or N+1).
   - Contract: enforce NOT NULL / drop old column (deploy N+2, after verification).
   Never rename in place — add new, backfill, drop old.
3. **Zero-downtime constraints:** no long table locks — `CREATE INDEX CONCURRENTLY` for indexes on populated tables (hand-edit the migration SQL; Prisma default is non-concurrent); no type changes requiring table rewrites on hot tables (Order, ProductVariant) without a maintenance-window note.
4. **Data migrations live in migrations** (SQL) when set-based and safe, or in one-shot scripts (`scripts/migrations/`) when they need app logic — scripts are idempotent, logged, and referenced in the migration's README comment.
5. **Hand-written SQL is allowed and documented:** the tsvector column + trigger, `CHECK` constraints, partial unique indexes ([INDEXING_STRATEGY.md](INDEXING_STRATEGY.md)) — each carries a comment block explaining what Prisma couldn't express.
6. Enum changes: additive is easy; removing/renaming a value follows expand-contract with a mapping script — Postgres enum removal is painful, so enums with churn-risk (courier list) are lookup tables instead.
7. Every migration PR states: lock impact, rollback plan (forward-fix description), and whether seed data changes.

## Environment discipline
- Local: `migrate dev` freely; squash noisy WIP migrations **before** merge (never after — applied history is immutable).
- Preview: Neon branch gets `migrate deploy` (same command as prod — no drift between how envs migrate).
- Prod: `migrate deploy` only from CI (no laptop-to-prod); direct (non-pooled) connection string; backup snapshot precedes any contract-phase migration.

## Drift control
CI runs `prisma migrate diff` between schema.prisma and the migration history — drift fails the build. Nobody edits the prod schema by hand, including "quick" index additions; everything is a migration.
