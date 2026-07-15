# Refund Policy — Poshak

The business policy behind refunds. Operational execution: [RETURN_FLOW.md](../ECOMMERCE_CORE/RETURN_FLOW.md) and [PAYMENT_FLOW.md §Refunds](../ECOMMERCE_CORE/PAYMENT_FLOW.md). The customer-facing "Shipping & Returns" page is written from this doc — the two must never diverge.

## When a refund is owed

| Trigger | Refund | Shipping refunded? | Return courier cost |
|---|---|---|---|
| Cancellation before shipment | Full order amount (prepaid) / nothing owed (COD) | ✅ | n/a |
| Return: wrong size / changed mind / not-as-described | Item price | ❌ (original shipping kept) | Customer pays |
| Return: damaged, defective, or wrong item shipped | Full order amount | ✅ | We reimburse (flat PKR 300) |
| Lost parcel (courier claim settled) | Full order amount | ✅ | n/a |
| Exchange | No money moves ([EXCHANGE_FLOW.md](../ECOMMERCE_CORE/EXCHANGE_FLOW.md)) | — | Free (goodwill flag) |

## Conditions
- Window: 7 calendar days from delivery (`returnWindowDays` in StoreConfig — the code reads config, this doc records the *decision*).
- Item condition: unworn, unwashed, tags attached; unstitched packets uncut and complete.
- Final-sale items (flagged per product, shown on PDP before purchase) are refund-eligible **only** for damage/wrong-item — never for size/preference.
- Refunds settle only after QC passes on the received item; QC photos protect both sides.

## How money returns

| Paid via | Refunded via | SLA (after QC) |
|---|---|---|
| COD (cash) | Bank / JazzCash / Easypaisa transfer to details the customer provides | 3–5 working days |
| Card (post-launch) | Same card via gateway | 5–7 working days |
| Bank transfer (post-launch) | Bank transfer back | 3–5 working days |

Rules: refunds go to the payer, never third parties · every refund gets a reference number surfaced in the email · partial refunds at line-item level for partial returns · no store-credit-only refunds ever (credit may be *offered* as an option post-launch, never forced).

## Non-refundable
Original shipping on preference-based returns · COD handling isn't charged so nothing to refund · gift packaging (if introduced).

## Disputes over this policy
Escalation path and evidence standards: [DISPUTE_MANAGEMENT.md](DISPUTE_MANAGEMENT.md). The owner may exception in the customer's favor at will (goodwill overrides are logged with reason); exceptions against the customer require the dispute process.

## Policy-change protocol
Changes update: this doc → StoreConfig values → the static policy page → order-confirmation email footer. Orders are governed by the policy at *placement time* — tightening never applies retroactively.
