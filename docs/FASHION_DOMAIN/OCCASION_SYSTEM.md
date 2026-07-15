# Occasion System — Poshak

Occasion is how Pakistani customers *think* ("I need something for a mehndi"), while category is how inventory *is*. Occasion is therefore an **attribute + merchandising layer**, never a category ([CATEGORY_TAXONOMY.md §Occasion](CATEGORY_TAXONOMY.md)).

## Occasion values (`occasion` attribute — SELECT, filterable)

| Value | Customer meaning | Typical categories | Price gravity |
|---|---|---|---|
| Casual | Home, errands, everyday | Kurtis, unstitched everyday | Low |
| Daily Wear | Polished everyday, gatherings at home | Pret 2/3-piece | Low-mid |
| Office | Workwear-appropriate cuts/colors | Pret, subdued formals | Mid |
| Semi-Formal | Dinners, small events | Semi-formal, dressy pret | Mid-high |
| Formal | Weddings-guest, big events | Luxury formal, maxis, sarees | High |
| Wedding | Mehndi/baraat/walima guest & family | Heavy formals, lehengas | Highest |
| Eid | Festive but daytime-fresh | Special-edit pret & unstitched | Mid-high |

One value per product (the *primary* occasion). If a piece honestly spans two, pick the higher-intent one — customers filter up, not down.

## The Pakistani retail calendar (drives merchandising, seeded in a `SeasonCalendar` config)

| Window | Peak | Merchandising response |
|---|---|---|
| Feb–Jun | Lawn season | "Lawn '2X" hero + unstitched front-loaded |
| Ramadan → Eid-ul-Fitr (lunar, moves ~11 days/yr) | Biggest spike, last 10 days | Eid Edit collection; delivery-cutoff banner ("order by X for Eid") |
| Eid-ul-Adha | Secondary spike | Lighter Eid push |
| Sep–Nov | Wedding season ramp | Formals/wedding occasion surfaced |
| Nov–Feb | Peak weddings + winter | Velvet/khaddar + wedding merchandising |
| Year-round | — | Daily wear is the baseline floor |

Lunar dates are entered yearly by the admin (config), never computed — Eid depends on moon sighting and delivery-cutoff honesty matters more than automation ([BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)).

## Where occasion surfaces
- **Filter facet** on every listing page ([FILTER_SYSTEM.md](../SEARCH_DISCOVERY/FILTER_SYSTEM.md)).
- **Collections** pair occasion + season ("Eid Edit" = occasion:Eid ∩ new arrivals) — auto-query where possible, hand-curated for hero placement ([FEATURE_SPECIFICATION.md §1.6](../PRODUCT/FEATURE_SPECIFICATION.md)).
- **Search synonyms:** "mehndi dress" → occasion Wedding + color Mehndi Green boost; "shadi" → Wedding ([SEARCH_STRATEGY.md](../SEARCH_DISCOVERY/SEARCH_STRATEGY.md)).
- **Delivery-cutoff messaging** before Eid/event peaks (announcement bar via StoreConfig).
- PDP attribute row + related-products bias toward same occasion (P1 ranking tweak).

## Rules
1. Occasion never gates visibility — a Wedding formal is browsable in March; the calendar changes *emphasis*, not existence.
2. No occasion-based price manipulation (no "Eid surge pricing") — brand law.
3. Occasion copy stays secular-neutral and inclusive; Eid content is celebratory, never preachy.
