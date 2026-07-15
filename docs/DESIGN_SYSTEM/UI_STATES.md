# UI States — Poshak

The state matrix every component and screen must satisfy **before it ships**. "Looks done" means all states exist, not just the happy path. Page-level empty/loading/error compositions live in [../UX_UI/EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md); this doc is the component-level contract.

## Interactive-element states (buttons, chips, inputs, links, rows)

| State | Visual contract (tokens — [DESIGN_TOKENS.md](DESIGN_TOKENS.md)) |
|---|---|
| Default | Per component spec |
| Hover | `@media (hover:hover)` only; bg shifts one step (`--bg-brand-hover` etc.); never color-only on text links (underline appears) |
| Focus-visible | `--shadow-focus` ring, 2px offset — identical on every focusable element, never removed |
| Active/pressed | One step darker + scale 0.98 (`duration-fast`) |
| Disabled | `--bg-disabled` + `--text-disabled`; cursor default; **must explain itself** nearby when non-obvious (e.g. stepper at max: "Only 4 in stock") |
| Loading | Spinner replaces icon, label stays, element locked against re-trigger (double-submit guard) |
| Error (inputs) | `--danger` border + message below with `alert-circle` icon; `aria-invalid` + `aria-describedby` wired |
| Selected (chips/radio-cards) | `--bg-selected` + `--border-focus` border + weight bump — three signals, never color alone |

## Component-specific required states

| Component | Beyond the standard set |
|---|---|
| `SizeSelector` chip | available / **low-stock** ("Only 2 left" hint) / **out-of-stock** (struck label, disabled, still visible) |
| `ProductCard` | default / **sold-out** (badge + image desaturated 40%) / **sale** (badge + dual price) / skeleton twin |
| `CartLine` | default / **stock-warning** (qty clamped notice) / **removed** (struck, "no longer available", dismiss) / **price-changed** notice |
| `PriceBlock` | regular / sale (struck compare-at) — never animates ([MOTION_GUIDELINES.md](MOTION_GUIDELINES.md)) |
| `OrderStatusTimeline` | done / **current (pulsing)** / future (ghosted) / **cancelled branch** (red terminal) |
| `ImageUploader` | idle / drag-over / uploading (per-file progress) / **rejected with reason + fix hint** / done |
| `DataTable` (admin) | loading skeleton rows / empty-with-CTA / error-with-retry / **filtered-to-zero** ("No orders match — clear filters") |
| `PaymentMethodPicker` | COD default-selected / **method-unavailable** (disabled card + "temporarily unavailable" note) |
| Form (whole) | pristine / inline-invalid on blur / **submit-failed banner** (summarizes, links first error) / submitting / success |

## Screen-level states (every route)
Every page defines: **loading** (skeleton matching final layout — no spinners-in-a-void), **empty** (message + one forward CTA), **error** (friendly, retry, never a stack trace), **partial** (some content failed — degrade the failed block only, not the page).

## Enforcement
- `/dev/components` renders every component in every state — the review surface.
- PR checklist ([CODE_REVIEW_RULES.md](../AI_ASSISTANT/CODE_REVIEW_RULES.md)) rejects components missing matrix rows.
- Copy for every state follows [BRAND_GUIDELINES.md §Voice](BRAND_GUIDELINES.md): say what happened, say what to do next.
