# API Performance — Poshak

Server-action and route-handler latency discipline. DB layer: [DATABASE_PERFORMANCE.md](DATABASE_PERFORMANCE.md); HTML/edge layer: [CACHING_STRATEGY.md](CACHING_STRATEGY.md).

## Budgets (p95, from [PERFORMANCE_BUDGET.md](PERFORMANCE_BUDGET.md))
Catalog reads < 150ms · placeOrder < 300ms · cart mutations < 120ms · admin ops < 400ms · webhook ack < 500ms (gateway timeout safety) · shipping quote < 80ms (it's a table lookup — keep it that way).

## Rules

1. **Do less on the request path.** Emails, cache revalidation fan-out beyond the entity's own tags, popularity recomputes — all post-response (`after()` / queue / cron). The customer waits for the transaction, never the side effects ([NOTIFICATION_SYSTEM.md](../COMMUNICATION/NOTIFICATION_SYSTEM.md)).
2. **External calls are bounded:** 10s hard timeout, but nothing external sits on interactive paths at launch (COD = no gateway call in checkout); Cloudinary signing is local crypto; the one exception is Resend inside the retry queue — already off-path.
3. Rate limiting is also load shedding: the Upstash checks are O(1) Redis ops in middleware-adjacent code, protecting the DB from abuse-shaped load ([BACKEND_SECURITY.md §Rate limiting](../BACKEND/BACKEND_SECURITY.md)).
4. Payload discipline: action results are view-model-sized (a cart mutation returns the cart summary, not the catalog); no debug fields in production envelopes.
5. Serverless awareness: keep cold-start weight low — services import no heavy deps at module top (the reason for per-icon imports and adapter lazy-loading); measured via Vercel function duration percentiles.
6. Concurrency correctness *is* performance: the conditional-UPDATE pattern means contended checkouts don't serialize behind row locks — losers fail fast with 409 instead of queueing ([INVENTORY_FLOW.md §Atomicity](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).

## Measurement
- Every action/handler wrapped by a timing decorator → structured log line (`action`, `ms`, `ok`, request id) ([LOGGING.md](../DEVOPS/LOGGING.md)).
- Sentry performance: 10% trace sample, 100% on placeOrder (the money path deserves full visibility).
- Weekly ops review: p95 table vs budgets; breaches get a root-cause note before any threshold discussion ([MONITORING.md](../DEVOPS/MONITORING.md)).

## Known future pressure points (watch, don't pre-build)
Facet counting at 5k+ SKUs (→ materialized counts) · order-queue queries at 1k+ orders/day (→ status partial indexes already exist; then read replicas) · webhook bursts post-gateway-launch (→ queue ingestion). Each has its trigger metric noted in the weekly review template.
