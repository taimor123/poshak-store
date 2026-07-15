# Notification System — Poshak

One dispatcher, many channels. `notification.service` receives domain events and routes them per this matrix — order logic never talks to email/SMS APIs directly ([BACKEND_ARCHITECTURE.md §Email](../BACKEND/BACKEND_ARCHITECTURE.md)).

## Architecture
```
domain event (order.placed, order.shipped, …)
   → notification.service.dispatch(event)
       → resolves recipient + channel plan (matrix below)
       → renders template → sends via channel adapter (Resend v1)
       → NotificationLog { event, channel, recipient, status, providerRef, error? }
```
- Fire-and-forget from the caller's perspective: dispatch failures never fail the originating transaction; retry queue (3 attempts, exponential backoff) drains failures.
- `NotificationLog` makes "did she get the email?" answerable in admin (support's #1 question).
- Idempotent by `(event, entityId, channel)` — a replayed webhook can't double-email.

## Channel matrix (v1: email live; others per their docs)

| Event | Email | SMS (P2) | WhatsApp (P2) | Admin dashboard |
|---|---|---|---|---|
| Order placed | ✅ | planned ✅ (COD trust) | planned | ✅ card |
| Order confirmed | ✅ | — | planned | — |
| Shipped (+tracking) | ✅ | planned ✅ | planned | — |
| Delivered | ✅ | — | — | — |
| Cancelled / refund issued | ✅ | — | — | ✅ if customer-initiated |
| Return decision / received | ✅ | — | — | ✅ request card |
| Password reset / verify email | ✅ | — | — | — |
| Back-in-stock | ✅ | — | — | — |
| Low stock / daily digest | — | — | — | ✅ + admin email |

## Rules
1. **Transactional always sends** — lifecycle messages are service, not marketing; no opt-out (except back-in-stock, which is a subscription with one-click unsubscribe). Marketing consent is a separate flag ([CUSTOMER_RULES.md §Communication](../BUSINESS/CUSTOMER_RULES.md)).
2. Every message answers: what happened, what's next, one action link. Copy voice per [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md).
3. Recipient truth: guest orders → `guestEmail`; account orders → account email; phone-based channels use the normalized order phone.
4. Timing: event-driven, immediate; the only scheduled sends are the admin daily digest and rate-limited reminder nudges (bank-proof pending — post-launch).
5. Adding an event = row in this matrix + template + test — in one PR.

Channel specifics: [EMAIL_SYSTEM.md](EMAIL_SYSTEM.md) · [SMS_SYSTEM.md](SMS_SYSTEM.md) · [PUSH_NOTIFICATION.md](PUSH_NOTIFICATION.md) · [CHAT_SYSTEM.md](CHAT_SYSTEM.md).
