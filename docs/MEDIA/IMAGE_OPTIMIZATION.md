# Image Optimization — Poshak

Images are ~70% of page weight on a fashion store; this is where the 4G performance budget ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)) is won or lost.

## Delivery pipeline
`next/image` + custom Cloudinary loader → URL-based transforms → Cloudinary CDN cache.

Standard transform chain: `f_auto` (AVIF/WebP per browser) · `q_auto:good` · `w_{bucket}` · `c_fill,ar_3:4` (product imagery) · `dpr_auto` off (we control widths explicitly — dpr×width explosion busts CDN cache hit rates).

## Width buckets (the only sizes that exist)

| Bucket | Serves |
|---|---|
| 200 | Cart/admin thumbnails, order history |
| 400 | Product cards mobile (2-col ≈ 170px CSS × 2dpr) |
| 800 | Cards desktop, PDP gallery mobile |
| 1200 | PDP gallery desktop |
| 1600 | Pinch-zoom / lightbox |

`sizes` attribute per context (e.g. cards: `(max-width:640px) 50vw, (max-width:1024px) 33vw, 300px`) — wrong `sizes` silently downloads 2–4× the bytes; it's a review checklist item.

## Loading rules

| Rule | Detail |
|---|---|
| LCP image | PDP first gallery frame + home hero: `priority` (preload + `fetchpriority=high`); everything else lazy |
| Layout stability | All image containers pre-sized by aspect ratio (3:4 products; banner pairs 16:9/4:5) — CLS < 0.1 budget |
| Placeholder | Dominant-color background (Cloudinary `e_predominant` sampled at upload, stored on ProductImage) — cheaper and calmer than blur-up LQIP |
| Below-fold rails | Lazy + `loading=lazy` native; rails behind Suspense stream after shell |
| Gallery swipe | Adjacent frame prefetched on first interaction, not before |

## Budgets (per page, images only, mobile)
Home ≤ 600 KB above-fold / category first viewport ≤ 500 KB / PDP ≤ 550 KB above-fold. Enforced by Lighthouse CI assertions ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)).

## Non-product imagery
Banners: art-directed `<picture>` crop pairs, same f_auto/q_auto chain · icons: inline SVG (never icon images — [ICONOGRAPHY.md](../DESIGN_SYSTEM/ICONOGRAPHY.md)) · OG images: 1200×630 generated route (`/api/og`) cached daily ([TECHNICAL_SEO.md](../SEO/TECHNICAL_SEO.md)) · email images: fixed 600px-wide JPEGs (email clients ignore srcset — [EMAIL_SYSTEM.md](../COMMUNICATION/EMAIL_SYSTEM.md)).
