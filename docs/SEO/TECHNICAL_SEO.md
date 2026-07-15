# Technical SEO — Poshak

The crawl/index/render mechanics. Implemented mostly in Next.js metadata + route handlers ([NEXTJS_GUIDELINES.md §Metadata](../FRONTEND/NEXTJS_GUIDELINES.md)).

## Indexation map

| Surface | Directive |
|---|---|
| Home, categories, PDPs, collections, static/guides | index,follow + self-canonical |
| Whitelisted single-facet URLs | index,follow + self-canonical ([SEARCH_ENGINE_OPTIMIZATION.md](../SEARCH_DISCOVERY/SEARCH_ENGINE_OPTIMIZATION.md)) |
| Multi-facet/sort/price/cursor URLs | noindex,follow + canonical → clean category |
| /search, /cart, /checkout, /order/*, /account/*, /admin | noindex + robots disallow (checkout/account/admin also auth-gated) |
| Draft/archived products | 404 / 410 respectively ([PRODUCT_LIFECYCLE.md](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)) |

## Core mechanics
- **Rendering:** all indexable pages fully SSR/ISR — content present in initial HTML, no client-only rails on indexable surfaces (related products server-rendered).
- **Sitemap:** `sitemap.ts` — split by type (products/categories/pages), `lastModified` from row timestamps, regenerated daily + on publish events; submitted in GSC.
- **Robots:** `robots.ts` — disallow list above + sitemap pointer.
- **Canonicals:** absolute, lowercase, no trailing slash, query-free except whitelisted facets ([URL_STRATEGY.md](URL_STRATEGY.md)).
- **Redirects:** 301 table for slug changes (products + categories), applied in middleware from the redirect rows; no chains (table stores final target).
- **Status codes:** sold-out product = 200 (still a valid page + notify-me); archived = 410; unknown = 404. 410 tells Google "gone on purpose" — faster deindex.
- **Metadata:** every page `generateMetadata`; title template `%s · Poshak`; unique descriptions (patterns in [PRODUCT_SEO.md](PRODUCT_SEO.md)); OG/Twitter cards with generated 1200×630 images (`/api/og/[slug]`).
- **Structured data:** per [STRUCTURED_DATA.md](STRUCTURED_DATA.md).
- **Performance as ranking factor:** CWV budgets are SEO budgets — LCP < 2.5s, CLS < 0.1, INP < 200ms ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)); field data watched in GSC CWV report.
- **hreflang:** none in v1 (one locale: en-PK). `<html lang="en">`; revisit with internationalization (Horizon 3).

## Crawl-budget hygiene
Faceted URL space is the main risk → the noindex+canonical policy above, `nofollow` NOT used internally (follow everything, control indexation not discovery), cursor params in sitemap never, and GSC crawl-stats reviewed monthly for parameter-URL waste.

## PR checklist (routes/metadata changes)
Canonical correct? · indexation directive matches the map? · metadata unique? · structured data valid (Rich Results test)? · redirects for any renamed path? · sitemap reflects the change?
