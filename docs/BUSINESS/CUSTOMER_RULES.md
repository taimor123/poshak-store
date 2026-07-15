# Customer Rules — Poshak

What customers may do, what limits apply, and how accounts behave. These are the business rules the code enforces; policies customers read are the static pages generated from [REFUND_POLICY.md](REFUND_POLICY.md) / [CANCELLATION_POLICY.md](CANCELLATION_POLICY.md).

## Who can buy
- Anyone with a Pakistani delivery address in a serviceable city ([SHIPPING_FLOW.md §Zones](../ECOMMERCE_CORE/SHIPPING_FLOW.md)) and a valid PK mobile number.
- Guest checkout is a permanent right — registration is never required to purchase ([UX_PRINCIPLES.md #2](../UX_UI/UX_PRINCIPLES.md)).
- No age gating; the store sells clothing, not restricted goods.

## Ordering limits (anti-abuse defaults in StoreConfig)
- Max 10 units per line, 20 units per order (bulk/wholesale requests go off-platform — anti-persona rule).
- Rate limits: 5 orders/phone/hour, 20/IP/hour ([CHECKOUT_FLOW.md §Anti-abuse](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).
- COD available to all at launch; refusal-history gating is P2 and requires ≥ 2 documented refusals before any restriction — never silent blacklisting, always "prepayment required" messaging.

## Account rules
- One account per email; phone number is the customer identity key across guest and account orders (normalized `+923…`).
- Guest orders auto-attach to a later account with the same **verified** email ([FEATURE_SPECIFICATION.md §5](../PRODUCT/FEATURE_SPECIFICATION.md)).
- Addresses: up to 5 saved, one default. Password rules: [AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md).
- Deletion on request: account anonymized; orders retained (legal/accounting) with PII scrubbed ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)).

## Customer commitments (what we owe them — enforced by product, not goodwill)
| Commitment | Mechanism |
|---|---|
| Honest stock & pricing | No fake scarcity; badges computed from facts ([PRODUCT_LIFECYCLE.md §Derived signals](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)) |
| Order visibility | Every status change emails them; tracking page always current ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)) |
| Cancellation freedom | Self-serve until packed ([CANCELLATION_POLICY.md](CANCELLATION_POLICY.md)) |
| Fair returns | 7-day window, no-questions size returns ([REFUND_POLICY.md](REFUND_POLICY.md)) |
| Price paid = price shown | Total confirmed before placement; server echo-check; no post-order surprises |
| Data restraint | We collect delivery essentials only; no data resale, marketing consent separate ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)) |

## Communication rules
Transactional messages (order lifecycle) are always sent — they're service, not marketing. Marketing email requires explicit opt-in (unchecked box at checkout), unsubscribable in one click. WhatsApp contact is customer-initiated in v1; proactive WhatsApp only post-opt-in when the channel ships ([COMMUNICATION/](../COMMUNICATION/NOTIFICATION_SYSTEM.md)).

## Misuse handling
Fraud signals (chargeback post-launch, fake damage claims, serial refusal) route to the dispute process ([DISPUTE_MANAGEMENT.md](DISPUTE_MANAGEMENT.md)) — human-decided, documented, never automated bans in v1.
