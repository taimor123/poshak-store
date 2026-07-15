# Typography System — Poshak

Two families, one scale, strict roles. Fonts are self-hosted (Pakistani mobile networks + no FOUT flashes from third-party CDNs).

## Families

| Role | Family | Weights | Fallback stack |
|---|---|---|---|
| **Display** — wordmark, page titles, section headings, prices on PDP | **Fraunces** (serif, warm, slightly fashion-editorial) | 400, 600 | `Georgia, 'Times New Roman', serif` |
| **Text** — everything else: body, UI, forms, buttons, admin panel | **Inter** | 400, 500, 600 | `system-ui, -apple-system, 'Segoe UI', sans-serif` |

- Variable-font WOFF2, `font-display: swap`, preloaded on first paint routes.
- Numerals: Inter with `font-variant-numeric: tabular-nums` wherever numbers align (prices in tables, order totals, measurement charts).
- Urdu/Arabic script: not part of v1 UI. If Urdu strings appear (tagline), use `Noto Nastaliq Urdu` loaded on-demand for that element only.

## Scale (mobile-first; desktop values in parentheses)

| Token | Size / line-height | Family & weight | Usage |
|---|---|---|---|
| `display-xl` | 32/38 (44/52) | Fraunces 600 | Home hero, collection banners |
| `display-lg` | 26/32 (34/42) | Fraunces 600 | Page titles (category name, "Your Cart") |
| `heading-md` | 20/28 (24/32) | Fraunces 600 | PDP product name, section headings |
| `heading-sm` | 17/24 (18/26) | Inter 600 | Card group headers, checkout section titles |
| `body-lg` | 17/26 | Inter 400 | PDP description |
| `body-md` | 15/22 | Inter 400 | Default body, forms |
| `body-sm` | 13/18 | Inter 400 | Captions, meta, breadcrumbs |
| `label` | 13/16, +0.04em, uppercase | Inter 600 | Badges, form labels, filter group titles |
| `price-lg` | 22/28 | Fraunces 600 | PDP price |
| `price-md` | 15/20 | Inter 600 tabular | Card & cart prices |

Rules:
- **Nothing below 13 px, ever** (mobile legibility floor). Legal/footer text is body-sm, not smaller.
- Minimum body size in forms is 16 px *effective* on iOS inputs (prevents zoom-on-focus): inputs use body-md bumped to 16 px on touch.
- Line length: body text max 65ch; PDP description column capped accordingly.

## Role rules

1. **Fraunces is scarce.** Product names, page titles, PDP price, hero lines — that's the list. If everything is display type, nothing is. Admin panel uses Inter only.
2. **Buttons:** Inter 600, body-md size, sentence case ("Add to cart", never "ADD TO CART" — see voice rules in [BRAND_GUIDELINES.md](BRAND_GUIDELINES.md)). The `label` token's uppercase is for tiny labels/badges only.
3. **Prices:** always with currency prefix "PKR 6,450", thin space after PKR, thousands separators, no decimals ([PAYMENT_FLOW.md §Money handling](../ECOMMERCE_CORE/PAYMENT_FLOW.md)). Compare-at price: `price-md` struck, `--text-compare-at`.
4. **Measurement charts** ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)): Inter, tabular numerals, right-aligned number cells, unit (inches) in the header not per-cell.
5. **Truncation:** product names on cards clamp at 2 lines (`-webkit-line-clamp: 2`), never mid-word ellipsis in a single cramped line.

## Hierarchy examples

**Product card:** name `body-md` Inter 500 (2-line clamp) → price `price-md` → badge `label`.
**PDP:** name `heading-md` Fraunces → price `price-lg` → description `body-lg` → attribute labels `label` + values `body-md`.
**Checkout:** section titles `heading-sm` → field labels `label` → inputs 16 px → total row `heading-sm` + `price-lg`.

## Implementation
- Tokens as CSS custom properties (`--font-display`, `--text-display-xl: 2rem/2.375rem`) in the same `tokens.css` as color ([COLOR_SYSTEM.md](COLOR_SYSTEM.md)); Tailwind `fontSize` config mirrors the scale with paired line-heights.
- Headings are semantic (`h1`–`h4`) with the visual token applied by class — heading level and visual size are independent (one `h1` per page for SEO regardless of look).
