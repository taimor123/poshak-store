# Performance Budget — Poshak

Hard numbers, CI-enforced. The reference device is the customer's reality: **mid-range Android, Fast 4G, ~100ms RTT to Singapore edge** ([CDN_STRATEGY.md §Pakistan](../MEDIA/CDN_STRATEGY.md)). Budgets are ceilings, not targets.

## Core Web Vitals (storefront, mobile-throttled)

| Metric | Budget | Where it bites |
|---|---|---|
| LCP | < 2.5s | Hero (home) / first gallery frame (PDP) |
| CLS | < 0.10 | Image containers pre-sized; skeleton-matched swaps |
| INP | < 200ms | Filter sheet, size chips, add-to-cart |
| TTFB | < 800ms | ISR/tag-cached HTML for catalog surfaces |

Lab: Lighthouse CI on home/category/PDP/cart, mobile preset, score ≥ 85 — regression fails the PR ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)). Field: GSC CWV + Vercel analytics reviewed monthly.

## Payload budgets (mobile, first view)

| Budget | Value |
|---|---|
| JS (gzipped) — storefront route | **≤ 170 KB** total; route-specific chunks ≤ 60 KB |
| CSS | ≤ 35 KB (Tailwind purged) |
| Fonts | ≤ 120 KB total (2 variable families, latin subset — [TYPOGRAPHY_SYSTEM.md](../DESIGN_SYSTEM/TYPOGRAPHY_SYSTEM.md)) |
| Images above-fold | Home ≤ 600 KB · category ≤ 500 KB · PDP ≤ 550 KB ([IMAGE_OPTIMIZATION.md](../MEDIA/IMAGE_OPTIMIZATION.md)) |
| Third-party JS | **0 KB** at launch (no analytics snippets, no chat widgets, no tag managers) — additions need this doc amended first |

Admin panel: exempt from mobile budgets, still bundle-watched (≤ 300 KB/route) — Bilal's laptop deserves speed too.

## Server-side budgets

| Operation | Budget (p95) |
|---|---|
| Catalog page data (service layer) | < 150ms |
| PDP data composition | < 120ms |
| placeOrder transaction | < 300ms |
| Search query | < 200ms |
| Admin dashboard | < 400ms |

Measured via pino timings + Sentry traces ([API_PERFORMANCE.md](API_PERFORMANCE.md), [DATABASE_PERFORMANCE.md](DATABASE_PERFORMANCE.md)).

## Enforcement loop
1. PR: Lighthouse CI assertions + `next build` bundle-size diff comment (size-limit) — over-budget = red.
2. Weekly: Vercel/Cloudinary bandwidth + CWV field trends in the ops review ([MONITORING.md](../DEVOPS/MONITORING.md)).
3. Any budget change is a documented decision here (with the why), never a silent threshold bump to make CI green.
