# MVP Scope — Poshak

The single authority on **what is in and out of the first launch**. Derived from the owner Q&A of 2026-07-10 (see [IMPLEMENTATION_PLAN.md](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)). If a feature isn't in the IN table, it does not get built before launch — add it here first via [CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md).

## IN — launch scope

| Area | Included |
|---|---|
| Catalog | Categories (Unstitched, Ready to Wear, Formals), filters/sort/search, PDP with size charts + overrides (stitched) and fabric-contents (unstitched) |
| Cart | Guest + account carts, merge on login, revalidation rules |
| Checkout | Single-page, guest + logged-in, **COD only**, shipping zones, atomic order placement |
| Orders | Tracking page (guest token + account), self-serve cancellation (pre-shipment), lifecycle emails |
| Accounts | Email+password & Google login, saved addresses, order history, password reset |
| Admin | Dashboard action cards, product CRUD (both product modes), inventory with audit ledger, order queue with guarded transitions, packing slip, StoreConfig, category/attribute management |
| Platform | Mobile-first storefront, SEO baseline (SSR, structured data, sitemap), transactional email, rate limiting, Sentry |

## OUT — explicitly not in MVP (with the trigger that pulls each in)

| Feature | Enters when |
|---|---|
| Card/wallet payments (Safepay/PayFast) | Merchant account approved + first 100 COD orders shipped |
| Bank transfer + proof upload | First customer asks to prepay a ≥ PKR 15,000 order (expected quickly — build first post-launch) |
| Self-serve returns UI | Manual WhatsApp returns exceed ~5/week ([RETURN_FLOW.md](../ECOMMERCE_CORE/RETURN_FLOW.md) is spec-ready) |
| Exchanges | Same trigger as returns ([EXCHANGE_FLOW.md](../ECOMMERCE_CORE/EXCHANGE_FLOW.md)) |
| Wishlist, back-in-stock alerts | Post-launch batch 2 |
| Collections landing pages (Eid/Lawn) | First seasonal campaign |
| Reviews & ratings | ≥ 200 delivered orders (enough volume for authentic reviews) |
| Promo codes | First marketing campaign that needs them |
| Bridal category | Bridal stock exists |
| WhatsApp/SMS notifications | Email proves insufficient (COD confirmation rate < 80%) |
| Recommendations beyond "related in category" | ≥ 1,000 orders of data |
| Bulk product import | SKU count approaches 200 |

## Guardrails
- **Schema is built for the full spec** even where UI is deferred (returns tables, payment provider fields exist from day one — migrations are cheap now, painful live).
- Deferred ≠ undesigned: every OUT feature above already has a spec doc; building it later is execution, not design.
- MVP quality bar is not reduced: the release criteria in [PRD.md §8](PRD.md) and the QA checklist ([QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md)) gate launch.

## MVP success definition (first 60 days)
≥ 50 delivered orders · COD refusal rate < 15% · sizing-related return rate < 8% · admin daily ops ≤ 1 hr · zero oversells · Lighthouse mobile ≥ 85 maintained.
