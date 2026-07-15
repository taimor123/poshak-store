# Iconography — Poshak

## Icon set
**Lucide** (the shadcn/ui default) is the single icon source. One set, no mixing — no Heroicons, no Font Awesome, no ad-hoc SVGs for concepts Lucide covers. Custom icons are allowed only for domain concepts Lucide lacks (measuring-tape, shalwar/kameez glyphs, fabric bolt) and must be drawn on the same 24px grid at 1.5px stroke so they're indistinguishable from the set.

## Sizes & stroke

| Token | Size | Stroke | Use |
|---|---|---|---|
| `icon-sm` | 16px | 1.5 | Inline with body-sm text, input affordances |
| `icon-md` | 20px | 1.5 | Buttons, nav items, list rows (default) |
| `icon-lg` | 24px | 1.5 | Header actions (cart, account, search), mobile nav |
| `icon-xl` | 32px | 1.5 | Value-props strip, empty states |

Icons inherit `currentColor` — never hard-coded fills. Color comes from the text token of their context ([DESIGN_TOKENS.md](DESIGN_TOKENS.md)).

## Canonical mappings (use these, not near-synonyms)

| Concept | Lucide icon |
|---|---|
| Cart | `shopping-bag` (never `shopping-cart` — bag matches boutique brand) |
| Account | `user` · Search | `search` · Menu | `menu` · Close | `x` |
| Wishlist | `heart` · Filter | `sliders-horizontal` · Sort | `arrow-up-down` |
| Size chart | custom `measuring-tape` · Delivery | `truck` · COD | `banknote` |
| Returns | `rotate-ccw` · Order/tracking | `package` · Success | `check-circle-2` |
| Warning | `alert-triangle` · Error | `alert-circle` · Info | `info` |
| Admin: products `shirt`, inventory `boxes`, orders `clipboard-list`, dashboard `layout-dashboard`, settings `settings` |

## Rules
1. **Icons accompany, rarely replace, labels.** Icon-only buttons allowed solely for the universal five (search, cart, account, close, menu) and always carry `aria-label`.
2. One decorative accent icon per screen max (matches the gold-usage rule in [COLOR_SYSTEM.md](COLOR_SYSTEM.md)); functional icons are unlimited but purposeful.
3. Never use emoji as UI icons (allowed in email subject lines per [EMAIL_SYSTEM.md](../COMMUNICATION/EMAIL_SYSTEM.md), sparingly).
4. Status icons always pair with text — color+shape alone never carries meaning ([ACCESSIBILITY_GUIDELINES.md](../UX_UI/ACCESSIBILITY_GUIDELINES.md)).
5. Import per-icon (`import { ShoppingBag } from 'lucide-react'`) — no barrel import of the whole set (bundle budget, [PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)).
6. Payment-method marks (Visa/Mastercard/JazzCash, post-launch) are brand assets, not icons — rendered as provided SVG lockups, never redrawn.
