# Backend Error Handling — Poshak

Server-side error taxonomy and handling. Client-side mapping: [../FRONTEND/ERROR_HANDLING.md](../FRONTEND/ERROR_HANDLING.md).

## Taxonomy

```
DomainError (expected — business rules said no)
├─ ValidationError            → VALIDATION (fieldErrors)
├─ InsufficientStockError     → STOCK_CONFLICT (per-line detail)
├─ PriceMismatchError         → PRICE_MISMATCH
├─ IllegalTransitionError     → ILLEGAL_TRANSITION
├─ NotFoundError              → NOT_FOUND
├─ AuthErrors                 → UNAUTHORIZED / FORBIDDEN
├─ RateLimitError             → RATE_LIMITED
├─ ReturnWindowClosedError    → RETURN_WINDOW_CLOSED · ItemFinalSaleError → ITEM_FINAL_SALE
└─ IdempotentReplay           → IDEMPOTENT_REPLAY (success-shaped)

InfrastructureError (unexpected — something broke)
├─ DB/connection failures, adapter timeouts (Resend/Cloudinary/gateway), config errors
└─ …and any uncaught bug
```

## Rules by layer

| Layer | Rule |
|---|---|
| Services | Throw typed `DomainError`s with structured payloads (`{ variantId, available }` on stock errors). Never throw strings; never return error-ish nulls for business rejections |
| Actions/handlers (edges) | Catch `DomainError` → `{ ok:false, error }` envelope. Catch everything else → log (pino, full context) + Sentry + generic `{ code:'INTERNAL' }` — internals never reach the client |
| Transactions | Any throw inside `$transaction` rolls back everything — partial order writes are impossible by construction. Post-commit side effects (email) failing logs + retry-queues, never un-commits ([BACKEND_ARCHITECTURE.md](BACKEND_ARCHITECTURE.md)) |
| External adapters | Timeouts + typed mapping: gateway down → `GATEWAY_DOWN` (checkout degrades to COD gracefully); email down → queued retry, order proceeds |
| Webhooks | Business rejects return **200 with ack** (gateways hammer on 5xx); only signature failure → 400; handler bugs → 500 (provider retries are our safety net, handlers are idempotent so retries are safe) |
| Cron | Each job catch-alls per item (one bad reservation doesn't block the sweep), reports summary + failures to Sentry |

## Non-negotiables
1. **No empty catches** (lint-blocked). Catch = map, log-and-rethrow, or compensate — always one of the three.
2. Error messages never contain: SQL, Prisma codes, stack frames, env values, other customers' data. Prisma known errors (P2002 unique violation etc.) are translated to domain errors at the service boundary — P2002 on order idempotency key = `IdempotentReplay`, not a 500.
3. Every 500-class incident is reproducible from logs: requestId + orderNo/userId(hashed) + action name are on every log line ([LOGGING.md](../DEVOPS/LOGGING.md)).
4. Fail closed on authz/validation, fail *soft* on enrichment (a broken related-products query returns `[]`, logged — never kills the PDP).
5. Retries only where idempotent, with jitter, max 1–2 attempts inline; anything more belongs to the retry queue or cron reconciliation ([PAYMENT_FLOW.md §Failure-mode](../ECOMMERCE_CORE/PAYMENT_FLOW.md)).
