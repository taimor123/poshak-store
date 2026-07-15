# Product Vision — Poshak

## One-liner
Poshak is an online boutique for Pakistani ladies' eastern wear — unstitched suits, ready-to-wear pret, and formals — where a small admin team curates and sells inventory, and customers buy with a checkout experience built for the Pakistani market.

## The problem
Women shopping for eastern wear online in Pakistan face three recurring problems:

1. **Sizing uncertainty.** Every brand's "Medium" is different. Ready-to-wear shalwar kameez adds cut complexity (kameez length, trouser style), and unstitched fabric needs entirely different information. Returns are painful, so buyers hesitate.
2. **Fabric and detail can't be judged from photos.** Lawn vs. cambric, embroidery vs. print — low-quality listings hide exactly what determines whether a suit is worth the price.
3. **Fragmented trust.** Instagram sellers dominate, but ordering via DM has no order tracking, no returns policy, and no payment protection.

## The solution
A focused storefront that solves each problem directly:

- **Sizing you can trust** — every stitched product carries a measurement-level size chart (not just S/M/L labels), with per-product overrides when a cut runs small or large; unstitched products list fabric contents and yardage instead. See [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md).
- **Honest, detailed listings** — enforced photo standards (flat lay + detail shots of work/embroidery) and a structured attribute system covering fabric, work type, and what's included in the suit. See [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md) and [PRODUCT_ATTRIBUTE_SYSTEM.md](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md).
- **Real ecommerce plumbing** — carts, order tracking, COD + online payments, email notifications, and a returns process. See [ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md).

## Who it's for
- **Primary:** women 18–45 in urban Pakistan buying casual, semi-formal, and formal eastern wear online (see [USER_PERSONAS.md](USER_PERSONAS.md)).
- **Secondary:** the store admin — a small team (1–3 people) who need to add products, manage stock, and fulfil orders without technical skills.

## What we are NOT (v1 scope guardrails)
- Not a multi-vendor marketplace. One store, one admin team, one inventory.
- Not a rental service. All items are sold, never rented.
- Not a stitching/tailoring service (unstitched fabric is sold as-is).
- Not international-first. PKR pricing, Pakistan shipping zones. International is a later phase.
- Not a social platform. No user-generated content beyond product reviews (and those are post-v1).

## Success metrics
| Metric | Target (first 6 months) |
|---|---|
| Checkout conversion (cart → paid order) | ≥ 35% |
| Return rate due to sizing | < 8% |
| Repeat purchase rate | ≥ 20% |
| Average order value | ≥ PKR 6,000 |
| Admin time to list a product | < 5 minutes |

## Product principles
1. **Reduce sizing anxiety at every step.** Measurements over labels, photos over illustrations, honest fit notes. Unstitched and stitched are different products with different information needs — never force one's UI onto the other.
2. **COD is not a fallback — it's the default.** Most customers will choose cash on delivery; the flow must treat it as first-class.
3. **Mobile is the storefront.** Assume 80%+ of traffic is mobile. Desktop is the admin's environment.
4. **Admin simplicity beats admin power.** A product should be listable from a phone camera roll in minutes.
5. **Every state is visible.** Customers always know where their order is; admins always know what needs action.

## Roadmap horizons
- **V1 (this build):** catalog, cart, checkout (COD + online payment), order management, size system with overrides, admin panel.
- **V1.5:** reviews with photos, wishlist sharing, promo codes, WhatsApp order notifications, seasonal collection landing pages (lawn season, Eid edits).
- **V2:** loyalty program, stitching add-on service for unstitched suits, international shipping for the diaspora market, multi-currency.

## Related documents
- [PRD.md](PRD.md) — detailed requirements
- [FEATURE_SPECIFICATION.md](FEATURE_SPECIFICATION.md) — feature-by-feature behavior
- [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md) — how Poshak looks and speaks
