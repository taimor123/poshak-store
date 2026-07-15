# Cancellation Policy — Poshak

Who can cancel what, when, and what happens. State mechanics: [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md).

## Customer cancellation

| Order status | Can cancel? | How |
|---|---|---|
| PENDING / CONFIRMED | ✅ Self-serve | Order page → Cancel → reason dropdown (changed mind / wrong size ordered / found better price / delivery too slow / other) |
| PACKED | ⚠️ Request-only | WhatsApp/contact before courier pickup; admin decides (usually granted) |
| SHIPPED | ❌ | Refuse at doorstep (COD) — becomes a courier return, or accept then use the return window |
| DELIVERED+ | ❌ | Returns process instead ([REFUND_POLICY.md](REFUND_POLICY.md)) |

- Cancellation is always free — no cancellation fees, ever (fee-charging on cancellation destroys COD-market trust).
- Effects: automatic restock; prepaid amounts auto-refund per [REFUND_POLICY.md §How money returns](REFUND_POLICY.md); confirmation email immediately.
- Partial cancellation (drop one line): not self-serve in v1 — admin does it on request (cancel + recreate pattern, linked in events).

## Store-initiated cancellation (admin)
Allowed any pre-shipment state, **reason mandatory**, customer emailed with reason + apology + (prepaid) refund note. Legitimate reasons only:
- Stock discrepancy discovered at pick (the ledger audit failure case — [INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)).
- Unserviceable address / unreachable customer (≥ 3 contact attempts logged).
- Pricing error (obvious mistake, e.g., missing a zero) — owner-approved, with a goodwill voucher when such exist.
- Suspected fraud (documented per [DISPUTE_MANAGEMENT.md](DISPUTE_MANAGEMENT.md)).
Store cancellations are a tracked metric; > 2% of orders = operational red flag.

## System cancellation
`PENDING_PAYMENT` orders auto-cancel at payment timeout (60 min; dormant until online payments ship) — reservation released, no email spam for silent abandons ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)). Courier-returned-to-origin after 3 failed attempts → admin cancels with restock ([SHIPPING_FLOW.md](../ECOMMERCE_CORE/SHIPPING_FLOW.md)).

## Communication matrix
| Cancelled by | Email says |
|---|---|
| Customer | Confirmation + "changed your mind? your cart is saved" nudge |
| Admin | Reason, apology, refund status if prepaid, WhatsApp contact |
| System (timeout) | Only if bank proof was pending: "we couldn't verify payment in time" |

## Metrics
Customer cancellation rate by reason (high "delivery too slow" → revisit zone estimates), store cancellation rate (< 2%), time-to-refund on cancelled prepaid orders.
