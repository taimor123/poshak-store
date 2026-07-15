# Frontend Error Handling — Poshak

How the client distinguishes, surfaces, and recovers from failures. Server-side taxonomy: [../BACKEND/ERROR_HANDLING.md](../BACKEND/ERROR_HANDLING.md). What users see: [EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md).

## Two kinds of failure, two channels

| Kind | Transport | Handling |
|---|---|---|
| **Expected** (validation, stock conflict, auth required, rate limit) | `ActionResult { ok:false, error }` return values | Mapped to UI by `code` — inline field errors, banners, toasts. Never thrown, never Sentry'd as errors |
| **Unexpected** (bugs, network death, 500s) | Thrown → nearest `error.tsx` boundary / caught by action wrapper | Friendly boundary + Retry; reported to Sentry with digest |

## Error-code → UI mapping (single map, `lib/errors/ui-map.ts`)

| Code | Surface |
|---|---|
| `VALIDATION` | RHF `setError` per field + summary ([FORM_HANDLING.md](FORM_HANDLING.md)) |
| `STOCK_CONFLICT` | Checkout banner naming items; cart auto-refresh; re-confirm CTA |
| `PRICE_MISMATCH` | Summary re-render + "Price updated — confirm new total" |
| `VARIANT_GONE` | Cart line → removed state |
| `UNAUTHORIZED` | Redirect `/login?next=` preserving intent |
| `FORBIDDEN` | Generic denied page (no detail leak) |
| `RATE_LIMITED` | Toast "Too many attempts — try again in a minute" |
| `IDEMPOTENT_REPLAY` | Treated as success (navigate to the original order) |
| network failure | Retry toast retaining payload; checkout: inline banner, never lose the form |

## Boundaries
- `app/error.tsx` (storefront) and `admin/error.tsx` (admin-flavored) — friendly copy, Retry (`reset()`), home link, small Sentry ref id.
- `global-error.tsx` for layout-level crashes (rare; minimal inline-styled page since tokens may be unavailable).
- Rail-level `<ErrorBoundarySection>` wraps non-critical islands (related products, recently viewed): failure hides the rail, logs, page lives on.

## Rules
1. **Never show:** stack traces, Prisma/zod internals, raw codes as copy.
2. **Never swallow:** every `catch` either maps to UX or rethrows to the boundary — no empty catches (lint rule).
3. **Retry is safe by design:** actions are idempotent or guarded (placeOrder key), so Retry buttons never double-charge/double-order.
4. Console is clean in production builds; `console.error` allowed only inside the reporting wrapper.
5. Sentry client config: sample 100% errors, 10% traces; user context = hashed id only ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)).
6. Copy for every error state follows the anatomy in [EMPTY_LOADING_ERROR_STATES.md §Errors](../UX_UI/EMPTY_LOADING_ERROR_STATES.md): what happened → what to do → escape hatch.
