# Cart Flow — Poshak

How carts are stored, merged, priced, and validated. The cart is a *scratchpad*, not a reservation: nothing in a cart holds stock or locks a price.

## Storage model

| User state | Storage | Lifetime |
|---|---|---|
| Guest | `localStorage` (`poshak.cart.v1`), mirrored to a server cart row keyed by anonymous cookie ID when items exist | 30 days since last touch |
| Logged in | Server cart (one active cart per user) | Indefinite; stale-price rules still apply |

Client shape (guest):
```json
{
  "version": 1,
  "updatedAt": "2026-07-08T10:00:00Z",
  "items": [
    { "variantId": "var_abc", "qty": 2, "addedAt": "..." }
  ]
}
```
Only `variantId` + `qty` are authoritative on the client. Names, prices, images are always re-fetched — never trusted from storage.

## Line item rules
- A line = one **variant** (product + size [+ color]; unstitched products have a single default variant per [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)). Same variant added again increments quantity.
- Quantity bounds: `1 ≤ qty ≤ min(variant.stock, 10)`. Stepper disables at bounds and shows why.

## Add-to-cart sequence
```
PDP [Add to Cart]
 → client: optimistic add, open mini-cart drawer
 → server: POST /api/cart/items { variantId, qty }
     ├─ variant exists, published, stock ≥ requested → 200, cart totals returned
     ├─ stock < requested → 200 with qty clamped + warning payload
     └─ variant unpublished/deleted → 410 → client removes optimistic line, toast
```

## Merge on login
When a guest with a non-empty cart logs in:
1. Fetch account cart (may be empty or stale).
2. Union by `variantId`. On conflict, **guest quantity wins** (it's the most recent intent), clamped to stock.
3. Server cart becomes the merged result; localStorage cart cleared.
4. If any line changed during merge (clamped, removed because unpublished), show a one-time diff banner on next cart view: "We updated your cart: …".

## Pricing & validation — every cart render
On every cart view (page or drawer) the server re-resolves each line:

| Check | Outcome |
|---|---|
| Variant unpublished / product archived | Line flagged `removed`; shown struck-through with "no longer available"; excluded from totals; user dismisses |
| Stock = 0 | Line flagged `out_of_stock`; excluded from totals; keep-and-notify or remove |
| Stock < qty | qty auto-clamped, inline notice |
| Price changed since `addedAt` | New price used silently if lower; if higher, inline "price updated" notice — **current price always wins** |

Checkout is blocked while any `removed` / `out_of_stock` flag is unresolved.

## Totals
```
subtotal      = Σ line.unitPrice × qty        (integer paisa)
shippingFee   = zone fee, or 0 if subtotal ≥ freeShippingThreshold (config)
discount      = 0 in v1 (promo codes deferred)
total         = subtotal + shippingFee − discount
```
Shipping fee on the cart page is an *estimate* (based on default/last-used city); it finalizes at checkout when the city is known. Label it "Estimated".

The free-shipping progress bar reads the same threshold config — never hard-code the number in UI.

## Mini-cart drawer
- Opens on add-to-cart; shows last-added item highlighted, up to 3 lines, subtotal, [View cart] and [Checkout].
- Does not run full revalidation (speed); the cart page and checkout do.

## Expiry & abandonment
- Guest carts: purged 30 days after `updatedAt` (client honors this too).
- Logged-in carts: never auto-purged, but lines pointing at archived products get flagged per the table above.
- Abandoned-cart recovery email: P2, requires logged-in user + 24h idle cart.

## What the cart is NOT
- **Not a stock reservation.** Stock is only held at order placement ([INVENTORY_FLOW.md](INVENTORY_FLOW.md)). Two users can cart the last unit; the first to place the order wins.
- **Not a price lock.** Snapshotting happens at order placement ([ORDER_LIFECYCLE.md §Amounts](ORDER_LIFECYCLE.md)).
- **Not a wishlist.** "Save for later" moves a line to the wishlist (P1) rather than keeping stale cart lines.
