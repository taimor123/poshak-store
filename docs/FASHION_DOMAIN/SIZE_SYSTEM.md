# Size System — Poshak

The sizing model, including the **three-level override system** that lets a category define defaults while any product tells the truth about its own cut. This is the core weapon against the #1 problem in [PRODUCT_VISION.md](../PRODUCT/PRODUCT_VISION.md): sizing uncertainty.

## Size modes

Every category declares a `sizeMode` ([CATEGORY_TAXONOMY.md](CATEGORY_TAXONOMY.md)); products inherit it:

| Mode | Products | Size UI | Variants |
|---|---|---|---|
| `stitched` | Pret, formals, bridal | Size chips + measurement chart | One variant per size (× color) |
| `unstitched` | Unstitched suits, sarees | **None** — fabric contents table instead | Exactly one default variant (stock = packets) |
| `none` | Dupattas, shawls, accessories | None ("Free Size" label) | One default variant |

**Rule: never render size UI for non-stitched products.** Sana's persona exists to enforce this ([USER_PERSONAS.md](../PRODUCT/USER_PERSONAS.md)).

## The three-level override system

```
Level 1: Global size definitions      XS, S, M, L, XL (+ Free Size)
         └─ the vocabulary: ordered labels, nothing else
Level 2: Category size chart          measurements per size per dimension
         └─ e.g. "Ready to Wear default": M → chest 40", length 38", …
Level 3: Product overrides            any cell, any row, plus fit note
         └─ e.g. this kurti's M chest is 38" (runs small), and XL isn't offered
```

Resolution for a product's displayed chart, per cell:
```
productOverride[size][dimension] ?? categoryChart[size][dimension]
```

### Level 1 — global size definitions
- Ordered list: `XS < S < M < L < XL` plus `Free Size`. Admin can add (e.g. XXL) but not reorder existing or delete sizes in use.
- A size definition is *only* a label + sort order. Measurements never live here — that's exactly the "every brand's M is different" trap.

### Level 2 — category size charts
- A chart = rows (sizes) × columns (dimensions). Dimensions per garment family:
  - Kameez/kurti/shirt: **Chest, Waist, Hip, Shoulder, Sleeve Length, Kameez Length** (inches).
  - Trousers: **Waist (relaxed), Length**.
  - Maxi/gown/lehenga: **Bust, Waist, Length**; lehenga adds **Flare**.
- Charts are named and reusable ("Pret Default", "Formals Default"); a category binds one chart. Sub-categories inherit the parent's chart unless they bind their own.
- Editing a category chart updates every non-overridden cell on every product instantly — that's the point (fix once, fixed everywhere).

### Level 3 — product overrides (the override logic, precisely)
Stored sparse — only deviations:

```
ProductSizeOverride {
  productId,
  size,            // must exist in the bound chart
  dimension,       // must exist in the chart's columns
  valueInches      // replaces the category cell for this product only
}
+ Product.fitNote  // optional text: "Runs small — we recommend sizing up"
+ Product.offeredSizes  // subset of chart sizes this product actually comes in
```

Behavior rules:
1. **Sparse and cell-level.** Overriding M's chest doesn't copy the whole chart. Un-overridden cells keep following the category chart, including future category edits.
2. **Offered sizes ⊆ chart sizes.** A product may offer only S–L; XS/XL rows simply don't render for it. Variants ([INVENTORY_FLOW.md](../ECOMMERCE_CORE/INVENTORY_FLOW.md)) exist only for offered sizes.
3. **Admin UX:** the product form shows the resolved chart inline; edited cells highlight as "overridden" with a per-cell ↺ reset-to-category control. Bilal never builds a chart from scratch.
4. **Storefront is silent about the mechanism.** Customers see one clean table — never "default vs override".
5. **Fit note ≠ override.** Numbers change the table; the fit note is human guidance rendered above the size selector. Use both when a cut runs small: override the real measurements *and* say "runs small".
6. **Deleting an override** restores category inheritance (it's a revert, not a data loss — confirm dialog says so).
7. **Chart integrity:** category chart edits never touch overrides; removing a dimension from a chart orphans its overrides → admin sees a cleanup prompt listing affected products.

### Worked example
Category "Kurtis" chart says `M: chest 40, length 38`. A slim-cut kurti:
- Overrides: `M/chest = 38`, `L/chest = 40`. Offered sizes: S, M, L (no XS/XL).
- Fit note: "Slim cut — size up for a relaxed fit."
- PDP shows S/M/L chips; its chart shows chest 38 for M; length 38 still inherits — if the category later corrects length to 37, this product updates too.

## Variants & stock linkage
- Stitched: `ProductVariant { productId, size, color?, sku, stock, priceOverride? }` — one per offered size (× color). Size chips read variant stock states ([FEATURE_SPECIFICATION.md §1.4](../PRODUCT/FEATURE_SPECIFICATION.md)).
- SKU format: `PSK-{productCode}-{SIZE}[-{COLOR}]`, e.g. `PSK-0417-M-NAVY`.
- Unstitched/none: single variant, SKU `PSK-{productCode}`.

## Measurement conventions
- **Inches**, flat-lay garment measurements (not body measurements) — stated on the chart: "Garment measurements, taken flat."
- Chest/waist/hip measured flat across ×2 noted as full circumference in the table (store full-circumference numbers; consistency matters more than the convention chosen).
- Tolerance line on every chart: "± 0.5 inch may vary."
- The size-chart modal includes a how-to-measure diagram (one static asset per garment family, [IMAGE_GUIDELINES.md](IMAGE_GUIDELINES.md)).

## Filtering
The `size` facet lists global sizes; a product matches if an **offered variant of that size is in stock**. Unstitched and free-size products are excluded from the size facet but match everything else ([FEATURE_SPECIFICATION.md §1.2](../PRODUCT/FEATURE_SPECIFICATION.md)).
