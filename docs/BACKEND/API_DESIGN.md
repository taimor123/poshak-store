# API Design — Poshak

Design principles for the server surface. The concrete inventory lives in [API_ENDPOINTS.md](API_ENDPOINTS.md); this doc is *how* endpoints/actions are shaped.

## Surface split (deliberate, minimal)

| Consumer | Mechanism |
|---|---|
| Our own UI (reads) | Server components → services directly (no HTTP hop) |
| Our own UI (writes) | Server actions (typed, co-located) |
| Machines (gateway webhooks, cron, health, feeds) | HTTP route handlers under `/api` |

There is **no general-purpose public REST API in v1** — no mobile app or third party consumes us. Building one "just in case" is scope creep; when one is needed, it wraps the same services.

## Server-action design rules
1. **One action = one business intent**, named as verbs: `placeOrder`, `cancelOrder`, `adjustStock`. No CRUD-generic `updateX(payload)` where payload smuggles intents.
2. Uniform envelope: `ActionResult<T> = { ok:true, data } | { ok:false, error:{ code, message, fieldErrors? } }` — codes from the shared enum ([ERROR_HANDLING.md](ERROR_HANDLING.md)).
3. Sequence: zod parse → authz → service → revalidateTag → envelope. Nothing else lives in the action body ([NEXTJS_GUIDELINES.md §Server actions](../FRONTEND/NEXTJS_GUIDELINES.md)).
4. Inputs/outputs are DTOs, not Prisma entities — services map internal models to view models; schema changes don't ripple into components.
5. Pagination: cursor-based everywhere (`{ items, nextCursor }`); no offset pagination (skews under concurrent writes).
6. Idempotency where retry is possible: `placeOrder` (client key), webhook handlers (providerRef), cron jobs (state-checked).

## Route-handler rules (the `/api` surface)
- Machine auth per route: webhook = signature; cron = secret header; health = public. No session-cookie routes under `/api` (that's what actions are for).
- Raw-body handling for webhook signature verification (no body parsing before verify).
- Responses: JSON, correct status codes (200 idempotent-ack for webhooks even on replay; 4xx only for genuinely bad requests — gateways retry on 5xx, so never 500 on business-level rejects).
- Versioning: none needed for internal cron/health; the webhook contract is pinned per provider adapter — a provider change is a new adapter, not a versioned endpoint.

## Naming & conventions
- Money fields end in `Paisa` (`totalPaisa`) — the unit is in the name, mixups become visible.
- Timestamps end in `At`, UTC ISO strings across boundaries.
- Enums are SCREAMING_SNAKE strings matching Prisma enums exactly — one vocabulary from DB to UI ([DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md)).
- IDs are opaque strings; order numbers (`PSK-…`) are display/reference keys, never primary keys in joins.

## Contract stability
Actions deploy atomically with their callers — refactor freely. The stable contracts requiring coordination: webhook endpoint shape, cron paths, guest-token URL format (lives in sent emails — changing it breaks old links; keep a legacy resolver if ever rotated).
