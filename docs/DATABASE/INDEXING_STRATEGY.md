# Indexing Strategy — Poshak

Indexes exist to serve known query shapes — every index below names the query it serves. Additions require the same justification ([DATABASE_PERFORMANCE.md](../PERFORMANCE/DATABASE_PERFORMANCE.md) owns the measurement loop).

## Index inventory (beyond PK/unique defaults)

| Index | Serves |
|---|---|
| `Product(categoryId, status)` | Category pages (published-only per category) |
| `Product(status, publishedAt DESC)` | "Newest" sort + New-badge window |
| `Product.searchText` **GIN (tsvector)** | Full-text search; column maintained by trigger over name/description/attribute values ([SEARCH_STRATEGY.md](../SEARCH_DISCOVERY/SEARCH_STRATEGY.md)) |
| `Product(slug)` unique | PDP lookup |
| `ProductVariant(productId)` + `(sku)` unique | PDP variant fan-out; admin SKU lookup |
| `CartItem(cartId)` + `(variantId)` | Cart render; "carts holding variant" checks |
| `Order(status, placedAt DESC)` | Admin queue tabs |
| `Order(userId, placedAt DESC)` | Account order history |
| `Order(orderNo)` unique · `(guestEmail)` | Reference lookup; guest-order claim on registration |
| `Order(idempotencyKey)` unique | Duplicate-submit replay ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)) |
| `OrderEvent(orderId, createdAt)` | Timeline render |
| `Payment(orderId)` · `(providerRef)` unique · **partial unique** `Payment(orderId) WHERE status IN ('PAID','COLLECTED')` | Webhook idempotency; the one-successful-payment invariant |
| `Reservation(status, expiresAt)` | Cron sweep (dormant until online payments) |
| `InventoryLedger(variantId, createdAt DESC)` | Per-variant history + nightly audit |
| `ReturnRequest(orderId)` + `(status)` | Order detail; admin returns queue |
| `BackInStockSub(variantId) WHERE notifiedAt IS NULL` partial | 0→stock notification fan-out |
| `Address(userId)` · `ShippingZone(city)` unique | Profile; checkout fee lookup |
| `Category(parentId, sortOrder)` · `(slug)` unique | Tree build; path resolution |

## Principles
1. **Composite order matches filter-then-sort:** equality columns first, sort column last (`status, placedAt DESC`).
2. **Partial indexes for hot subsets** (unpaid payments, un-notified subs) — smaller, faster, and they encode the invariant.
3. **No speculative indexes.** Write cost + planner confusion are real; the facet-combination explosion (size×fabric×price…) is deliberately *not* pre-indexed — category+status narrows first, remaining filters scan the shortlist (hundreds of rows at this catalog size). Revisit at 5k+ SKUs.
4. `CREATE INDEX CONCURRENTLY` on populated tables ([MIGRATION_STRATEGY.md](MIGRATION_STRATEGY.md)).
5. Quarterly: `pg_stat_user_indexes` review — unused indexes get dropped with the same ceremony they were added.

## Constraints doubling as integrity indexes
`CHECK (stock >= 0)` on ProductVariant (oversell backstop) · unique `(cartId, variantId)`, `(productId, sizeId, color)`, `(chartId, sizeId, dimension)`, `(variantId, email)` on BackInStockSub · monthly order-number sequence table keyed `(yyyymm)` with row-lock increment inside the placement transaction (no gaps race — [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)).
