# Caching Strategy — Poshak

Every cache layer, its policy, and its invalidation path. The invariant: **stale display is tolerable, stale transactions are impossible** — placement/payment/stock checks always hit the database ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).

## The layers (outside → in)

| Layer | What | Policy | Invalidation |
|---|---|---|---|
| Browser | Hashed static assets | 1y immutable | New hash = new URL |
| Browser | HTML | `no-cache` (revalidate with edge) | — |
| Vercel edge | ISR/tag-cached catalog HTML + RSC payloads | Home/static 300s; category/PDP tag-based | `revalidateTag` on mutation |
| Cloudinary CDN | Image transforms | Long-lived | URL identity ([CDN_STRATEGY.md](../MEDIA/CDN_STRATEGY.md)) |
| App (per-request) | React `cache()` dedupe | Request-scoped | Automatic |
| App (in-memory) | StoreConfig | 60s TTL | `revalidateTag('config')` + TTL |
| Upstash Redis | Rate-limit counters only | Sliding windows | TTL |
| Postgres | Denormalized aggregates (popularityScore) | Nightly recompute | Cron |

**Not cached, ever:** cart, checkout, order, account, admin, search results, payment state.

## Tag vocabulary (the invalidation contract)

| Tag | Set on | Revalidated by |
|---|---|---|
| `product:{id}` | PDP | product edit, image change, variant/stock transitions crossing 0 or low-stock threshold |
| `category:{id}` | Category pages (own + ancestors) | product publish/archive/category-move; stock-zero of a member product |
| `home` | Home | banner/collection/config changes; nightly (badge windows age) |
| `config` | Anything reading StoreConfig | config save |
| `collection:{id}` | Collection pages | collection edit |

Rules: mutations revalidate **before** returning ([NEXTJS_GUIDELINES.md §Server actions](../FRONTEND/NEXTJS_GUIDELINES.md)) · tag fan-out is bounded and explicit — no `revalidatePath('/')` panic buttons outside incident runbooks · stock changes within normal range (7→6) deliberately do NOT bust PDP cache — chip states tolerate ≤ 60s staleness because placement re-validates; the 0-crossing and low-threshold-crossing cases DO bust (visible states change).

## Correctness guardrails
1. Personalized data never enters cacheable HTML (cart count hydrates client-side — [CDN_STRATEGY.md §rule 3](../MEDIA/CDN_STRATEGY.md)).
2. Two sources of truth = a bug: derived caches (popularityScore) are recomputed from source, never incrementally patched.
3. Cache keys/tags are constructed in services only — components can't invent cache behavior ([NEXTJS_GUIDELINES.md §Data](../FRONTEND/NEXTJS_GUIDELINES.md)).
4. Incident lever: per-tag revalidation scripts in `scripts/ops/` (e.g., re-tag all categories after a taxonomy migration) — documented, logged, boring.
