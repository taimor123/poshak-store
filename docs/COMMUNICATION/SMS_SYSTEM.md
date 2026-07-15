# SMS System — Poshak

**Status: P2 — designed, not built at launch.** Email covers launch volume; SMS enters when COD confirmation rates demand it ([MVP_SCOPE.md §OUT](../PRODUCT/MVP_SCOPE.md)). This spec exists so the seam is ready.

## Why SMS matters here
Pakistani customers read SMS reliably (no data needed), and COD orders benefit measurably from an SMS touchpoint — "order placed" and "shipped + tracking" reduce refusal rates. Email inboxes are checked far less than SMS/WhatsApp in this market.

## Scope (deliberately tiny)

| Event | SMS? | Why |
|---|---|---|
| Order placed (COD) | ✅ | Confirms legitimacy + amount to keep ready |
| Shipped + tracking | ✅ | The "it's real" moment |
| Everything else | ❌ | Cost + noise; email/WhatsApp carry the rest |

Two messages per order, ever. No marketing SMS in any horizon without explicit opt-in and PTA compliance review.

## Message templates (160-char discipline, transliterated-friendly)
```
placed:  Poshak: Order {orderNo} received. Total PKR {total} (cash on delivery).
         Track: {shortlink}
shipped: Poshak: Order {orderNo} shipped via {courier}. Tracking {trackingNo}.
         Keep PKR {total} ready. {shortlink}
```
Plain ASCII (Urdu-script SMS halves the char budget via UCS-2 and renders inconsistently); amounts always stated; shortlink = our own `/o/{token}` redirect (no third-party shorteners — trust + tracking).

## Provider plan
Local aggregator with branded sender-mask "POSHAK" (Telenor/Jazz/Zong coverage) — candidates evaluated on: mask approval process, PKR pricing (~1–2 PKR/msg), delivery reports, HTTP API. Wrapped in `sms.adapter` behind [NOTIFICATION_SYSTEM.md](NOTIFICATION_SYSTEM.md); delivery status → NotificationLog. Cost model at 500 orders/month: ~2,000 PKR — trivial once volume justifies the integration effort.

## Rules on activation
Phone numbers already normalized `+923…` (the system was built for this) · send window 8:00–22:00 PKT (queue outside) · failures fall back silently to email-only (never block fulfillment) · per-order dedupe by `(event, orderNo, channel)`.
