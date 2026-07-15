# Environment Variables — Poshak

All configuration enters through env vars, validated at boot by `lib/env.ts` (zod) — a missing/malformed var fails the build/boot with its name, not a runtime mystery. `.env.example` mirrors this table and never contains real values.

## Registry

| Variable | Scope | Purpose |
|---|---|---|
| `DATABASE_URL` | server | Pooled Neon/local PG connection |
| `DIRECT_DATABASE_URL` | CI only | Migrations ([MIGRATION_STRATEGY.md](../DATABASE/MIGRATION_STRATEGY.md)) |
| `AUTH_SECRET` | server | Auth.js JWT signing (256-bit) |
| `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET` | server | Google OAuth |
| `GUEST_TOKEN_SECRET` | server | Order-link HMAC (distinct from AUTH_SECRET — independent rotation) |
| `CRON_SECRET` | server | Cron route header check |
| `RESEND_API_KEY` | server | Email |
| `EMAIL_FROM` | server | `Poshak <orders@poshak.pk>` |
| `CLOUDINARY_CLOUD_NAME` | **public** | Image URLs |
| `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | server | Upload signing |
| `UPSTASH_REDIS_REST_URL` / `_TOKEN` | server | Rate limiting (optional in dev) |
| `SENTRY_DSN` | public | Error reporting |
| `NEXT_PUBLIC_SITE_URL` | public | Canonicals, email links |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | seed only | Never set in prod after first rotation |
| *(post-launch)* `PAYMENT_PROVIDER`, `SAFEPAY_*`/`PAYFAST_*` | server | Gateway adapter selection + creds ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |

**Business numbers are NOT env vars** — free-shipping threshold, return window, zones live in `StoreConfig` (admin-editable, [BACKEND_ARCHITECTURE.md §Configuration](../BACKEND/BACKEND_ARCHITECTURE.md)). Env is for infrastructure identity, config is for business decisions.

## Rules
1. `NEXT_PUBLIC_` prefix only for genuinely public values (the two above); CI greps built client bundles for secret prefixes (`re_`, `sk_`, `postgres://`) as a tripwire ([FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md)).
2. Reads only via `lib/env.ts` — `process.env.X` elsewhere is lint-banned ([NODEJS_GUIDELINES.md](../BACKEND/NODEJS_GUIDELINES.md)).
3. **Distinct values per environment** — dev/preview/prod never share secrets; preview gets its own Resend/Cloudinary sandbox creds.
4. Storage: Vercel env manager (prod/preview) + local `.env.local` (gitignored) + owner's password manager as the master record. No secrets in code, CI logs, or chat.
5. Rotation: quarterly for AUTH/GUEST_TOKEN/CRON secrets ([SECURITY_POLICY.md §cadence](../SECURITY/SECURITY_POLICY.md)); ≤ 24h on suspicion; JWT secret rotation uses the dual-verify window ([AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md)).
6. Adding a var = row here + zod entry + `.env.example` line, one PR — the boot validator makes forgetting impossible to hide.
