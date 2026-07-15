# Accessibility Guidelines — Poshak

Target: **WCAG 2.1 AA** on the storefront ([PRD §6](../PRODUCT/PRD.md)); admin follows the same rules pragmatically. Accessibility is acceptance criteria, not polish — items here appear in [QA_CHECKLIST.md](../TESTING/QA_CHECKLIST.md).

## Perceivable
- **Contrast:** text ≥ 4.5:1, large text/UI glyphs ≥ 3:1. Approved token pairs listed in [COLOR_SYSTEM.md §Accessibility](../DESIGN_SYSTEM/COLOR_SYSTEM.md); gold text on ivory is banned there for exactly this reason. Any new pairing gets checked before use.
- **Never color alone:** sold-out = struck + grayed + label; errors = icon + text + border; sale = badge + struck price, not red-means-sale.
- **Images:** every product image has meaningful alt (auto-generated, editable — [IMAGE_GUIDELINES.md §Alt](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)); decorative graphics `alt=""`.
- **Text scaling:** layout survives 200% zoom and iOS/Android font scaling — no fixed-height text containers.

## Operable
- **Keyboard:** every interactive element reachable and operable in DOM order; visible focus ring (`--shadow-focus`) never suppressed; skip-to-content link first in tab order; drawers/modals trap focus and restore it on close; Escape closes overlays.
- **Touch:** targets ≥ 44px ([MOBILE_FIRST_GUIDELINES.md](MOBILE_FIRST_GUIDELINES.md)).
- **Motion:** `prefers-reduced-motion` honored ([MOTION_GUIDELINES.md](../DESIGN_SYSTEM/MOTION_GUIDELINES.md)); nothing flashes > 3/s.
- **Time:** no session-timeout data loss in checkout (sessionStorage persistence); reservation expiries communicated in plain time terms.

## Understandable
- Labels above inputs (never placeholder-only); required marked textually; errors inline, specific, linked via `aria-describedby`, and summarized on failed submit with jump links.
- Language: `<html lang="en">`; Urdu strings (tagline) wrapped with `lang="ur"`.
- Predictability: no focus-triggered navigation; no auto-submitting selects; buttons say what they do ("Place order — PKR 7,450").

## Robust (ARIA patterns per component)

| Component | Pattern |
|---|---|
| `SizeSelector` | `radiogroup`/`radio`; disabled sizes still announced ("L — out of stock") |
| `MiniCartDrawer` / `FilterPanel` | `dialog` + `aria-modal`, labelled by heading |
| Cart count | `aria-live="polite"` region announces "Cart, 3 items" |
| Toast | `role="status"`; errors `role="alert"` |
| `OrderStatusTimeline` | Ordered list; current step `aria-current="step"` |
| Accordion | Button + `aria-expanded` + `aria-controls` |
| `ProductGallery` | Buttons for prev/next, slide position announced; thumbnails are a tablist |
| Price | Compare-at wrapped with visually-hidden "was" / current with "now" so strikethrough isn't lost to screen readers |
| `DataTable` | Real `<table>` semantics; sort buttons `aria-sort` |

## Testing gate
- Automated: `eslint-plugin-jsx-a11y` (CI-blocking) + axe checks inside Playwright E2E on home/category/PDP/checkout.
- Manual per release: keyboard-only purchase (F1 golden path), TalkBack pass on PDP + checkout, 200% zoom pass.
- New component ships with its ARIA pattern documented in [COMPONENT_LIBRARY.md](../DESIGN_SYSTEM/COMPONENT_LIBRARY.md).
