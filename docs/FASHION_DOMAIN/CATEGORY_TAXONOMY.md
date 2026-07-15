# Category Taxonomy — Poshak

The category tree for a Pakistani ladies' eastern-wear store. Categories drive navigation, attribute sets ([PRODUCT_ATTRIBUTE_SYSTEM.md](PRODUCT_ATTRIBUTE_SYSTEM.md)), and size-chart defaults ([SIZE_SYSTEM.md](SIZE_SYSTEM.md)).

## Rules

1. **Max 3 levels.** Level 1 = shopping mode, Level 2 = garment family, Level 3 = specific type. Deeper trees die in mobile nav.
2. **A product belongs to exactly one leaf category.** Cross-cutting groupings (occasion, season, sale) are *attributes* or *collections*, never categories.
3. **Every category declares:** `sizeMode` (stitched | unstitched | none), a default size chart (stitched only), and an attribute set. Products inherit all three; size charts can be overridden per product.
4. **Category pages aggregate descendants** — /ready-to-wear shows everything under it.
5. Categories with zero published products auto-hide from navigation (but keep their URL live, showing "coming soon" + bestsellers).

## The tree (v1)

```
Unstitched                        [sizeMode: unstitched]
├── 3-Piece Suits                 (shirt + dupatta + trouser fabric)
├── 2-Piece Suits                 (shirt + dupatta or shirt + trouser)
└── 1-Piece / Kurti Fabric        (shirt fabric only)

Ready to Wear (Pret)              [sizeMode: stitched]
├── Kurtis                        (single shirt, casual)
├── 2-Piece Suits                 (stitched shirt + trouser)
├── 3-Piece Suits                 (stitched shirt + dupatta + trouser)
├── Co-ord Sets                   (matching separates, modern cuts)
└── Bottoms & Dupattas
    ├── Trousers / Shalwars / Culottes
    └── Dupattas & Shawls

Formals                           [sizeMode: stitched]
├── Semi-Formal                   (dinner/party wear, light work)
├── Luxury Formal                 (heavy embroidery, event wear)
├── Maxis & Gowns
├── Lehenga Choli
└── Sarees                        [sizeMode: unstitched — blouse fabric noted in attributes]

Bridal                            [sizeMode: stitched]
├── Bridal Lehengas
├── Bridal Maxis & Gowns
└── Walima / Nikkah Edits
```

### Notes on placement decisions
- **Sarees sit under Formals** but use unstitched size mode: the drape is free-size and the blouse ships as fabric. The attribute set carries `blouseIncluded` / `petticoatIncluded`.
- **Kurti (stitched)** vs **Kurti fabric (unstitched)** are different leaf categories — never mix size modes inside one category.
- **Abayas/modest wear:** deferred; add as a Level-1 category when stocked, don't wedge into Formals.
- **Bridal** is its own Level 1 despite small SKU count: it's a distinct shopping intent and price band (50k+), and Farah-type buyers ([USER_PERSONAS.md](../PRODUCT/USER_PERSONAS.md)) navigate straight to it.

## Collections (not categories)

Curated, admin-managed product lists with landing pages ([FEATURE_SPECIFICATION.md §1.6](../PRODUCT/FEATURE_SPECIFICATION.md)):
- Seasonal: **Lawn '26** (Feb–Jun), **Winter / Khaddar & Linen** (Oct–Jan), **Eid Edit**, **Wedding Season**.
- Merchandising: **New In** (auto: ≤ 14 days), **Sale** (auto: compare-at > price), **Bestsellers** (auto: 30-day orders).

Auto-collections are queries, not lists; seasonal ones are manual.

## Occasion is an attribute, not a category
`occasion ∈ {Casual, Daily Wear, Office, Semi-Formal, Formal, Wedding, Eid}` — filterable everywhere. Putting occasion in the tree would force products into two homes (rule 2).

## URL & naming conventions
- Slugs: lowercase-kebab, stable once published (`/c/ready-to-wear/3-piece-suits`). Renames keep slug unless admin explicitly changes it (301 redirect recorded).
- Breadcrumbs render the full path; JSON-LD `BreadcrumbList` on category and product pages.

## Admin guardrails
- Cannot delete a category containing products (must move them first).
- Cannot change a category's `sizeMode` while it contains products.
- Moving a product to a category with a different attribute set prompts a re-mapping review of its attributes.
