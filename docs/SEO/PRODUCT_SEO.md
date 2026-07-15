# Product SEO — Poshak

How catalog pages earn rankings. Technical plumbing: [TECHNICAL_SEO.md](TECHNICAL_SEO.md); schema: [STRUCTURED_DATA.md](STRUCTURED_DATA.md).

## PDP formula

| Element | Pattern |
|---|---|
| Title tag | `{Product name} – {Fabric} {Pieces/Type} | Poshak` → "Gulnar – Embroidered Lawn 3-Piece | Poshak" (≤ 60 chars; name already carries fabric+type per [PRODUCT_DESCRIPTION_GUIDELINES.md §Naming](../FASHION_DOMAIN/PRODUCT_DESCRIPTION_GUIDELINES.md)) |
| Meta description | Auto-template: "{name}: {work} {fabric} {type} in {color}. PKR {price}, cash on delivery across Pakistan. Real measurements, 7-day returns." — admin-overridable |
| H1 | Product name (one H1, [TYPOGRAPHY_SYSTEM.md §Implementation](../DESIGN_SYSTEM/TYPOGRAPHY_SYSTEM.md)) |
| Body content | The description (unique per product — the no-copy-paste rule exists for SEO too) + attribute table (crawlable text, not images) |
| Images | Descriptive alt text ([IMAGE_GUIDELINES.md §Alt](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)); Cloudinary URLs stable |
| Schema | Product + Offer (+ BreadcrumbList) — price, availability, condition |
| Internal links | Breadcrumbs up; related products across; "More colors" siblings |

Sold-out PDPs stay indexed (200) with `availability: OutOfStock` schema — the page keeps its equity and captures notify-me demand; archived → 410.

## Category page formula
- Title: `{Category} Online in Pakistan – Prices & New Designs | Poshak`; H1 = category name.
- **Category intro copy** (120–200 words, admin-editable field): the ranking lever for "unstitched lawn suits online"-class terms — written for humans (fabric guidance, what's in the category), keyword-natural, above the grid on desktop / accordion-collapsed on mobile.
- Subcategory + whitelisted facet links as crawlable text links ("Shop by fabric: Lawn · Khaddar…").
- Grid items are real `<a>` links with product names (anchor text at scale).

## Collections (seasonal SEO weapons)
"Lawn '26", "Eid Edit '26" pages: named intro copy, launched 3–4 weeks before peak query volume ([OCCASION_SYSTEM.md §Calendar](../FASHION_DOMAIN/OCCASION_SYSTEM.md)), URL stable year-to-year where sensible (`/collections/lawn` updated yearly beats `/collections/lawn-26` starting from zero — decide per collection, document in the collection record).

## Measurement loop
GSC query report monthly → terms with impressions-but-poor-CTR get title/description iteration; terms ranking 8–20 get category-copy/internal-link reinforcement; new query clusters feed [CONTENT_STRATEGY.md](CONTENT_STRATEGY.md) or the facet whitelist.
