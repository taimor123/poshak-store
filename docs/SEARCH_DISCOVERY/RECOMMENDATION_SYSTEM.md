# Recommendation System — Poshak

V1 is deliberately simple and fully explainable; data-driven recommendations wait for order volume ([FUTURE_ROADMAP.md §Horizon 3](../PRODUCT/FUTURE_ROADMAP.md)).

## V1 surfaces (rule-based, no ML)

| Surface | Logic |
|---|---|
| PDP "You may also like" | Same leaf category, in stock, ± one price band, exclude self; order: popularity → newest; max 8 ([SCREEN_SPECIFICATIONS.md §PDP](../UX_UI/SCREEN_SPECIFICATIONS.md)) |
| PDP "More colors" | Sibling products by `designCode` ([COLOR_VARIANTS.md](../FASHION_DOMAIN/COLOR_VARIANTS.md)) — rendered above related, it's the strongest signal we have |
| Home "Bestsellers" | popularityScore top-N in stock ([SORTING_LOGIC.md](SORTING_LOGIC.md)) |
| Home "New In" | publishedAt window |
| Empty search/cart rescue rails | Bestsellers ([EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md)) |
| Order confirmation | None in v1 — post-purchase upsell clutters the reassurance moment; revisit with data |
| Recently viewed (P1) | Client-side list (localStorage, 12 ids, no PII), rendered as a PDP rail |

## Implementation
`catalog.service.getRelated(productId)` — one query, cached with the product's tag (invalidates together). Rails degrade to hidden on failure — never break a page for a recommendation ([ERROR_HANDLING.md §fail soft](../BACKEND/ERROR_HANDLING.md)).

## Horizon 2/3 upgrade path (design intent, not build)
1. **Co-purchase matrix** ("customers who bought X also bought Y") once ≥ 1,000 orders — nightly batch job into a `RelatedProduct(productId, relatedId, score)` table; same rail components, swapped source.
2. Occasion/fabric affinity boosts from browse sessions (privacy-respecting, aggregate only).
3. Personalized home rails — requires accounts + consent framing; explicitly **not** before the store earns trust, and never "because you looked at" copy that feels surveilled ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)).

Guardrails that survive any upgrade: recommendations never surface sold-out items first, never manipulate price perception, and every rail keeps a human-readable name for *why* ("More like this", "Often bought together") — no black-box "For you" without an explanation affordance.
