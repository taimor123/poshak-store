# URL Strategy — Poshak

URLs are contracts: readable, stable, lowercase, hyphenated, no trailing slash, HTTPS-only, one canonical host (`www` → apex 301, decided at domain setup).

## URL map

| Surface | Pattern | Example |
|---|---|---|
| Category | `/c/{parent}/{child}` (full path) | `/c/ready-to-wear/kurtis` |
| Product | `/p/{slug}` — slug = `{name-kebab}-{code}` | `/p/gulnar-embroidered-lawn-3pc-0417` |
| Collection | `/collections/{slug}` | `/collections/lawn` |
| Search | `/search?q=` | noindex ([TECHNICAL_SEO.md](TECHNICAL_SEO.md)) |
| Guides | `/guides/{slug}` | `/guides/lawn-vs-cambric` |
| Order (public token) | `/order/{orderNo}?t={token}` | never indexed, never in sitemaps |
| Static | `/about`, `/contact`, `/shipping-returns`, `/privacy` | |

Design choices: product slugs carry the numeric code suffix → uniqueness without ugly cuids, and renames keep the code stable · products are **not** nested under category paths (`/p/` flat) — recategorization doesn't break URLs, breadcrumbs carry the hierarchy · `/c/` and `/p/` prefixes keep the router unambiguous and params parseable.

## Query parameters (the complete vocabulary)
`q` (search) · facets: `size,color,price,fabric,occasion,pieces,stock` · `sort` · `after` (cursor) · `t` (guest token) · `next` (auth redirect, relative-only). Serialization rules in [FILTER_SYSTEM.md §URL](../SEARCH_DISCOVERY/FILTER_SYSTEM.md). **No marketing params minted by us** (utm_* from ads are tolerated inbound, stripped from canonicals).

## Stability & redirects
1. Published slugs are immutable by default; deliberate renames write a 301 row (`Redirect { from, to }`) applied in middleware — chains flattened on write ([TECHNICAL_SEO.md §Redirects](TECHNICAL_SEO.md)).
2. Category restructures 301 the whole subtree (script, not hand-entered).
3. Order-number URLs and email links must work for years — `orderNo` format never changes shape retroactively; token scheme rotation would keep a legacy verifier ([API_DESIGN.md §Contract stability](../BACKEND/API_DESIGN.md)).
4. Nothing meaningful is ever behind a fragment (`#`) — fragments are for in-page anchors only.

## Slug hygiene
Generated from names via one `slugify` util (ASCII, transliterate nothing — names are already Latin-script), collision → `-2` suffix with a warning, profanity/reserved-word list (`admin`, `api`, `cart`…) blocked at generation ([VALIDATION_RULES.md `zSlug`](../BACKEND/VALIDATION_RULES.md)).
