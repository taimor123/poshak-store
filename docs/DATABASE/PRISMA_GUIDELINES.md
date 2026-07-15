# Prisma Guidelines — Poshak

> **Note:** the original doc-tree template named this file DRIZZLE_GUIDELINES. The decided stack ([CLAUDE.md §Stack](../../CLAUDE.md)) is **Prisma** — this doc covers the same ground for Prisma. If the ORM decision ever changes to Drizzle, replace this file and update the stack docs in one PR.

## Setup
- `prisma/schema.prisma` mirrors [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) — doc first, schema follows, drift is a review-blocker.
- Client singleton in `lib/db.ts` (global-cached in dev); `server-only` import guard; pooled URL at runtime, direct URL for migrations ([DATABASE_ARCHITECTURE.md](DATABASE_ARCHITECTURE.md)).
- Generated client is never imported outside `lib/services/**` and `lib/db.ts` — route/action code stays Prisma-free (architecture invariant #8).

## Query rules
1. **Select what you render:** every list query uses `select`/narrow `include` — no bare `findMany` dragging full rows with relations. View-model mapping happens in the service, returning DTOs ([API_DESIGN.md](../BACKEND/API_DESIGN.md)).
2. **Kill N+1 at the service:** compose one query (nested `include`/`in` batches) per view — PDP = product + variants + images + resolved chart in ≤ 2 queries ([DATABASE_PERFORMANCE.md](../PERFORMANCE/DATABASE_PERFORMANCE.md)).
3. **Transactions:** interactive `$transaction(async tx => …)` for multi-step invariants (order placement, transition+event, adjust+ledger); every step uses `tx`, never the outer client (classic leak = invariant hole). Keep transactions short — no external calls (email, Cloudinary) inside.
4. **The oversell guard is raw by design:**
   ```ts
   const n = await tx.$executeRaw`UPDATE "ProductVariant" SET stock = stock - ${qty} WHERE id = ${id} AND stock >= ${qty}`;
   if (n === 0) throw new InsufficientStockError(id);
   ```
   Tagged-template only (parameterized). The same pattern guards status transitions (`AND status = ${from}`).
5. Pagination: cursor-based (`cursor` + `take`), ordered by a unique column combo (createdAt + id tiebreaker).
6. Prisma error translation at the service boundary: `P2002` → domain conflict (e.g. IdempotentReplay on order key), `P2025` → NotFoundError — Prisma codes never escape services ([ERROR_HANDLING.md](../BACKEND/ERROR_HANDLING.md)).

## Schema conventions
- Models PascalCase singular; fields camelCase; enums SCREAMING_SNAKE values.
- Money `Int` (paisa, suffix `Paisa`), measurements `Decimal @db.Decimal(4,1)`, time `DateTime @db.Timestamptz`.
- Every model: `createdAt @default(now())`, `updatedAt @updatedAt`.
- Relations always named with explicit `@relation` when a model has two relations to the same target (Order↔User + guest fields case).
- `@@index`/`@@unique` declared in schema so migrations own indexes ([INDEXING_STRATEGY.md](INDEXING_STRATEGY.md)); the tsvector column + trigger and `CHECK (stock >= 0)` live in a hand-written migration (documented there — Prisma can't express them).

## Seeding
`prisma/seed.ts` idempotent (upserts by natural keys): admin user, size definitions, charts, attribute sets, categories, shipping zones, StoreConfig defaults, 20–30 demo products (both modes) with placeholder Cloudinary images. Demo data is tagged (`code` prefix `DEMO-`) so the prod-wipe script can remove it surgically ([IMPLEMENTATION_PLAN.md §Phase 6](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)).

## Forbidden
`prisma db push` outside local experiments · `$queryRawUnsafe` (string concat) · `deleteMany({})`-shaped unscoped writes · schema changes without a migration + doc update · reading `prisma` client in a client component (build-fails via server-only, don't try).
