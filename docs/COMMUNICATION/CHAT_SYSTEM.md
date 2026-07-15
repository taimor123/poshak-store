# Chat System — Poshak

**V1 decision: no built-in chat. WhatsApp is the chat system** — it's where Pakistani commerce conversation already lives, and a custom chat widget would be an unstaffed empty room (1–3 person team).

## V1: WhatsApp deep-link everywhere it helps

| Surface | Link behavior |
|---|---|
| Header/footer "Contact" + contact page | `wa.me/{storeNumber}` plain |
| PDP "Questions about fit or fabric?" row | Pre-filled: `"Salaam! Question about {productName} ({url})"` |
| Order tracking help row | Pre-filled: `"Salaam! Query about order {orderNo}"` |
| Checkout unserviceable-city dead end | Pre-filled with city — captures demand ([SHIPPING_FLOW.md](../ECOMMERCE_CORE/SHIPPING_FLOW.md)) |
| Dispute/return escalations | Referenced as the escalation channel ([DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)) |

Pre-filled context is the whole trick: the operator sees order/product identifiers instantly — support quality without a ticket system.

## Operational rules (the human side)
- Business number on **WhatsApp Business app** (free tier): business profile, catalog off (site is the catalog), away-message outside 10:00–20:00 PKT, quick-replies for the top 6 questions (size help, delivery time, COD, returns, unstitched contents, payment).
- Response SLA: ≤ 2h in hours, ≤ 12h otherwise — stated in the away message.
- Support answers reference doc-backed policies (no improvised exceptions — [CUSTOMER_RULES.md](../BUSINESS/CUSTOMER_RULES.md)); anything promised in chat that touches an order gets recorded as an admin note on the order.
- Never request card numbers/passwords in chat; payments happen on-site only (also protects against impersonation patterns).

## Horizon 2: WhatsApp Business API (still not a widget)
When volume outgrows the app (≥ ~30 conversations/day): move to the Cloud API for template-based **order notifications** (the real prize — [NOTIFICATION_SYSTEM.md](NOTIFICATION_SYSTEM.md) channel column) + shared team inbox. Template pre-approval, 24-h session rules, and per-conversation pricing get their own spec then.

## On-site live-chat widgets (Intercom-style) / AI chat
Not planned. Reconsider only if WhatsApp measurably fails a use case it can't serve (e.g., anonymous pre-purchase chat volume from users unwilling to open WhatsApp) — bring evidence via [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md).
