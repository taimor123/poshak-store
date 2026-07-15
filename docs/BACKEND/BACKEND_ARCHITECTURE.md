# Backend Architecture — Poshak

The backend is a standalone Node.js (Express) REST API application, located in the `poshak-store-apis` directory. It exposes endpoints consumed by the Next.js frontend (`poshak-store-app`).

## Stack

| Concern | Choice |
|---|---|
| Runtime | Node.js (Express), TypeScript strict |
| Database | **PostgreSQL** (Neon in prod, Docker locally) |
| ORM | **Prisma** — schema in [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) |
| Auth | JWT session strategy with `role` claim (managed via API) |
| Payments | Provider adapter (Safepay/PayFast) per [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md) |
| Email | Resend (adapter-wrapped like payments) |
| Object storage / image CDN | Cloudinary (signed uploads) |
| Background jobs | **Vercel Cron / API endpoints** |
| Rate limiting | Upstash Redis sliding window |
| Observability | Sentry (errors) + structured logs (pino) with orderNo/userId correlation |

## Layering

```
Express Route Handlers           ← thin: parse (Zod), authz, call service, map errors
        │
   src/services/                 ← ALL domain logic lives here
        │   cart.service, order.service, payment.service, inventory.service,
        │   catalog.service, sizing.service, notification.service
        │
     Prisma                      ← data access; transactions owned by services
```

Rules:
- **Route handlers never touch Prisma directly** — services only. This keeps webhooks, API requests, and cron sharing one implementation.
- Services throw typed domain errors (`InsufficientStockError`, `IllegalTransitionError`); the edge maps them to HTTP statuses.
- Cross-doc invariants are implemented exactly once:
  - `order.service.place()` — the atomic transaction of [CHECKOUT_FLOW.md §Place Order](../ECOMMERCE_CORE/CHECKOUT_FLOW.md).
  - `order.service.transition()` — the only writer of `Order.status`, enforcing the [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md) table and writing `OrderEvent`.
  - `inventory.service.adjust()` — the only writer of stock, always writing `InventoryLedger` ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
  - `sizing.service.resolveChart(productId)` — the override resolution of [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md).

## Transactions & concurrency

- Order placement: single `prisma.$transaction` — conditional stock UPDATEs (`stock >= qty` guard), order + items insert, cart clear.
- Reservations: `Reservation` rows with `expiresAt`; availability = `stock − SUM(active reservations)` computed in SQL.
- Webhooks: idempotency via unique `providerRef` upsert; replays return 200 no-op.

## Security

- Admin: API endpoints enforce `role=ADMIN` authentication middleware.
- Guest order access: HMAC-signed token (`orderNo` + secret).
- Input: zod at every boundary; Prisma parameterization.

## Environments & deployment
- `dev` (local Docker Postgres, seeded) → `preview` → `prod`.
- Seed script creates: admin user, categories per [CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md), attribute sets, size charts, 30 demo products, shipping zones.
