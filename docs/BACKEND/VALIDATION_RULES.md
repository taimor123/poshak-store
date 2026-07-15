# Validation Rules — Poshak

One source of truth per rule: **zod schemas in `lib/validation/`**, shared client + server ([FORM_HANDLING.md](../FRONTEND/FORM_HANDLING.md)). The server always re-validates — client validation is UX, server validation is law. This doc is the registry of field rules so they're decided once.

## Shared primitives (`lib/validation/primitives.ts`)

| Primitive | Rule |
|---|---|
| `zPakPhone` | Strip spaces/dashes → match `^(\+92|0)3[0-9]{9}$` → normalize to `+923…` |
| `zEmail` | RFC-basic, lowercase-normalized, ≤ 254 chars |
| `zPaisa` | int ≥ 0 ≤ 100,000,000,000 (PKR 1B cap — typo guard) |
| `zRupeeInput` | Admin money entry: positive decimal ≤ 2dp → ×100 → `zPaisa` |
| `zSlug` | `^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 80 |
| `zName` | 2–80 chars, trimmed, no control chars |
| `zCity` | Must exist in ShippingZone table (refine, server-only layer) |
| `zQty` | int 1–10 (per-line cap — [CUSTOMER_RULES.md](../BUSINESS/CUSTOMER_RULES.md)) |
| `zNote` | ≤ 200 chars, trimmed |
| `zUrlCloudinary` | Must match our Cloudinary base — no arbitrary URLs stored ([FILE_UPLOAD_SECURITY.md](../MEDIA/FILE_UPLOAD_SECURITY.md)) |

## Domain schemas (highlights — full definitions live in code)

| Schema | Key rules beyond primitives |
|---|---|
| `checkoutSchema` | address line1 10–200; paymentMethod enum (COD at launch); idempotencyKey UUID; clientTotalPaisa echo |
| `productSchema` | discriminated union on `mode` (stitched/unstitched): stitched requires ≥1 variant, sizes ⊆ chart; unstitched requires FabricContent rows matching `pieces`; compareAt > price when present; description ≥ 40 |
| `variantSchema` | size×color unique per product; stock int ≥ 0; priceOverride optional `zPaisa` |
| `sizeOverrideSchema` | (size, dimension) must exist in bound chart (server refine — [SIZE_SYSTEM.md §Level 3](../FASHION_DOMAIN/SIZE_SYSTEM.md)); value 10.0–80.0 inches |
| `stockAdjustSchema` | delta ≠ 0; reason enum; note required when reason=`other`; resulting stock ≥ 0 checked transactionally |
| `returnRequestSchema` | items ⊆ order lines; qty ≤ ordered; photos required for damage/wrong-item reasons; bank details schema for COD refunds |
| `addressSchema` | ≤ 5 per user enforced at service layer |
| `registerSchema` | password policy per [AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md) |
| `configSchema` | per-key value schemas (thresholds `zPaisa`, returnWindowDays 3–30) — config writes are validated like any input |

## Cross-cutting rules
1. **Parse, don't validate-and-pass-through:** actions consume the *parsed output* (normalized phone, paisa ints) — raw input never crosses into services.
2. Trim all strings; reject control characters; length-cap everything (DoS hygiene).
3. Business-state checks (stock ≥ qty, status transitions, window expiry) are **service-layer invariants**, not zod — zod validates shape, services validate reality, DB constraints backstop both ([DATABASE_SCHEMA.md §Invariants](../DATABASE/DATABASE_SCHEMA.md)).
4. Error output: zod issues map to `fieldErrors` keyed by path — never leak schema internals in messages; messages are human ("Enter a valid Pakistani mobile number").
5. searchParams validated with the same rigor as bodies (`parseCatalogParams` — [ROUTING_STRUCTURE.md](../FRONTEND/ROUTING_STRUCTURE.md)); invalid filter values are dropped silently (forgiving reads), invalid mutations are rejected loudly (strict writes).
