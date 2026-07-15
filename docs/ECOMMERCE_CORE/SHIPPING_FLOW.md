# Shipping Flow — Poshak

Single dispatch location (Lahore) shipping nationwide via third-party couriers. V1 is courier-manual (tracking numbers entered by admin); courier API integration is Horizon 2 ([FUTURE_ROADMAP.md](../PRODUCT/FUTURE_ROADMAP.md)).

## Zones & fees (`ShippingZone` table — admin-editable, never hard-coded)

| Zone | Cities (examples) | Fee (launch) | Estimate text |
|---|---|---|---|
| A | Lahore | PKR 200 | "1–2 working days" |
| B | Karachi, Islamabad, Rawalpindi, Faisalabad, Multan + major cities | PKR 300 | "2–3 working days" |
| C | Other cities/towns on courier network | PKR 350 | "3–5 working days" |

- Free shipping when `subtotal ≥ freeShippingThreshold` (StoreConfig; launch value PKR 5,000).
- City list = courier-serviceable cities seeded from the courier's coverage sheet; unlisted city → checkout blocks with "We can't deliver there yet — WhatsApp us" (capture, don't fail silently).
- Fee resolves at city selection in checkout; the cart shows "estimated" until then ([CHECKOUT_FLOW.md](CHECKOUT_FLOW.md)).

## Couriers
Primary: **TCS or Leopards** (owner picks per rates/COD-remittance terms); PostEx as COD-specialist alternative. The `Order.courier` field is an enum admins choose at ship time — multiple couriers coexist. COD remittance reconciliation is bookkeeping (admin view P2), not order logic.

## The flow

```
CONFIRMED → admin [Mark packed] → packing slip printed (order#, items+SKUs, address, phone, COD amount, notes)
PACKED    → courier pickup / drop-off → admin enters courier + tracking # → [Mark shipped]
          → customer email with tracking link (courier's public tracking URL template per courier)
SHIPPED   → courier attempts delivery (COD: collects cash)
          ├─ delivered → admin marks DELIVERED (daily reconciliation vs courier report)
          ├─ attempt failed → courier retries (up to 3) — no status change our side
          └─ refused / unreachable ×3 → returned-to-origin → admin: CANCELLED + restock
                                        (phone flagged for COD-risk review — P2)
```

Status semantics and side effects are owned by [ORDER_LIFECYCLE.md](ORDER_LIFECYCLE.md); this doc adds the logistics detail.

## Rules
1. **Tracking number + courier are mandatory** to enter SHIPPED — the transition is blocked without them.
2. Packing slip includes the COD amount prominently — courier collection errors are the top COD dispute source.
3. Address quality gates: line1 ≥ 10 chars, phone validated at checkout; admin sees a "call before dispatch" hint on orders with notes.
4. Delivery estimates are zone *text*, not computed promises; never show a specific date we can't control.
5. Multi-parcel orders (rare at launch): one tracking number per order in v1 — split-shipment support is deliberately deferred.
6. Weather/strike delays: announcement bar message via StoreConfig, not per-order edits.

## Customer-facing surfaces
PDP delivery row (zone-agnostic text: "Delivery 1–5 working days · COD available") · checkout (exact fee + estimate on city select) · shipped email + tracking page ([ORDER_LIFECYCLE.md §Notifications](ORDER_LIFECYCLE.md)) · shipping policy static page (fees table rendered from ShippingZone data — one source).
