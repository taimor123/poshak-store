# Future Roadmap — Poshak

Post-MVP horizons. Sequencing is intent, not commitment — each horizon re-plans on real data. MVP itself: [MVP_SCOPE.md](MVP_SCOPE.md).

## Horizon 1 — "Complete the store" (months 1–3 after launch)
Goal: remove the manual workarounds MVP shipped with.
1. **Bank transfer + proof upload** — unlocks high-AOV prepaid orders (Farah).
2. **Card/wallet gateway** (Safepay or PayFast) + reservation flow — the dormant [PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md) design goes live.
3. **Self-serve returns & exchanges** — [RETURN_FLOW.md](../ECOMMERCE_CORE/RETURN_FLOW.md) / [EXCHANGE_FLOW.md](../ECOMMERCE_CORE/EXCHANGE_FLOW.md).
4. Wishlist + back-in-stock emails.
5. Seasonal collection landing pages (first Eid/lawn campaign).

## Horizon 2 — "Grow trust & basket" (months 3–6)
1. **Reviews with photos** (purchase-verified only; moderation queue).
2. **Promo codes** (percentage/fixed, min-basket, expiry — single-use and campaign codes).
3. WhatsApp order notifications (Business API) — the channel Pakistani customers actually read.
4. COD risk scoring (refusal history by phone → prepayment required).
5. Bridal category launch (high-AOV, appointment-style inquiry flow).
6. Courier API integration (auto tracking updates replace manual reconciliation).

## Horizon 3 — "Expand the market" (months 6–12)
1. **International shipping** for the Pakistani diaspora (UK/US/UAE): multi-currency display (PKR base), international zones, prepayment-only.
2. **Stitching add-on service** for unstitched suits (measurement capture form + tailor workflow) — the single biggest conversion unlock for unstitched, and explicitly out of scope until operations can support it.
3. Loyalty program (order-count tiers → free shipping / early access).
4. Recommendations engine upgrade (co-purchase data replaces category-only related products — [RECOMMENDATION_SYSTEM.md](../SEARCH_DISCOVERY/RECOMMENDATION_SYSTEM.md)).
5. Content/SEO moat: fabric guides, size guides, occasion edits ([CONTENT_STRATEGY.md](../SEO/CONTENT_STRATEGY.md)).

## Deliberately never (unless the business itself changes)
Rentals · multi-vendor marketplace · native mobile apps before PWA limits are actually hit · in-house courier fleet · B2B/wholesale portal.

## Re-planning triggers
- Any horizon item may be pulled forward by a trigger in [MVP_SCOPE.md §OUT](MVP_SCOPE.md).
- Quarterly: revisit against the KPIs in [PRODUCT_VISION.md §Success metrics](PRODUCT_VISION.md); kill items that no longer serve a metric.
