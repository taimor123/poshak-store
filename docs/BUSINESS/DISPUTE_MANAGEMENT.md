# Dispute Management — Poshak

How disagreements between customer and store get resolved. Single-vendor context: there is no marketplace arbitration layer — the store IS the counterparty, so the process must be visibly fair to be trusted.

## Dispute types & first-line resolution

| Type | Typical claim | Evidence baseline | Default resolution |
|---|---|---|---|
| Item damaged in transit | "Arrived torn/stained" | Customer photos ≤ 48h of delivery + our pre-dispatch QC photos | Full refund or replacement, we absorb ([REFUND_POLICY.md](REFUND_POLICY.md)) |
| Wrong item shipped | "Ordered Gulnar, got Bano" | Photos + packing-slip SKU check | Correct item rushed + return pickup, we absorb |
| Not as described | "Color/fabric differs from photos" | Photos in daylight vs listing | Standard return; if listing was genuinely off → we absorb courier + fix the listing ([IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)) |
| Fit dispute on chart-accurate item | "M doesn't fit" but measurements match chart | Chart vs claim | Standard size return (customer pays courier) — the chart is the contract |
| COD amount mismatch | "Courier charged more" | Packing slip + courier receipt | Refund difference immediately; escalate to courier |
| Return QC dispute | "They rejected my return unfairly" | QC photos both sides | Owner review (second pair of eyes rule) |
| Non-delivery | "Marked delivered, never received" | Courier POD | Courier claim; customer refunded if POD unverifiable |
| Chargeback (post-launch, card) | Bank-initiated | Full order trail | Respond via gateway with evidence pack |

## Process (all disputes)
1. **Intake:** WhatsApp/email/contact form → logged against the order (admin note + `DISPUTE` tag) within 24h with an acknowledgment to the customer.
2. **Evidence:** both sides' photos + the system trail (OrderEvents, ledger, QC photos, courier records). The audit infrastructure ([AUDIT_LOGGING.md](../SECURITY/AUDIT_LOGGING.md)) exists partly for this.
3. **Decision:** operator proposes; **any decision against the customer requires owner sign-off** (second-eyes rule). Target: resolution ≤ 3 working days.
4. **Communication:** decision + reasoning in writing (email), always with the next step if the customer disagrees.
5. **Closure:** resolution recorded on the order; refunds/replacements execute through the normal flows (never side-channel payments).

## Principles
- **Tie goes to the customer** below PKR 3,000 exposure — goodwill is cheaper than churn and disputes at this size aren't worth the trust damage.
- Every we-absorb resolution feeds a root-cause note: listing fixed, packing step added, courier flagged. Disputes are QA signals.
- No public arguing (reviews/social): one public response max, resolution happens in private channels.
- Repeat-abuse pattern (≥ 3 suspicious claims/90 days) → prepayment-only flag with owner approval; never a silent ban ([CUSTOMER_RULES.md §Misuse](CUSTOMER_RULES.md)).

## Legal backstop
Consumer protection: Punjab Consumer Protection Act applies (Lahore jurisdiction stated in Terms). Realistically, WhatsApp-speed fairness prevents courtrooms; the Terms page documents jurisdiction for completeness.
