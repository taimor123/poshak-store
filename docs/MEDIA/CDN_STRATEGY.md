# CDN Strategy — Poshak

Two CDNs, each doing what it's built for. No self-managed CDN config in v1.

## Division of labor

| Layer | CDN | Serves |
|---|---|---|
| App (HTML, RSC payloads, JS/CSS, fonts) | **Vercel Edge Network** | SSR/ISR output per [CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md); static assets immutable-hashed |
| Imagery | **Cloudinary CDN** | All transforms ([IMAGE_OPTIMIZATION.md](IMAGE_OPTIMIZATION.md)) |

## Pakistan-specific reality
Neither Vercel nor Cloudinary has in-country PoPs; traffic serves from nearby regions (typically Singapore/Mumbai-region edges, ~80–150ms RTT from urban Pakistan). Mitigations that matter more than PoP shopping:
- Compute region pinned **Singapore (sin1)** with Neon in the same region — keeps server-side data round-trips off the customer's RTT.
- Aggressive edge caching of catalog HTML (tag-based ISR) so most page loads never touch compute.
- Small payloads beat close servers at this RTT: the JS/image budgets ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)) are the real latency strategy.
- Fonts self-hosted via next/font on the app CDN — no third-origin handshake ([TYPOGRAPHY_SYSTEM.md](../DESIGN_SYSTEM/TYPOGRAPHY_SYSTEM.md)).

## Cache-control policy

| Asset | Policy |
|---|---|
| Hashed static (JS/CSS/fonts) | `public, max-age=31536000, immutable` |
| Cloudinary transforms | Long-lived (URL = content identity; new crop = new URL) |
| Catalog HTML | Vercel ISR: `s-maxage` + tag revalidation; browser `no-cache` (always revalidate with edge) |
| Cart/checkout/account/admin | `private, no-store` |
| sitemap/robots/OG | 1 day |

## Rules
1. **URL = cache key discipline:** any visual change must change the URL (hash or version param) — no "please hard-refresh" ever.
2. One image domain (`res.cloudinary.com/<cloud>`) in `next.config` `images.remotePatterns` — anything else fails loudly ([FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md)).
3. No HTML caching of personalized content: cart-count hydrates client-side from the store precisely so catalog HTML stays cacheable for everyone.
4. Purging: tag revalidation is the only purge mechanism we use; full-cache purges are an incident action, logged.
5. Cost watch: Cloudinary bandwidth is the finite free-tier resource — width-bucket discipline is also the cost strategy ([IMAGE_OPTIMIZATION.md §buckets](IMAGE_OPTIMIZATION.md)).
