# Measurement System — Poshak

The physical measurement standard behind the size system. [SIZE_SYSTEM.md](SIZE_SYSTEM.md) defines *where measurements live* (charts + overrides); this doc defines *what a measurement means and how it's taken* — so every number on the site was produced the same way.

## Standard: garment-flat, full-circumference, inches
- All measurements are of the **garment laid flat**, not body measurements. Stated on every chart: "Garment measurements, taken flat."
- Width measurements (chest/waist/hip) are recorded as **full circumference** (flat width × 2) — one convention, no per-product mixing.
- Unit: inches, half-inch precision (`Decimal(4,1)` in schema). Tolerance ±0.5" stated on every chart.

## Dimension definitions (per garment family)

### Kameez / kurti / shirt
| Dimension | How measured |
|---|---|
| Chest | Armpit to armpit ×2, garment buttoned/closed |
| Waist | At narrowest point ×2 (straight cuts: same as chest — record it anyway) |
| Hip | At hem-adjacent widest point ×2 |
| Shoulder | Seam to seam across the back |
| Sleeve Length | Shoulder seam to cuff end |
| Kameez Length | Highest shoulder point to hem, front |

### Trousers / shalwar / culottes
Waist (relaxed, unstretched ×2 — note elastic separately as "stretches to"), Length (waistband top to hem outer seam).

### Maxi / gown / lehenga
Bust ×2, Waist ×2, Length (shoulder or waistband to hem as cut dictates — the chart column header says which), Flare (hem circumference, lehengas).

## Measuring protocol (admin SOP)
1. Measure the **actual retail piece** (or one piece per size of a production batch), not the sample.
2. Flat on a hard surface, smoothed not stretched, closures closed.
3. Enter into the product form; deviations from the category chart become overrides automatically ([SIZE_SYSTEM.md §Level 3](SIZE_SYSTEM.md)).
4. Embellished/heavy pieces: measure twice (embroidery distorts flat-lay); record the smaller.
5. A size whose measurement differs > 1" from the category chart MUST be overridden — that's the whole system's promise.

## How-to-measure diagrams (customer side)
One SVG per garment family showing dimension arrows on a line-drawn garment, in the size-chart modal ([SCREEN_SPECIFICATIONS.md §PDP](../UX_UI/SCREEN_SPECIFICATIONS.md)). Plus a "compare with a kameez you own" tip — flat-garment comparison is how this audience actually decides, and it's the most reliable method.

## Fit guidance layer
Measurements are facts; fit notes are interpretation ("Slim cut — size up for relaxed fit"). Never adjust numbers to steer choice — adjust the *note*. Wrong-size return data reviews products monthly: > 15% wrong-size rate triggers a re-measure ([RETURN_FLOW.md §Metrics](../ECOMMERCE_CORE/RETURN_FLOW.md)).

## Unstitched products
No garment measurements — fabric **yardage per piece** (meters, one decimal) in the FabricContent rows ([PRODUCT_ATTRIBUTE_SYSTEM.md §Unstitched](PRODUCT_ATTRIBUTE_SYSTEM.md)). Width of fabric bolt noted in `detail` when non-standard (< 2.5m shirt lengths matter to tailors).
