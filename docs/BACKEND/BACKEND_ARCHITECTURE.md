# Backend Architecture — Poshak

Backend lives inside the Next.js app (server actions + route handlers) — a modular monolith. No microservices: one small team, one store ([PRODUCT_VISION.md](../PRODUCT/PRODUCT_VISION.md)).

## Stack

| Concern | Choice |
|---|---|
| Runtime | Next.js server (Node 20), TypeScript strict |
| Database | **PostgreSQL** (Neon in prod, Docker locally) |
| ORM | **Prisma** — schema in [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) |
| Auth | Auth.js v5: credentials (argon2) + Google; JWT session strategy with `role` claim |
| Payments | Provider adapter (Safepay/PayFast) per [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md) |
| Email | Resend (adapter-wrapped like payments) |
| Object storage / image CDN | Cloudinary (signed uploads) |
| Background jobs | **Vercel Cron → `/api/cron/*`** (idempotent handlers, secret header) |
| Rate limiting | Upstash Redis sliding window |
| Observability | Sentry (errors) + structured logs (pino) with orderNo/userId correlation |

## Layering

```
route handlers / server actions        ← thin: parse, authz, call service, map errors
        │
   lib/services/                       ← ALL domain logic lives here
        │   cart.service, order.service, payment.service, inventory.service,
        │   catalog.service, sizing.service, notification.service
        │
     Prisma                            ← data access; transactions owned by services
```

Rules:
- **Route/action code never touches Prisma directly** — services only. This keeps webhooks, actions, and cron sharing one implementation of e.g. "confirm payment".
- Services throw typed domain errors (`InsufficientStockError`, `IllegalTransitionError`); the edge maps them to HTTP/action results.
- Cross-doc invariants are implemented exactly once:
  - `order.service.place()` — the atomic transaction of [CHECKOUT_FLOW.md §Place Order](../ECOMMERCE_CORE/CHECKOUT_FLOW.md).
  - `order.service.transition()` — the only writer of `Order.status`, enforcing the [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md) table and writing `OrderEvent`.
  - `inventory.service.adjust()` — the only writer of stock, always writing `InventoryLedger` ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
  - `sizing.service.resolveChart(productId)` — the override resolution of [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md).

## Transactions & concurrency

- Order placement: single `prisma.$transaction` — conditional stock UPDATEs (`stock >= qty` guard), order + items insert, cart clear. Serializable not required; the conditional update is the lock.
- Reservations: `Reservation` rows with `expiresAt`; availability = `stock − SUM(active reservations)` computed in SQL.
- Webhooks: idempotency via unique `providerRef` upsert; replays return 200 no-op.
- Order transitions: optimistic guard `UPDATE orders SET status = :to WHERE id = :id AND status = :from` — zero-row result means a concurrent change → 409.

## Cron jobs (all idempotent, all logged)

| Schedule | Job |
|---|---|
| */5 min | Release expired reservations; cancel their PENDING_PAYMENT orders |
| */10 min | Reconcile PENDING payments > 10 min old against gateway |
| Daily 02:00 PKT | DELIVERED → COMPLETED after 7-day window; stock-vs-ledger audit ([INVENTORY_FLOW.md §Audit](../ECOMMERCE_CORE/INVENTORY_FLOW.md)); low-stock digest email |

## Security

- Admin: `role=ADMIN` checked in admin layout (server), in every admin action/handler, and in middleware — defense in depth.
- Guest order access: HMAC-signed token (`orderNo` + secret) in email links; constant-time compare.
- Rate limits ([CHECKOUT_FLOW.md §Anti-abuse](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)): auth 10/15min/IP, order placement 5/hr/phone + 20/hr/IP, webhook 60/min.
- Input: zod at every boundary; Prisma parameterization; file uploads validated by type/size and only via signed Cloudinary URLs (server never proxies bytes).
- Secrets in env only; webhook signature verification mandatory before parsing ([PAYMENT_FLOW.md §Webhook rules](../ECOMMERCE_CORE/PAYMENT_FLOW.md)).
- PII: phone/email/address only where needed; logs redact phone to last-4; account deletion anonymizes orders ([PRD §6](../PRODUCT/PRD.md)).

## Configuration (StoreConfig table, admin-editable)
`freeShippingThresholdPaisa`, `lowStockThreshold`, `codEnabled`, `cardGateway (safepay|payfast|disabled)`, `bankTransferMinPaisa`, `bankAccountDetails`, `returnWindowDays`, shipping zone table. Code reads config through `config.service` with a 60 s in-memory cache — no hard-coded business numbers.

## Environments & deployment
- `dev` (local Docker Postgres, seeded) → `preview` (Vercel preview + Neon branch, gateway sandbox) → `prod`.
- Migrations: `prisma migrate` in CI before deploy; never `db push` outside local.
- Seed script creates: admin user, categories per [CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md), attribute sets, size charts, 30 demo products (mixed stitched/unstitched), shipping zones.

## Email (notification.service)
Template per event in [ORDER_LIFECYCLE.md §Notifications matrix](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md) (react-email components, brand-styled). Sends are fire-and-forget with retry queue (3 attempts, exponential backoff) — an email failure never fails an order transaction.
