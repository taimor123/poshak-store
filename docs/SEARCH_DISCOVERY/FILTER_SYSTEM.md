# Filter System — Poshak

Faceted filtering across category, search, and collection pages. Facet *values* come from the attribute system ([PRODUCT_ATTRIBUTE_SYSTEM.md](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md)) — never hard-coded lists.

## Facets (v1)

| Facet | Type | Source | Notes |
|---|---|---|---|
| Size | multi | SizeDefinitions | Matches **in-stock** variants only; excludes unstitched ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)) |
| Color | multi + swatch | color registry | Swatch chips ([COLOR_VARIANTS.md](../FASHION_DOMAIN/COLOR_VARIANTS.md)) |
| Price | range slider + presets | — | Presets: <2.5k / 2.5–5k / 5–10k / 10–25k / 25k+ (PKR) |
| Fabric | multi | fabric attribute | |
| Occasion | multi | occasion attribute | |
| Pieces | multi | pieces attribute | Prominent in Unstitched |
| Availability | toggle | stock | "In stock only" |

## Semantics
- **OR within a facet, AND across facets:** `size=(M|L) AND fabric=(Lawn) AND price≤5000`.
- Facet counts are computed against *the other* active facets (multi-select disjunctive counting) — checking Lawn doesn't zero the other fabric counts.
- Values with zero matches under current constraints hide (except already-selected ones, shown with count 0 and clearable).
- Sold-out products: excluded by size facet logic inherently; included otherwise unless "In stock only".

## URL contract (the state lives here — [STATE_MANAGEMENT.md](../FRONTEND/STATE_MANAGEMENT.md))
```
/c/ready-to-wear/kurtis?size=M,L&fabric=lawn&price=0-5000&sort=price-asc&after=<cursor>
```
Comma-joined multi values, stable param order when serializing (shareable URLs dedupe), unknown params/values dropped silently on parse (`parseCatalogParams` — [ROUTING_STRUCTURE.md](../FRONTEND/ROUTING_STRUCTURE.md)). Filter changes reset the cursor. Filtered pages: `noindex` beyond whitelisted single-facet URLs ([TECHNICAL_SEO.md](../SEO/TECHNICAL_SEO.md)).

## UI (`FilterPanel` — [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md))
- Desktop: sticky left sidebar, facet groups as accordions (first two open).
- Mobile: bottom sheet; Apply button shows live count ("Show 34 items"); changes stage until Apply (no thrash-refetching on every tap).
- Applied filters render as dismissible chips above the grid + "Clear all"; the filter trigger badge shows active count.
- Every control keyboard/a11y per [ACCESSIBILITY_GUIDELINES.md](../UX_UI/ACCESSIBILITY_GUIDELINES.md).

## Implementation notes
One SQL builder in `catalog.service` handles facet application + counting (grouped queries over the category-narrowed set — no per-facet round trips). Performance posture: category+status index narrows first; facet math on the shortlist is cheap at this scale ([INDEXING_STRATEGY.md §Principles](../DATABASE/INDEXING_STRATEGY.md)).
