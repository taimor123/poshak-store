# Data Fetching Strategy — Poshak

One mental model: **RSC reads, Server Actions write, tags invalidate.** No client-side fetch library.

## Reads

| Surface | Pattern |
|---|---|
| Storefront pages | Server components call `lib/services/catalog.service` directly; parallelize independent reads with `Promise.all` (PDP: product + related + config) |
| Personal data (cart, orders, account) | Server components, request-scoped, `no-store` |
| Admin | Server components, always fresh (`no-store`) |
| Client components | Never fetch. Receive props. The two exceptions: city→shipping-quote lookup and live facet counts in the filter sheet — both via dedicated server actions invoked on interaction |

### Caching & freshness (summary — full policy in [CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md))

| Data | Cache | Invalidation |
|---|---|---|
| Home, static pages | ISR 300s | time + `revalidateTag('home')` on banner change |
| Category lists | tag `category:{id}` | product publish/archive/stock-zero events |
| PDP | tag `product:{id}` | product edit, stock transitions crossing 0/low thresholds |
| Search | no cache | — |
| StoreConfig | 60s in-memory (service layer) | `revalidateTag('config')` on save |
| Cart/checkout/account/admin | none | — |

Stock display tolerates ≤ 60s staleness *only* because placement re-validates atomically ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)) — the UI may briefly flatter, the transaction never lies.

## Writes (server actions)
Envelope every action returns:
```ts
type ActionResult<T> = { ok: true; data: T } | { ok: false; error: { code: ErrorCode; message: string; fieldErrors?: Record<string,string[]> } }
```
Sequence inside every action: zod-parse → authz check → service call → `revalidateTag(...)` → return envelope. Expected failures (stock conflict, validation) are `ok:false`, never throws — throws mean bugs and hit the error boundary ([ERROR_HANDLING.md](ERROR_HANDLING.md)).

Idempotency: `placeOrder` carries a client UUID; replays return the original result ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).

## Waterfall discipline
- Layout fetches shell data (nav categories, cart count) — pages never re-fetch it (React `cache()` dedupes per request).
- No sequential awaits where data is independent; `<Suspense>` streams the below-fold rails (related products) behind their skeletons.
- N+1 is a service-layer bug: services return complete view models (product WITH variants, images, resolved chart) in one query composition — [DATABASE_PERFORMANCE.md](../PERFORMANCE/DATABASE_PERFORMANCE.md).

## Loading UX contract
Every awaited boundary has a skeleton ([EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md)); streamed sections may not shift layout when they arrive.
