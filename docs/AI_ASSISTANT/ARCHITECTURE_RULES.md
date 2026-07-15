# Architecture Rules — Poshak

Where things live and what may touch what. The enforcement companion to [FRONTEND_ARCHITECTURE.md](../FRONTEND/FRONTEND_ARCHITECTURE.md) / [BACKEND_ARCHITECTURE.md](../BACKEND/BACKEND_ARCHITECTURE.md).

## The dependency law (lint-enforced via import boundaries)

```
app/ → components/{layout,features} → components/commerce → components/ui → lib(pure)
server edges (actions/handlers) → lib/services → prisma
```
Downward only. Features never import features. `ui/` knows no domain. Services know no HTTP/JSX. Prisma appears in services + `lib/db.ts`, nowhere else.

## Placement decision table

| You're writing… | It goes in… |
|---|---|
| Business rule / transaction / invariant | `lib/services/*` — and only there |
| Input shape/normalization | `lib/validation/*` (shared zod) |
| A mutation entry point | Server action (UI) or route handler (machines) — thin: parse → authz → service → revalidate → envelope |
| Reusable domain UI | `components/commerce/` |
| Feature-private UI/hooks | that feature's folder, unexported |
| Cross-feature hook/util | `lib/hooks` / `lib/*` (pure) |
| A new page | Route composing shells + features; near-zero own markup ([PAGE_ARCHITECTURE.md](../UX_UI/PAGE_ARCHITECTURE.md)) |
| Config value | `StoreConfig` (business) or env registry (infrastructure) — never a constant ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)) |
| External API call | An adapter module (`lib/adapters/*`) behind an interface — payment/email/sms pattern |

## Change-shape rules
1. **Schema changes:** doc first ([DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) + ERD), then migration, then code — one PR, expand/contract discipline ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md)).
2. **New invariant:** implemented exactly once in a service, DB-constraint backstopped where possible, integration-tested by racing it ([INTEGRATION_TESTING.md](../TESTING/INTEGRATION_TESTING.md)).
3. **New external service:** adapter + env rows + privacy processor row + threat-model note — four docs, one PR ([DATA_PRIVACY.md §processors](../SECURITY/DATA_PRIVACY.md)).
4. **New cache:** tag vocabulary entry in [CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md) first; keys built in services only.
5. **New route:** [ROUTING_STRUCTURE.md](../FRONTEND/ROUTING_STRUCTURE.md) tree + indexation row ([TECHNICAL_SEO.md](../SEO/TECHNICAL_SEO.md)) + authz row ([ROLE_PERMISSION_MATRIX.md](../BACKEND/ROLE_PERMISSION_MATRIX.md)).

## Anti-patterns (reject on sight)
Fat actions (business logic at the edge) · component fetching · Zustand holding server entities · duplicate sources of truth (derived state stored) · God-services (`order.service` doing inventory math directly instead of calling `inventory.adjust`) · speculative abstraction (interfaces with one implementation, except the three sanctioned adapters: payment, email, sms) · "temporary" direct-Prisma shortcuts · cross-layer reach-arounds justified by deadline.

## The simplicity ratchet
This is a two-person single-store app. Every architectural addition (queue systems, DI containers, monorepo splits, microservices, GraphQL) is rejected by default and needs a trigger metric + owner sign-off via [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md). Complexity is the debt that compounds fastest ([TECHNICAL_DEBT.md](../PROJECT_MANAGEMENT/TECHNICAL_DEBT.md)).
