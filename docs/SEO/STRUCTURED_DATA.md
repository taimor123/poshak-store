# Structured Data — Poshak

JSON-LD via the sanitized `<StructuredData>` component ([FRONTEND_SECURITY.md §XSS](../FRONTEND/FRONTEND_SECURITY.md)) — one schema builder per type in `lib/seo/schema.ts`, unit-tested against Google's requirements.

## Schema inventory

| Page | Types |
|---|---|
| All pages | `Organization` (site-wide, in layout): name, url, logo, `sameAs` socials, contactPoint (WhatsApp number) |
| Home | `WebSite` + `SearchAction` (sitelinks search box → `/search?q={query}`) |
| Category / collection | `BreadcrumbList` + `CollectionPage` (name, description) — **no ItemList of products** (thin value, maintenance cost) |
| PDP | `Product` + nested `Offer` + `BreadcrumbList` (details below) |
| Guides | `Article` (headline, datePublished/Modified, image, publisher=Organization) |
| Static pages | `BreadcrumbList` only |

## The Product schema (the one that earns rich results)

```json
{
  "@type": "Product",
  "name": "Gulnar — Embroidered Lawn 3-Piece",
  "image": ["<cover>", "<detail>", "<back>"],
  "description": "<meta description>",
  "sku": "PSK-0417",
  "brand": { "@type": "Brand", "name": "Poshak" },
  "color": "Mustard",
  "material": "Lawn",
  "offers": {
    "@type": "Offer",
    "url": "<canonical>",
    "priceCurrency": "PKR",
    "price": "5450.00",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition",
    "shippingDetails": { "@type": "OfferShippingDetails", "shippingDestination": { "@type": "DefinedRegion", "addressCountry": "PK" } },
    "hasMerchantReturnPolicy": { "@type": "MerchantReturnPolicy", "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow", "merchantReturnDays": 7, "returnMethod": "https://schema.org/ReturnByMail", "returnFees": "https://schema.org/ReturnFeesCustomerResponsibility" }
  }
}
```

Rules: price from the *paisa* field formatted to decimal string at build (never floats upstream) · availability maps live stock (`InStock` / `OutOfStock`; low stock stays `InStock` — schema has no "low") · size-variant products emit the parent Product with `offers` as `AggregateOffer` only if variant prices differ (rare — priceOverride case), else single Offer · final-sale products emit `returnFees`/`MerchantReturnNotPermitted` variant per the flag · `aggregateRating`/`review` **omitted until real reviews exist** (fake/empty rating markup is a manual-action magnet).

## Validation & maintenance
- CI smoke: schema builders' output validated against type fixtures; manual Rich Results test on template changes.
- GSC "Shopping"/"Product snippets" reports monthly — errors are bugs, filed as such.
- Schema changes ship with the feature that changes the facts (returns policy change → return schema change, same PR — [REFUND_POLICY.md §protocol](../BUSINESS/REFUND_POLICY.md)).
