# Search Engine Optimization (Discovery) — Poshak

How *on-site* search & discovery surfaces interact with *external* SEO. The full SEO program lives in [../SEO/](../SEO/SEO_STRATEGY.md) — this doc covers only the overlap owned by search/discovery.

## Indexability rules for discovery pages

| Page type | Indexable? | Why |
|---|---|---|
| Category pages (clean, unfiltered) | ✅ canonical | The primary SEO landing surfaces ([PRODUCT_SEO.md](../SEO/PRODUCT_SEO.md)) |
| Single-facet filtered URLs on a whitelist (e.g. `?fabric=lawn` under Unstitched) | ✅ with self-canonical | These match real query demand ("unstitched lawn suits online") |
| Multi-facet / price / sort / cursor URLs | ❌ `noindex,follow` + canonical to clean category | Infinite crawl-space protection |
| On-site search results (`/search?q=`) | ❌ `noindex` + robots-disallowed | Search-results-in-search-results is a quality penalty |
| Collections | ✅ | Seasonal landing pages are link magnets ("Lawn '26") |

Canonical + robots implementation: [TECHNICAL_SEO.md](../SEO/TECHNICAL_SEO.md); whitelist lives in config with the synonym table.

## Internal-linking duties of discovery
- Category pages link: parent, children, whitelisted facet links ("Shop by fabric: Lawn · Cambric…") — crawl paths + anchor text in one move.
- Related-products rails ([RECOMMENDATION_SYSTEM.md](RECOMMENDATION_SYSTEM.md)) are the PDP-to-PDP link graph — keep them server-rendered (crawlable), never client-only.
- Breadcrumbs everywhere with `BreadcrumbList` schema ([STRUCTURED_DATA.md](../SEO/STRUCTURED_DATA.md)).
- Zero-result on-site queries with real volume ([SEARCH_STRATEGY.md §logging](SEARCH_STRATEGY.md)) are *content demand signals* → feed [CONTENT_STRATEGY.md](../SEO/CONTENT_STRATEGY.md) (guide pages) and merchandising (stock what people ask for).

## Pagination
Infinite scroll is progressive enhancement over real cursor URLs (`?after=`) that render server-side — crawlers and no-JS get working paginated pages; canonical of paginated pages points to themselves (page-1 canonical pattern deprecated), first page stays the clean URL.
