# Color System — Poshak

Token-first palette. Components consume **semantic tokens only** — raw hex values appear nowhere outside this file and the Tailwind config that mirrors it ([FRONTEND_ARCHITECTURE.md](../FRONTEND/FRONTEND_ARCHITECTURE.md)).

## Brand palette (raw scales)

### Maroon (primary) — heritage, trust
| Step | Hex | Use hint |
|---|---|---|
| maroon-50 | `#FBF2F4` | tint backgrounds |
| maroon-100 | `#F3DEE3` | selected-state fills |
| maroon-300 | `#C98A9B` | decorative only |
| maroon-500 | `#8E2D4A` | hovers, secondary emphasis |
| **maroon-700** | **`#6E1F38`** | **primary actions, brand surfaces** |
| maroon-800 | `#571830` | pressed states |
| maroon-900 | `#3E1122` | header band, footer |

### Gold (accent) — sparingly (one element per screen, [BRAND_GUIDELINES.md](BRAND_GUIDELINES.md))
| Step | Hex |
|---|---|
| gold-300 | `#E3C878` |
| **gold-500** | **`#C9A24B`** |
| gold-700 | `#9A7830` |

### Neutrals — warm ivory family (never pure gray)
| Step | Hex | Use hint |
|---|---|---|
| ivory-50 | `#FBF8F3` | page background |
| ivory-100 | `#F4EFE6` | cards on page, alt sections |
| ivory-200 | `#E9E1D3` | borders, dividers |
| ivory-400 | `#B7AC99` | disabled text/icons |
| ink-600 | `#5C544B` | secondary text |
| **ink-900** | **`#241F1B`** | primary text |

### Status
| Role | Hex | |
|---|---|---|
| success | `#2E7D4F` | order confirmed, in stock |
| warning | `#B87514` | low stock, price-changed notices |
| danger | `#B3261E` | errors, destructive actions, sold out |
| info | `#31608F` | neutral notices |
Each with a `-50` tint for banner backgrounds (`#EAF4EE`, `#FBF1E2`, `#FBEAE9`, `#EAF1F8`).

## Semantic tokens (what components actually use)

| Token | Light value |
|---|---|
| `--bg-page` | ivory-50 |
| `--bg-surface` | `#FFFFFF` |
| `--bg-surface-alt` | ivory-100 |
| `--bg-brand` | maroon-700 |
| `--bg-brand-hover` | maroon-800 |
| `--bg-selected` | maroon-100 |
| `--text-primary` | ink-900 |
| `--text-secondary` | ink-600 |
| `--text-disabled` | ivory-400 |
| `--text-on-brand` | ivory-50 |
| `--text-brand` | maroon-700 |
| `--text-price` | ink-900 |
| `--text-price-sale` | danger |
| `--text-compare-at` | ink-600 (struck) |
| `--border-default` | ivory-200 |
| `--border-focus` | maroon-500 |
| `--accent` | gold-500 |
| `--badge-new-bg` / `-text` | maroon-100 / maroon-800 |
| `--badge-sale-bg` / `-text` | danger-50 / danger |
| `--badge-soldout-bg` / `-text` | ivory-200 / ink-600 |

Dark mode: **not in v1.** Tokens make it a future values-swap, but no component may special-case darkness.

## Usage rules

1. **Maroon is for action and identity** — primary buttons, active nav, links, selected size chips. Not for large content backgrounds except header/footer bands (maroon-900).
2. **Gold is jewellery** — badge accents, rating stars (later), the free-shipping progress fill. Never body text, never buttons, never backgrounds larger than a badge.
3. **Product photography carries the color.** UI chrome stays in the ivory/ink range so garments (the actual product) provide the vibrancy.
4. **Sale price** renders in `--text-price-sale` with compare-at struck in `--text-compare-at`; never gold, never green.
5. **Color-swatch filter chips** ([PRODUCT_ATTRIBUTE_SYSTEM.md §Color registry](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md)) use the registry's hexes — they are data, not brand tokens.

## Accessibility (WCAG 2.1 AA, [PRD §6](../PRODUCT/PRD.md))

- Verified pairs: ink-900 on ivory-50 (13.9:1) ✅ · ink-600 on ivory-50 (5.9:1) ✅ · ivory-50 on maroon-700 (9.6:1) ✅ · danger on white (6.3:1) ✅.
- **Forbidden:** gold-500 text on ivory (2.6:1) — gold text only on maroon-900, and only ≥ 18 px.
- Focus ring: 2 px `--border-focus` + 2 px offset, on every interactive element, never removed.
- Status is never color-alone: sold-out chips are struck through *and* grayed; errors have icons + text.

## Tailwind mapping
Raw scales become `colors.maroon/gold/ivory/ink`; semantic tokens become CSS custom properties consumed via `bg-[var(--bg-brand)]`-style utilities or a small semantic plugin. One source of truth: `tokens.css` generated from this table — see [COMPONENT_LIBRARY.md](COMPONENT_LIBRARY.md).
