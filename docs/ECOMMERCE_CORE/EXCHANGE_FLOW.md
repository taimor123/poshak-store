# Exchange Flow — Poshak

Size exchanges are the most common post-delivery request for stitched wear ("M was tight, send L"). **Post-launch feature** ([MVP_SCOPE.md](../PRODUCT/MVP_SCOPE.md)) — at launch, admins handle exchanges as *return + new order* manually. This spec exists so the data model anticipates it.

## Design decision: an exchange = linked return + replacement order
No separate exchange state machine. An exchange is a `ReturnRequest` (flagged `resolution: EXCHANGE`) plus a zero-payment replacement `Order`, linked by `exchangeOfOrderId`. This reuses the entire return machinery ([RETURN_FLOW.md](RETURN_FLOW.md)) and order machinery ([ORDER_LIFECYCLE.md](ORDER_LIFECYCLE.md)) — no third lifecycle to maintain.

## Scope rules
- **Same product, different size only.** Different product/color = return + fresh purchase (price differences make "exchange to anything" a support nightmare; deliberate simplification).
- Stitched products only (unstitched has no size dimension).
- Eligibility identical to returns (window, condition, not final-sale).
- One exchange per line item, once — a failed second size goes the return route.

## Flow

```
Customer requests exchange (size M → L) within 7 days of delivery
 → availability check: L in stock?
    ├─ yes → ReturnRequest(resolution=EXCHANGE) REQUESTED
    │        admin approves → customer ships M back (or courier swap where offered)
    │        M RECEIVED + QC pass →
    │          replacement Order auto-created: same line @ L, price PKR 0 (snapshot marks EXCHANGE),
    │          shipping fee: free (goodwill, StoreConfig flag exchangeShippingFree=true)
    │          → stock: M restocked (if sellable), L decremented at replacement-order creation
    │        replacement flows CONFIRMED → SHIPPED → DELIVERED normally
    └─ no  → offer: notify-when-back / return-for-refund instead
```

## Stock timing (the subtle bit)
The replacement size (L) is decremented **when the replacement order is created (at QC pass)** — not reserved at request time. Rationale: reservations for week-long return transits would freeze sellable stock; the availability check at request time is advisory, and if L sells out during transit the customer gets refund + apology + notify-me. Honest > overpromising ([UX_PRINCIPLES.md #4](../UX_UI/UX_PRINCIPLES.md)).

## Money
Zero-value replacement order; no refund, no charge. QC fail → exchange collapses to a rejected return (item sent back, nothing shipped). Ledger and OrderEvents make the pair auditable; the two orders cross-link in admin UI.

## Customer surfaces (when built)
Order detail → "Exchange size" next to "Return" on eligible stitched lines → size picker showing live availability → confirmation email with send-back instructions → tracking of both legs on one page ("Your L ships once we receive the M").

## Metrics
Exchange rate by product (feeds fit-note/chart review like returns) · exchange-to-refund fallback rate (L unavailable) — if high, revisit the no-reservation decision.
