# OWASP Checklist — Poshak

OWASP Top 10 (2021) mapped to our controls. Run fully **pre-launch** and **pre-payment-gateway**; each item gets ✅/❌ + evidence link in the release notes ([RELEASE_PLAN.md](../PROJECT_MANAGEMENT/RELEASE_PLAN.md)).

| # | Risk | Our controls | Verify by |
|---|---|---|---|
| A01 | Broken Access Control | `require*` on every action; ownership predicates; deny-by-default; matrix ([ROLE_PERMISSION_MATRIX.md](../BACKEND/ROLE_PERMISSION_MATRIX.md)) | Integration tests: customer→admin actions 403; guest token cross-order 404; IDOR probes on orders/addresses ([INTEGRATION_TESTING.md](../TESTING/INTEGRATION_TESTING.md)) |
| A02 | Cryptographic Failures | TLS everywhere; argon2id passwords; HMAC tokens; hashed reset tokens; no card data held | Config review; token entropy check; `sslmode=require` confirmed |
| A03 | Injection | Prisma parameterization; tagged-template raw SQL only; sanitized rich text; zod at every boundary | Lint rules green; grep for `$queryRawUnsafe`/string SQL = zero; XSS probe on description/notes fields |
| A04 | Insecure Design | This doc set: threat model, invariants (oversell guard, snapshot orders, append-only ledgers), abuse gates on returns/COD | Design docs current; concurrency tests green |
| A05 | Security Misconfiguration | Security headers + CSP; no default creds (seed admin rotated); debug surfaces (`/dev/*`) excluded from prod builds; error pages leak nothing | Header scan (securityheaders.com); prod 404 on /dev/components; error-page content check |
| A06 | Vulnerable Components | Lockfile; `pnpm audit` CI gate (high+ fails); Renovate weekly; no postinstall scripts | CI config + zero outstanding highs at release |
| A07 | Identification & Auth Failures | Rate limits + lockout curve; generic auth errors; session rules (8h admin); breach-password rejection ([AUTH_SECURITY.md](AUTH_SECURITY.md)) | Brute-force test hits 429/lockout; user-enumeration probes return uniform responses |
| A08 | Software & Data Integrity | CI-only deploys; branch protection; webhook signatures; idempotency keys; append-only audit rows | Deploy path review; webhook forgery test (bad sig → 400) |
| A09 | Logging & Monitoring Failures | Structured logs w/ request ids; Sentry alerts (auth spikes, webhook failures, 500s, ledger mismatch); NotificationLog; [AUDIT_LOGGING.md](AUDIT_LOGGING.md) | Trigger each alert in staging once; confirm pages/emails fire |
| A10 | SSRF | No user-supplied URL fetching anywhere (uploads are direct-to-Cloudinary; no URL-import features); outbound calls to fixed allowlisted hosts | Grep for `fetch(` with dynamic hosts = zero |

## Beyond Top 10 (our additions)
Business-logic abuse: negative/overflow quantities rejected (zQty caps), price-echo mismatch 409s, refund ≤ paid amount enforced, transition table closed ([ORDER_LIFECYCLE.md](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md)) — each with a test · Rate-limit coverage table reviewed ([BACKEND_SECURITY.md](../BACKEND/BACKEND_SECURITY.md)) · File-upload matrix per [FILE_UPLOAD_SECURITY.md](../MEDIA/FILE_UPLOAD_SECURITY.md).

Owner of the pass: whoever cuts the release; failures block launch, no exceptions without a dated risk-acceptance note from the owner in this file's history.
