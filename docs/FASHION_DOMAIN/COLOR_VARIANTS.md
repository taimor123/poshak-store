# Color Variants — Poshak

How color works across the catalog: the registry (filtering), the variant dimension (same design, multiple colors), and color truthfulness rules.

## Two distinct concepts — don't conflate
1. **`color` attribute** = the product's dominant registry color, used for filter facets. Every product has exactly one.
2. **Color as a variant dimension** = the same design stocked in multiple colorways → **one product, color variants** (`ProductVariant.color`), not duplicate products.

## When to use color variants vs separate products
| Situation | Model |
|---|---|
| Same design/cut/price, dyed differently (navy + maroon kurti) | One product, color × size variants |
| Same silhouette but different print/embroidery per colorway (typical unstitched prints) | **Separate products** (each colorway has its own photos, its own identity) — link as "More colors" related group via shared `designCode` |
| Slightly different trim/details per color | Separate products |

Rule of thumb: if one photo set can honestly represent all colorways with a swatch switch → variants; if each colorway needs its own shoot → separate products. Most unstitched prints = separate products; most solid pret = variants.

## Registry (filter swatches — data, not brand tokens)
Black, White, Off-White, Beige, Brown, Maroon, Red, Rust, Pink, Tea Pink, Peach, Orange, Mustard, Yellow, Mehndi Green, Green, Emerald, Teal, Sky Blue, Blue, Navy, Purple, Lilac, Grey, Silver, Gold, Multi — each with a fixed swatch hex ([PRODUCT_ATTRIBUTE_SYSTEM.md §Color registry](PRODUCT_ATTRIBUTE_SYSTEM.md)).
- `Multi` only when no color covers ≥ 50% of the piece; overuse degrades the facet.
- Registry additions need owner sign-off (facet bloat is forever); pick the *customer's word* for the shade (Tea Pink, Mehndi Green — the vocabulary Pakistani shoppers actually search).

## PDP behavior with color variants
- Color swatch row above the size selector; selecting a color: swaps gallery to that colorway's images (each colorway carries its own image set), re-renders size chips against that color's stock, updates SKU.
- No color pre-selected when multiple exist (same rule as size — no accidental navy orders).
- Out-of-stock colorway: swatch visible, struck, announced ("Maroon — out of stock").
- Cards show a small "+2 colors" hint, never swatch rows on cards (clutter).

## Color truthfulness (the returns killer)
- Swatch ≈ filter hint; **photos are the color contract** — daylight-balanced, unfiltered ([IMAGE_GUIDELINES.md](IMAGE_GUIDELINES.md)).
- In-between shades get a description note ("tea pink leans peach").
- Screens vary — policy treats color-mismatch returns generously only when photos genuinely misrepresent ([DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)); listing fixed on any upheld claim.

## Data notes
`ProductVariant.color` stores the registry value (nullable when no color dimension); SKU embeds it: `PSK-0417-M-NAVY` ([SIZE_SYSTEM.md §Variants](SIZE_SYSTEM.md)); "More colors" grouping via optional `Product.designCode` shared across sibling products.
