# Inventory Flow — Poshak

How stock is tracked, held, decremented, restocked, and audited. The invariant this document protects: **the site never sells a unit that doesn't exist.**

## Stock model

- Stock lives at the **variant** level (`ProductVariant.stock`, integer ≥ 0).
  - Stitched product: one variant per size (× color if used).
  - Unstitched product: exactly one default variant; stock = packets on hand.
- There is no warehouse/location dimension in v1 (single dispatch location, [PRD §7](../PRODUCT/PRD.md)).
- Two derived quantities:
  - `available = stock − activeReservations` — what the storefront may sell.
  - `stock` — physical on-hand committed to nothing shipped yet.

## When stock moves

| Event | Effect |
|---|---|
| COD order placed | `stock −= qty` immediately (atomic, in order transaction) |
| Online/bank order placed | **Reservation** created (`qty`, 60-min TTL); stock unchanged, `available` reduced |
| Payment confirmed | Reservation converted: `stock −= qty`, reservation closed |
| Payment expired/failed terminally | Reservation released |
| Order cancelled pre-shipment | `stock += qty` (restock) |
| Return received, QC = sellable | `stock += qty` |
| Return received, QC = damaged | No restock; write-off adjustment logged |
| Admin manual adjustment | `stock ±= n` with mandatory reason |

## Atomicity — the oversell guard

All decrements use a conditional update inside the order transaction:

```sql
UPDATE product_variants
SET stock = stock - :qty
WHERE id = :id AND stock >= :qty;
-- affected rows = 0 → insufficient stock → roll back entire order, return 409
```

Reservations use the same pattern against `available` (computed with a locking read of open reservations). Never read-then-write stock in application code; the database enforces the invariant. This is what makes [PRD release criterion 4](../PRODUCT/PRD.md) testable.

## Reservations

```
Reservation { variantId, orderId, qty, expiresAt, status: ACTIVE | CONVERTED | RELEASED }
```
- TTL: 60 min (bank-transfer proof upload extends to 24 h — [PAYMENT_FLOW.md](PAYMENT_FLOW.md)).
- A cron sweep (every 5 min) releases expired ACTIVE reservations and cancels their orders.
- Storefront availability queries always subtract ACTIVE reservations.

## Stock states in the UI

| Condition | Storefront display |
|---|---|
| available ≥ 3 | Size chip normal / "In stock" |
| 1 ≤ available ≤ 2 | "Only N left" on PDP |
| available = 0, other variants exist | Size chip disabled |
| all variants = 0 | "Sold out" badge; PDP shows Notify-me; card sorts last |

Threshold values (`lowStockThreshold` = 3 default) live in store config, not code.

## Admin inventory operations

- **Inventory table:** every variant with product, size/color, SKU, stock, available, low-stock filter. Inline edit opens the adjustment dialog — never a bare number edit.
- **Adjustment dialog:** delta (+/−), reason (required: `recount`, `damaged`, `received-stock`, `photo-sample`, `other` + note), actor auto-recorded.
- **Receiving stock:** same dialog with reason `received-stock`; bulk CSV import is P2.
- **Low-stock alerts:** dashboard card lists variants at/below threshold; optional daily email digest to admin.

## Audit log

Every stock movement writes an `InventoryLedger` row:

```
{ variantId, delta, reason, source: ORDER|CANCEL|RETURN|ADMIN|SYSTEM,
  refId (orderId/adjustmentId), actorId?, balanceAfter, createdAt }
```

Rules:
- The ledger is append-only. `balanceAfter` lets any discrepancy be located by binary search through history.
- Invariant check (nightly cron): `variant.stock == Σ ledger.delta`. Mismatch → alert; never auto-heal silently.

## Edge cases

- **Overselling via race:** impossible by construction (conditional UPDATE). The losing transaction gets a clean 409 handled by [CHECKOUT_FLOW.md §Failure branches](CHECKOUT_FLOW.md).
- **Negative adjustment below zero:** rejected; admin must recount instead.
- **Archived product with stock:** archiving hides from storefront but keeps stock and ledger intact; a warning shows remaining units.
- **Return of a discontinued (archived) item:** restock allowed; stock sits on the archived variant and is visible in inventory with an "archived" tag.
