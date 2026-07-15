# Checkout Flow — Poshak

Single-page checkout, mobile-first, optimized for the COD-default customer (Ayesha, [USER_PERSONAS.md](../PRODUCT/USER_PERSONAS.md)). Payment specifics live in [PAYMENT_FLOW.md](PAYMENT_FLOW.md); stock mechanics in [INVENTORY_FLOW.md](INVENTORY_FLOW.md).

## Page structure (one page, three sections + summary)

```
┌──────────────────────────────┐
│ 1. Contact                   │  phone*, email*, "save my details" (guest → account nudge)
│ 2. Shipping                  │  name*, address*, city* (dropdown), province, postal (opt), notes
│ 3. Payment                   │  ◉ COD (default)  ○ Card/Wallet  ○ Bank transfer
├──────────────────────────────┤
│ Order summary (collapsible   │  lines, subtotal, shipping (final), total
│ on mobile, sticky on desktop)│
│ [ Place Order — PKR 7,450 ]  │
└──────────────────────────────┘
```

- Logged-in users: contact + default address pre-filled; address picker for saved addresses.
- Guests: after order success, offer one-tap account creation reusing entered details.
- No multi-step wizard. Sections validate inline on blur; the Place Order button scrolls to the first error.

## Field rules

| Field | Validation |
|---|---|
| Phone | Required. PK mobile: `^(\+92|0)3[0-9]{9}$` after stripping spaces/dashes. Normalized to `+923…` for storage. |
| Email | Required (receipts + guest order access link). RFC-basic validation. |
| Name | Required, 2–80 chars. |
| Address line | Required, 10–200 chars (courier needs detail). |
| City | Required, dropdown from shipping-zone table (searchable). Determines fee + estimate. |
| Notes | Optional, 200 chars, printed on packing slip. |

## Shipping fee resolution
`ShippingZone` table: city → zone → { fee, estimateText } (e.g. Lahore → Zone A → PKR 200, "1–2 days"). Free shipping when `subtotal ≥ freeShippingThreshold` (store config). Fee is final once city selected — the cart's "estimated" label drops.

## Place Order — the critical section

```
[Place Order]
 → POST /api/orders  { cartId, contact, address, paymentMethod }
 → server, in ONE database transaction:
     1. Re-resolve every cart line (published? price current?)
     2. Atomic stock check-and-act per variant:
          COD           → decrement stock now
          online/bank   → create reservation (60-min TTL)
        (row-level guarded: UPDATE … SET stock = stock − q WHERE id = ? AND stock ≥ q)
     3. Snapshot prices/names into OrderItems; compute totals server-side
        (client-displayed total is echoed back and MUST match — mismatch → 409, cart re-rendered)
     4. Create Order:
          COD  → status PENDING
          else → status PENDING_PAYMENT + Payment record
     5. Clear the cart
 → response:
     COD  → 201 → redirect /order/confirmed/{orderNo}?t={guestToken}
     card → 201 → redirect to gateway (PAYMENT_FLOW.md)
     bank → 201 → redirect to bank-instructions page (account details + proof upload)
```

### Failure branches
| Failure | Behavior |
|---|---|
| Stock insufficient on any line | Whole transaction rolls back. 409 with per-line availability. Checkout shows a banner naming the items; cart auto-adjusts; user re-confirms. Never silently order fewer units. |
| Price changed since checkout rendered | 409 price-mismatch; summary re-renders with new total; user re-confirms with one tap. |
| Validation failure | 422 field errors, inline. |
| Duplicate submit | Idempotency key (client-generated UUID per checkout session, sent as header) — replays return the original 201, no double order. |

## Post-order pages
- **Confirmation:** order number, summary, delivery estimate, "track your order" link (guest: signed token URL), account-creation nudge for guests, COD payment reminder ("keep PKR 7,450 ready").
- **Bank transfer instructions:** store account details, amount, deadline (60 min reservation; proof upload extends review window per [PAYMENT_FLOW.md](PAYMENT_FLOW.md)), upload widget.

## Abandonment & recovery
- Checkout form state persists in sessionStorage — back-button and accidental refresh lose nothing.
- `PENDING_PAYMENT` expiry handling is defined in [ORDER_LIFECYCLE.md](ORDER_LIFECYCLE.md) (60-min auto-cancel + reservation release).

## Anti-abuse
- Rate limit: 5 order placements / phone / hour; 20 / IP / hour.
- COD risk (P2): phone numbers with ≥ 2 refused COD deliveries require prepayment.

## Analytics events
`checkout_started`, `checkout_contact_completed`, `checkout_payment_selected {method}`, `order_placed {method, total}`, `order_failed {reason}` — these power the conversion metric in [PRODUCT_VISION.md](../PRODUCT/PRODUCT_VISION.md).
