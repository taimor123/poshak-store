# Image Guidelines — Poshak

Photography and image-handling standards. Photos are the product for online eastern wear — Farah and Sana ([USER_PERSONAS.md](../PRODUCT/USER_PERSONAS.md)) both buy or bounce on image quality, and "color looked different on arrival" is a top return driver.

## Required shots per product

| # | Shot | Purpose | Required? |
|---|---|---|---|
| 1 | **Cover** — full garment, front, clean background | Card + PDP first frame | ✅ |
| 2 | Back view | Cut/back detail | ✅ stitched; recommended unstitched |
| 3 | **Detail close-up** — embroidery/work/print at fabric-texture distance | Farah's fabric judgment | ✅ |
| 4 | Full look on model or mannequin | Drape and proportion | Recommended |
| 5 | Unstitched: **flat lay of all pieces separated** (shirt + dupatta + trouser visible individually) | Sana verifies contents match the listing | ✅ unstitched |
| 6 | Dupatta/trouser detail | Piece-level quality | Recommended |
| 7–8 | Alternate angles / styling | Merchandising | Optional |

Minimum **3 images** to publish (enforced); maximum 8. Cover choice is explicit, not "first upload".

## Photography standards

- **Color fidelity is the #1 rule.** Shoot in daylight-balanced light (5000–5500K); no warm bulbs, no Instagram filters, no saturation boosts. If the real color sits between two swatches, mention it in the description ("tea pink leans peach").
- Background: plain white/off-white or a single consistent neutral set. Never busy backgrounds.
- Framing: garment fills ~80% of frame; consistent margins so category grids look uniform.
- Model shots: front-facing, full garment visible; no heavy edits on the *garment* (skin retouching fine).
- Every embellished product gets its detail shot at a distance where thread/sequin work is individually visible.

## Technical specs

| Property | Requirement |
|---|---|
| Aspect ratio | **3:4 portrait**, all product images (cards and gallery depend on it) |
| Min resolution | 1200 × 1600 px (upload rejected below) |
| Preferred | 1800 × 2400 px (enables pinch-zoom, [FEATURE_SPECIFICATION.md §1.4](../PRODUCT/FEATURE_SPECIFICATION.md)) |
| Upload formats | JPEG, PNG, WebP; ≤ 10 MB |
| Delivery | CDN-transformed (Cloudinary): WebP/AVIF, responsive srcset widths 400/800/1200/1600 |
| Color profile | sRGB (converted on ingest) |

## Alt text & SEO
- Auto-generated default: `{productName} — {color} {fabric} {categoryLeaf}, {shotType}` (e.g. "Gulnar 3-Piece — mustard lawn suit, detail view"); admin can edit.
- Cover image doubles as OpenGraph image (server-side 1200×630 crop with brand frame).

## Storage & handling ([BACKEND_ARCHITECTURE.md](../BACKEND/BACKEND_ARCHITECTURE.md))
- Originals to object storage; only transformed derivatives served. Never serve the 10 MB original.
- Upload path: admin browser → signed upload URL → storage → webhook/confirm attaches `ProductImage { productId, url, sortOrder, isCover, altText }`.
- Deleting a product soft-deletes images (order history renders item thumbnails from the snapshot URL, which must keep resolving — image assets are never hard-deleted while any order references them).

## Non-product imagery
- Home/collection banners: 16:9 desktop + 4:5 mobile crop pair, per [RESPONSIVE_STRATEGY.md](../UX_UI/RESPONSIVE_STRATEGY.md).
- How-to-measure diagrams: one static SVG per garment family, brand-styled ([SIZE_SYSTEM.md §Measurement conventions](SIZE_SYSTEM.md)).
- Email header: single brand asset, 600 px wide, hosted on CDN.

## Admin upload validation (enforced, not advisory)
1. Reject: wrong aspect (>2% deviation from 3:4 → offer in-browser crop), under-resolution, oversize file.
2. Warn (publish allowed): fewer than recommended shots, no detail shot on `work ≠ Plain/Printed` products, unstitched product missing the pieces flat-lay.
3. Every rejection message tells Bilal exactly how to fix it ("Crop to portrait 3:4 — tap to auto-crop").
