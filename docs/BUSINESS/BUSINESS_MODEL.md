# Business Model — Poshak

Single-vendor retail: **Poshak owns its inventory and sells it directly.** There is no marketplace, no third-party sellers, no commissions, and no rentals — the template docs for those (MARKETPLACE_RULES, SELLER_RULES, COMMISSION_MODEL, RENTAL_RULES) are intentionally absent ([00_PROJECT_VISION.md §Scope notes](../00_PROJECT_VISION.md)).

## Revenue
One stream: product margin. `revenue = Σ(sale price − landed cost)` per unit sold.

| Segment | Price band (PKR) | Target gross margin | Volume role |
|---|---|---|---|
| Unstitched suits | 2,000–8,000 | 35–45% | Seasonal volume driver (lawn Feb–Jun, khaddar Oct–Jan) |
| Ready-to-wear / pret | 2,500–9,000 | 40–50% | Year-round bread & butter, repeat purchases |
| Formals / semi-formals | 12,000–60,000 | 45–55% | AOV & profit driver, event-season peaks |

Landed cost per SKU (purchase + inward freight + packaging) is tracked outside the app in v1 (owner's sheet); a `costPaisa` field exists in the schema for future margin reporting.

## Cost structure (launch)
- **Variable per order:** courier fee (partially passed through; free-shipping threshold eats it above PKR 5,000), packaging (~PKR 60), payment cost (COD remittance fees ~1–2%; card gateway ~2.5% post-launch), returns/refusals (budget 10% of orders at ~PKR 400 each round trip).
- **Fixed:** infra ≈ 0 (free tiers — [IMPLEMENTATION_PLAN.md](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)), domain ~PKR 4,000/yr, photography, and marketing (Instagram/TikTok ads — the dominant spend).
- **People:** owner + Bilal-role operator part-time at launch.

## Unit economics guardrails (why product rules exist)
- COD refusal is the #1 economics leak → phone validation, confirmation emails, and (P2) refusal-history prepayment gates ([CHECKOUT_FLOW.md §Anti-abuse](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).
- Sizing returns are the #2 leak → the measurement-first size system is a margin feature, not just UX ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)).
- Free-shipping threshold is set above AOV target to pull baskets up (Sana's multi-packet hauls), reviewed quarterly in StoreConfig.

## Key business metrics (dashboard-visible where possible)
AOV ≥ PKR 6,000 · gross margin ≥ 40% blended · COD refusal < 15% → target < 8% by month 6 · return rate < 8% · repeat purchase ≥ 20% in 90 days · contribution margin positive per order excluding marketing by month 3.

## Growth model
Instagram/TikTok content + ads → PDP deep links (J1 journey) → conversion via trust features → retention via fit-trust earned + seasonal repeat (J2). SEO compounds from month 3 ([SEO_STRATEGY.md](../SEO/SEO_STRATEGY.md)). No paid marketplace listings (Daraz) — margin and brand control stay in-house; revisit only if direct traffic stalls.
