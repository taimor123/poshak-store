# Payment Flow — Poshak

Payment methods, provider abstraction, state machines, refunds. Order-status interplay is defined in [ORDER_LIFECYCLE.md](ORDER_LIFECYCLE.md); this doc owns the `Payment` record.

## Methods (v1)

| Method | Availability | Captured when |
|---|---|---|
| `COD` — cash on delivery | All orders; default selection | On delivery, by courier |
| `CARD` — card/wallet via gateway | All orders | Before order confirmation |
| `BANK_TRANSFER` — manual transfer + proof upload | Orders ≥ PKR 5,000 (config) | Verified manually by admin |

Stripe is unavailable in Pakistan; the card gateway is one of Safepay / PayFast behind a provider interface, decided by config, not code changes:

```ts
interface PaymentProvider {
  createSession(order): Promise<{ redirectUrl, providerRef }>
  verifyWebhook(rawBody, signature): WebhookEvent   // signature check mandatory
  refund(payment, amountPaisa): Promise<RefundResult>
}
```
Rule: **no gateway-specific code outside the provider adapter.** Webhook routes, order logic, and admin UI speak only the interface.

## Payment record states

```
PENDING ──► PAID ──► PARTIALLY_REFUNDED ──► REFUNDED
   │          └────────────────────────────► REFUNDED
   ├──► FAILED (retryable while order is PENDING_PAYMENT)
   └──► EXPIRED (reservation timeout)
COD path: PENDING ──► COLLECTED (on delivery) ──► (refund via manual transfer → REFUNDED)
```

One order may have multiple Payment attempts (retries); at most one is `PAID`/`COLLECTED`.

## CARD flow

```
Place order → Order PENDING_PAYMENT + Payment PENDING + stock reserved (60 min)
 → provider.createSession() → redirect customer to gateway
 → customer pays on gateway
 → gateway webhook → verify signature → idempotent handler:
      success → Payment PAID → Order PENDING → reservation converted to decrement → receipt email
      failure → Payment FAILED → customer returned to checkout with retry / switch-to-COD options
 → return-URL page NEVER trusts query params for success; it polls order status (webhook is truth)
 → 60 min with no PAID → cron: Payment EXPIRED, Order CANCELLED, reservation released
```

**Webhook rules**
- Verify signature before parsing. Unverifiable → 400, log, alert.
- Idempotent by `providerRef`: replayed webhooks are no-ops returning 200.
- Out-of-order events: a `success` arriving after local EXPIRED → auto-refund initiated + admin alert (customer paid for a cancelled order — must never be silently kept).

## BANK_TRANSFER flow

```
Place order → Order PENDING_PAYMENT + Payment PENDING + reservation
 → instructions page: bank account, exact amount, order # as reference, proof uploader
 → customer uploads screenshot/photo (≤ 5MB, image/pdf) → Payment gains proofUrl → admin notified
 → reservation: 60 min normally, but proof upload extends hold to 24h pending review
 → admin verifies against bank statement:
      approve → Payment PAID → Order PENDING (then CONFIRMED)
      reject  → Payment FAILED + reason → customer emailed, may re-upload within hold window
```

## COD flow
- Order goes straight to PENDING with stock decremented; Payment `PENDING` rides along.
- On `DELIVERED`, Payment → `COLLECTED`. Courier remits per their cycle; reconciliation is an admin bookkeeping view (P2), not blocking.
- Refused delivery → order path in [ORDER_LIFECYCLE.md §Edge cases](ORDER_LIFECYCLE.md); Payment stays PENDING then order cancels.

## Refunds

| Original method | Mechanism | SLA target |
|---|---|---|
| CARD | `provider.refund()` — automatic where gateway supports; else admin console + mark refunded | 5–7 business days |
| BANK_TRANSFER | Manual transfer to customer's account (collected via form); admin records reference # | 3–5 business days |
| COD (post-collection, e.g. returns) | Manual transfer/wallet; details collected in return form | 3–5 business days |

Rules:
- Refund records: amount, method, reference, actor, timestamp; visible on admin order detail and in customer email.
- Partial refunds supported at line-item level (partial returns).

## Money handling rules (global)
- All amounts integer **paisa** end-to-end; format to PKR only at render (`PKR 7,450` — no decimals shown; paisa exist for math safety).
- Totals computed server-side only; client totals are display + echo-check (409 on mismatch, [CHECKOUT_FLOW.md](CHECKOUT_FLOW.md)).
- Gateway credentials in env vars only; webhook endpoints rate-limited and signature-gated; no card data ever touches our servers (gateway-hosted page).

## Failure-mode summary
| Scenario | Outcome |
|---|---|
| Gateway down at checkout | CARD option shows unavailable banner; COD/bank still work (graceful degradation, [PRD §6](../PRODUCT/PRD.md)) |
| Customer pays twice (retry race) | Second webhook success on a PAID payment → auto-refund duplicate + alert |
| Webhook never arrives | Reconciliation cron polls provider for PENDING payments > 10 min old |
| Amount mismatch (bank transfer short-paid) | Admin rejects with reason "amount mismatch"; customer re-uploads or tops up |
