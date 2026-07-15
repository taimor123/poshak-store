# Database Architecture — Poshak

One **PostgreSQL** database, accessed exclusively through Prisma from the Next.js server. Schema detail: [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) · ERD: [ENTITY_RELATIONSHIP_DIAGRAM.md](ENTITY_RELATIONSHIP_DIAGRAM.md).

## Topology per environment

| Env | Postgres | Notes |
|---|---|---|
| Local | Docker `postgres:16` via compose | Seeded ([DEVELOPMENT_SETUP.md](../DEVOPS/DEVELOPMENT_SETUP.md)) |
| Preview | Neon branch per PR | Branched from a seeded base — real schema, throwaway data |
| Production | Neon free tier (launch) | Pooled connection string (PgBouncer) for the app; **direct string only for migrations**. Cold starts accepted at launch volume; upgrade trigger in [DATABASE_PERFORMANCE.md](../PERFORMANCE/DATABASE_PERFORMANCE.md) |

Serverless reality: many short-lived function instances → always connect through Neon's pooler; Prisma `connection_limit` kept low (per-instance 1–3); no long transactions holding pooled connections (order placement is milliseconds by design).

## Architectural decisions (and why)

1. **One database, no read replicas at launch.** Launch volume (< 100 orders/day) doesn't justify replication complexity; tag-cached reads ([CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md)) shield the DB from browse traffic anyway.
2. **Postgres does the heavy lifting:** full-text search (tsvector), the oversell guard (conditional UPDATE), monthly order-number sequences, `CHECK` constraints as invariant backstops. No Elasticsearch/Redis-as-database — fewer systems, fewer failure modes ([SEARCH_STRATEGY.md](../SEARCH_DISCOVERY/SEARCH_STRATEGY.md)).
3. **Append-only history tables** (`InventoryLedger`, `OrderEvent`): no updates/deletes ever; balance/state is derivable and auditable ([AUDIT_LOGGING.md](../SECURITY/AUDIT_LOGGING.md)).
4. **Snapshot denormalization is deliberate:** `OrderItem` copies name/price/image at placement — order history survives catalog changes; everything else stays normalized (single admin team, low write contention).
5. **Soft-delete only where history demands it** (products via ARCHIVED, images); genuine deletes for drafts; PII anonymization instead of row deletion for accounts ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)).
6. **IDs:** cuid2 strings (Prisma default) — non-guessable, sortable enough; human refs (orderNo, SKU) are separate unique display keys.
7. **Money as `Int` paisa, measurements as `Decimal(4,1)`, timestamps as `timestamptz` UTC.** No floats anywhere in the schema.

## Consistency model
- Strong consistency for money/stock/status (single DB, transactional writes via services — [BACKEND_ARCHITECTURE.md §Transactions](../BACKEND/BACKEND_ARCHITECTURE.md)).
- Eventual (≤ 60s) freshness tolerated only for cached *display* reads — never for transactional checks.
- Nightly invariant sweep: `stock == Σ ledger`, orphaned reservations, event-status parity ([INVENTORY_FLOW.md §Audit](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).

## Operational guardrails
Migrations via `prisma migrate` only ([MIGRATION_STRATEGY.md](MIGRATION_STRATEGY.md)) · indexes per [INDEXING_STRATEGY.md](INDEXING_STRATEGY.md) · access control & encryption per [DATABASE_SECURITY.md](DATABASE_SECURITY.md) · backups/PITR per [BACKUP_STRATEGY.md](../DEVOPS/BACKUP_STRATEGY.md) · slow-query watch per [DATABASE_PERFORMANCE.md](../PERFORMANCE/DATABASE_PERFORMANCE.md).
