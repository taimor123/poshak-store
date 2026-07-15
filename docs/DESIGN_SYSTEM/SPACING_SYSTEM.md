# Spacing System — Poshak

All spacing derives from a **4px base grid**, exposed as `--space-*` tokens ([DESIGN_TOKENS.md](DESIGN_TOKENS.md)). No arbitrary pixel values in components — if a gap isn't a token, the design is wrong or the scale needs a documented addition.

## Scale & intent

| Token | px | Use |
|---|---|---|
| `space-1` | 4 | Icon↔label gaps, badge padding-y |
| `space-2` | 8 | Chip gaps, tight intra-component spacing |
| `space-3` | 12 | Grid gutters (mobile), input padding-y |
| `space-4` | 16 | **Mobile page margin**, card padding, form field gaps |
| `space-5` | 20 | Card padding (roomy), section sub-gaps |
| `space-6` | 24 | Grid gutters (desktop), related-block separation |
| `space-8` | 32 | Component-group separation |
| `space-10` | 40 | Sub-section separation |
| `space-12` | 48 | Section padding (mobile) |
| `space-16` | 64 | **Section padding (desktop)**, hero breathing room |

## Layout constants

- Content max-width **1280px**, centered. Page gutters: 16px base / 24px ≥ md / 32px ≥ lg ([RESPONSIVE_STRATEGY.md](../UX_UI/RESPONSIVE_STRATEGY.md)).
- Product grids: gap `space-3` (mobile 2-col), `space-6` (desktop 4-col).
- Vertical page rhythm: sections separated by `space-12` (mobile) / `space-16` (desktop); heading→content gap `space-6`.
- Forms: label→input `space-1`; field→field `space-4`; section→section `space-8`.

## Rules

1. **Gap over margin.** Sibling spacing uses flex/grid `gap`; margins only for document-flow text (prose). Never both.
2. **Spacing encodes relationship:** the gap between two elements is smaller than the gap between their groups — always. If two spacings are equal, the grouping reads as flat.
3. **Touch targets ≥ 44×44px** regardless of visual size — pad interactive elements to the target, don't enlarge glyphs ([ACCESSIBILITY_GUIDELINES.md](../UX_UI/ACCESSIBILITY_GUIDELINES.md)).
4. **Density modes:** storefront is *comfortable* (table rows 52px); admin is *dense* (rows 44px, `space-3` paddings) — density is a container prop on `DataTable`, not per-page overrides.
5. Optical exceptions (e.g., aligning a serif baseline) are allowed at ±2px, must carry a `/* optical */` comment, and never compound.

## Radii & elevation (shape tokens, same file)
- `radius-sm` 4: badges, chips · `radius-md` 6: buttons, inputs · `radius-lg` 10: cards, tiles · `radius-xl` 14: sheets, modals · `radius-full`: pills, avatar, count badges.
- Elevation: flat by default; `--shadow-card` for lifted cards (product tiles, size-chart card), `--shadow-sheet` for overlays. Never stack shadows to imply hierarchy — use spacing and borders first.
