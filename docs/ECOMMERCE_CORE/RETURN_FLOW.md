# Return Flow — Poshak

Operational spec for returns. Policy terms (customer-facing rules) live in [REFUND_POLICY.md](../BUSINESS/REFUND_POLICY.md); order-status mechanics in [ORDER_LIFECYCLE.md](ORDER_LIFECYCLE.md). **MVP note:** the self-serve UI is post-launch ([MVP_SCOPE.md](../PRODUCT/MVP_SCOPE.md)); until then admins execute this same flow from WhatsApp requests — the states and data model are identical.

## Eligibility (computed, not judged)
- Window: ≤ `returnWindowDays` (StoreConfig, 7) after DELIVERED timestamp.
- Per line item: `product.isFinalSale == false`; unworn/unwashed with tags (declared by customer, verified at QC).
- Unstitched packets: returnable only if uncut/complete — a cut packet is not resalable (stated on PDP and in policy).
- Reasons: `wrong-size`, `damaged-defective` (photos required), `wrong-item` (photos required), `not-as-described`, `changed-mind`.

## State machine (`ReturnRequest.status`)

```
REQUESTED ──approve──► APPROVED ──parcel received──► RECEIVED ──QC──► REFUNDED (terminal)
    │                                                        │
    └──reject (reason) ──► REJECTED (terminal)               └─ QC fail → REJECTED-after-QC
                                                                (item returned to customer, courier fee theirs)
```

| Transition | Actor | Side effects |
|---|---|---|
| create REQUESTED | Customer (or admin on behalf) | Admin notified; order → RETURN_REQUESTED |
| → APPROVED | Admin | Email with return instructions (courier drop-off / pickup arrangement) |
| → REJECTED | Admin (reason mandatory) | Email with reason; order → COMPLETED |
| → RECEIVED | Admin on parcel arrival | QC checklist opens |
| QC per item | Admin | `SELLABLE` → restock via `inventory.adjust(reason: RETURN)`; `DAMAGED` → write-off, no restock |
| → REFUNDED | System after refund recorded | Refund per matrix below; email *refund issued*; order → RETURNED |

## Refund execution

| Original payment | Method | Target SLA |
|---|---|---|
| COD | Bank/JazzCash/Easypaisa transfer — details collected in the return form (`refundBankDetails`) | 3–5 working days after QC |
| Card (post-launch) | Gateway refund via provider adapter | 5–7 working days |

Amounts: item price always; original shipping refunded only for `damaged-defective` / `wrong-item`, which also earn return-courier reimbursement (flat PKR 300 credit) — encoded in the refund calculator, not ad-hoc.

## Partial returns
Line-item granularity: `ReturnItem` rows with qty. Order shows line-level return status; order status moves to RETURNED only when every requested line settles. One open ReturnRequest per order at a time.

## Abuse guards
- Photo requirement enforced for damage/wrong-item claims before APPROVED.
- Serial-returner signal (≥ 3 returns in 90 days) surfaces as an admin banner on the request — human judgment, no auto-block.
- QC photos taken on receipt protect against "returned a different item" disputes ([DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)).

## Metrics
Return rate by reason (sizing returns feed the [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md) feedback loop — a product with >15% wrong-size returns gets its chart/fit-note reviewed), QC fail rate, refund SLA compliance.
