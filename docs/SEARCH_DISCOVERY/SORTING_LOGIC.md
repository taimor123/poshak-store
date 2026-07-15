# Sorting Logic — Poshak

Four sorts, deterministic and honest. Applied via `?sort=` ([FILTER_SYSTEM.md §URL](FILTER_SYSTEM.md)).

## Sort definitions

| Key | Label | Order |
|---|---|---|
| `new` (default) | Newest | `publishedAt DESC` |
| `price-asc` | Price: low to high | effective price ASC |
| `price-desc` | Price: high to low | effective price DESC |
| `popular` | Most popular | 30-day ordered-units DESC |

## Universal rules
1. **Sold-out products sort last within every sort** (stable sub-ordering by the active key). Findable, never promoted.
2. Deterministic tiebreak: `…, createdAt DESC, id` — cursors stay stable under concurrent inserts.
3. **Effective price** = current sale price (what the customer pays), so a 4,150-on-sale item sorts below a 4,500 regular item in `price-asc`. Compare-at never participates.
4. Popularity = `SUM(OrderItem.qty)` over non-cancelled orders, trailing 30 days, computed by a nightly cron into `Product.popularityScore` (denormalized — sorting never runs the aggregate live). Cold-start: new products score 0 — which is exactly why `new` is the default sort, not `popular`.
5. No "Recommended/Featured" pseudo-sort in v1 — every sort is explainable to a customer in one sentence (honesty rule, [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)). Merchandising happens via collections, not opaque ranking.

## Where sorts apply
Category, search (default there = relevance rank first, then the four selectable sorts — [SEARCH_STRATEGY.md](SEARCH_STRATEGY.md)), collections (manual collections honor curator order as default "Featured" — the one curated exception, labeled "Featured" because it literally is curated).

## Auto-collection ordering
New In = `publishedAt DESC` · Sale = discount-% DESC · Bestsellers = popularityScore DESC ([PRODUCT_LIFECYCLE.md §Derived signals](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)).
