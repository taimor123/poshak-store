# Unit Testing — Poshak

vitest, colocated `*.test.ts`, milliseconds-fast, zero I/O (no DB, no network — that's integration's job).

## What gets unit tests (the exhaustive-coverage zone)

| Module | Cases that matter |
|---|---|
| `lib/money.ts` | formatPKR (thousands separators, no decimals), rupee↔paisa conversion, rejection of floats/negatives where invalid |
| `sizing.service.resolveChart` | override ?? category per cell · offered-size subset rendering · orphaned override detection · unstitched → no chart. **The override logic is the product's promise — test it like it owes you money** ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)) |
| `lib/validation/*` | Every primitive: `zPakPhone` normalization matrix (0300…, +9230…, spaces/dashes, rejects landlines/short), zQty bounds, zRupeeInput edge (2dp, rounding), discriminated product union (stitched requires variants, unstitched requires contents) |
| Cart logic (pure parts) | Merge rules (union, guest-qty-wins, clamping), totals math, free-shipping threshold boundary (exactly at threshold = free) |
| `parseCatalogParams` | Unknown params dropped, comma multi-values, cursor reset on filter change, stable serialization |
| Order-number formatting, SKU generation, slugify | Format contracts + collision suffixing |
| Transition table (pure map) | Every legal pair allowed, a sample of illegal pairs rejected, table completeness vs the enum |
| Refund calculator | Matrix from [REFUND_POLICY.md](../BUSINESS/REFUND_POLICY.md): shipping refunded only for damage/wrong-item, partial line refunds, exchange = zero |
| Schema builders (`lib/seo/schema.ts`) | Required Product/Offer fields, availability mapping, no-rating-when-empty ([STRUCTURED_DATA.md](../SEO/STRUCTURED_DATA.md)) |
| Email token generation (`gen-email-tokens`) | tokens.css → tokens.ts fidelity (the single-theming-file guarantee — [DESIGN_TOKENS.md](../DESIGN_SYSTEM/DESIGN_TOKENS.md)) |

## Component tests (testing-library, jsdom)
Only stateful commerce components: SizeSelector (radiogroup semantics, disabled sizes unclickable, low-stock hint), QuantityStepper (bounds + disabled reasons), PriceBlock (sale rendering, screen-reader was/now), FilterPanel staging (mobile Apply batching), form error wiring (aria-describedby). Pure-presentational components are covered by `/dev/components` review, not tests.

## Style rules
Table-driven cases over copy-pasted its · test names state the rule ("clamps qty to stock when stock < requested") · no mocking what you own — restructure to pure functions instead · fixed inputs, no randomness (property-based testing only for the phone normalizer, fast-check, because its input space genuinely warrants it) · a failing test message must diagnose without opening the source.
