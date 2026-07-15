# Authorization — Poshak

What an authenticated (or anonymous) actor may do. Identity: [AUTHENTICATION.md](AUTHENTICATION.md). The full grid: [ROLE_PERMISSION_MATRIX.md](ROLE_PERMISSION_MATRIX.md).

## Model: two roles + resource ownership
Roles: `CUSTOMER`, `ADMIN` (plus the implicit anonymous guest). Deliberately no RBAC framework, no permission tables — with one store and ≤ 3 staff, `role` + ownership checks cover everything. If staff sub-roles ever arrive (packer vs owner), this doc gains a permission enum first.

## Enforcement layers (defense in depth — all three, always)
1. **Middleware:** `/admin/*` redirects non-admins; `/account/*` redirects anonymous. UX-level only.
2. **Layout/server component:** `admin/layout.tsx` and `account/layout.tsx` re-check via `auth()` — protects rendering.
3. **Every server action & route handler:** re-checks role/ownership before the service call — **this is the actual security boundary.** A copy-pasted action missing its check is the threat model's most likely bug, so:

```ts
// lib/authz.ts — the only vocabulary actions use
requireAdmin(session)                    // throws FORBIDDEN
requireUser(session)                     // throws UNAUTHORIZED
requireOrderAccess(session|guestToken, orderNo)  // owner | valid HMAC token | admin
```
Actions call exactly one `require*` on line 2 (after zod parse). Lint rule flags action files without a `require*` or explicit `// public:` marker comment.

## Ownership rules

| Resource | Who may read | Who may write |
|---|---|---|
| Own cart | Session owner / anon-cookie holder | Same |
| Own orders | Owner; guest via HMAC token (scope: that single order) | Cancel/return: owner or token holder within status rules; everything else admin |
| Own addresses/profile | Owner | Owner |
| Catalog (published) | Public | Admin |
| Catalog (draft/archived) | Admin | Admin |
| Inventory, ledger, config, taxonomy | Admin | Admin (adjustments always attributed — [AUDIT_LOGGING.md](../SECURITY/AUDIT_LOGGING.md)) |
| Other users' anything | Nobody but admin (support need) | — |

## Guest token semantics
`HMAC(orderNo + secret)` in email links → read + status-legal cancel/return for **that order only**. Not a session; grants nothing else; constant-time compare; invalid token → 404 (not 403 — no existence oracle).

## Rules
1. **Deny by default:** new actions start admin-only until the matrix row exists.
2. Status-based guards are authorization too: a customer may cancel *their* order only in PENDING/CONFIRMED — `order.service.transition()` enforces state legality regardless of role ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)).
3. Admin power has limits by design: no editing placed-order snapshots, no free-form stock edits without ledger, no deleting audit rows — even ADMIN can't rewrite history.
4. IDs in requests are never trusted as authorization ("I know the orderId" ≠ access); every lookup is `WHERE id = ? AND (ownership predicate)`.
5. Vertical privilege escalation tests (customer calling admin actions) are part of the integration suite ([INTEGRATION_TESTING.md](../TESTING/INTEGRATION_TESTING.md)).
