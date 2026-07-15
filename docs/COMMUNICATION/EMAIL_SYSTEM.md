# Email System — Poshak

The v1 workhorse channel. Dispatched via [NOTIFICATION_SYSTEM.md](NOTIFICATION_SYSTEM.md); provider: **Resend** behind a thin adapter (swap-able like the payment provider).

## Sending identity & deliverability
- Domain: `poshak.pk` (pending purchase — [IMPLEMENTATION_PLAN.md](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)). From: `Poshak <orders@poshak.pk>`; reply-to: `salaam@poshak.pk` (monitored — customers WILL reply to order emails).
- SPF + DKIM + DMARC (`p=quarantine` after warm-up) configured at domain verification — deliverability is a launch-checklist item, not an afterthought.
- **Until the domain exists:** Resend sandbox delivers only to the owner's inbox — a hard launch blocker, tracked in the plan.
- Free-tier cap 100 emails/day ≈ 20–25 orders/day (4 lifecycle emails each) — monitor and upgrade at 70% ([MONITORING.md](../DEVOPS/MONITORING.md)).

## Templates (react-email, `emails/` directory)
Shared layout: maroon-900 header band + ivory body per [BRAND_GUIDELINES.md §Applications](../DESIGN_SYSTEM/BRAND_GUIDELINES.md); colors/type from the **generated** `tokens.ts` — emails re-brand from the same single file ([DESIGN_TOKENS.md §Emails](../DESIGN_SYSTEM/DESIGN_TOKENS.md)).

| Template | Key content beyond the event |
|---|---|
| order-placed | Items, total, **"keep PKR X ready"** (COD), track link (guest token), policy footer |
| order-confirmed | Delivery estimate text |
| order-shipped | Courier + tracking number linked, delivery tips |
| order-delivered | Return-window reminder (dated), review nudge (post-launch) |
| order-cancelled | Reason (customer-initiated: confirmation; store-initiated: apology + refund note) |
| refund-issued | Amount, method, reference, SLA |
| return-decision / return-received | Instructions / QC outcome |
| auth: reset-password, verify-email | Single-purpose, 30-min/24-h TTL noted |
| back-in-stock | Product card + straight-to-PDP CTA |
| admin-daily-digest | To-confirm / to-ship / low-stock counts |

## Rendering rules
600px single column, table-layout (email clients…), system-font fallback stack, fixed-width images ([IMAGE_OPTIMIZATION.md §email](../MEDIA/IMAGE_OPTIMIZATION.md)), dark-mode-safe colors (no pure white text on transparent), every template has plaintext alternative, all links absolute HTTPS. Subject lines: content-first, ≤ 45 chars, at most one emoji ("Your Poshak order is on its way 🎉").

## Testing & ops
Template previews render in dev (`/dev/emails` route, react-email preview) · litmus-style manual pass on Gmail app (Android — the audience), Gmail web, Outlook before launch · send failures → NotificationLog + retry queue · bounce/complaint webhooks from Resend mark addresses (hard bounce = no further sends, surfaced in admin).
