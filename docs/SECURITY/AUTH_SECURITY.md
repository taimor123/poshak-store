# Auth Security — Poshak

Hardening details for the flows defined in [../BACKEND/AUTHENTICATION.md](../BACKEND/AUTHENTICATION.md).

## Password policy
- 8–72 chars, no composition theater (no "1 uppercase 1 symbol" rules) — length + breach-check beat complexity rules.
- **zxcvbn score ≥ 2** client + server, and rejection against a bundled top-100k breached-password list ("password123" dies at the door). Full HIBP API integration: post-launch nice-to-have.
- argon2id: memory 19 MiB, iterations 2, parallelism 1 (OWASP baseline; serverless-memory-friendly), unique salt per hash (argon2 default). Parameters versioned in the hash string → transparent upgrade-on-login later.
- No password hints, no security questions, no forced rotation (rotation only on compromise).

## Brute-force & enumeration defense

| Control | Value |
|---|---|
| Per-IP login rate | 10 / 15 min → 429 |
| Per-account lockout curve | 5 fails → 1 min · 10 → 15 min · 20 → 1 h (sliding, resets on success) |
| Lockout response | Identical "email or password incorrect" + generic "too many attempts" — lockout state itself doesn't confirm account existence |
| Register / reset / verify responses | Uniform regardless of account existence; reset always "if that email exists, we've sent a link" |
| Reset token | 32 bytes random, SHA-256 at rest, 30 min TTL, single-use, all sessions invalidated on successful reset |
| OAuth | `state` + PKCE (Auth.js default); Google-verified emails only auto-link ([AUTHENTICATION.md §Google](../BACKEND/AUTHENTICATION.md)) |

## Session hardening
httpOnly + Secure + SameSite=Lax cookie · JWT secret 256-bit, env-held, rotated with dual-verify window on rotation · `sessionVersion` claim checked against DB on privileged routes (revocation gap closed where it matters) · admin absolute 8h expiry · login/logout/lockout events logged (hashed identifiers — [AUDIT_LOGGING.md](AUDIT_LOGGING.md)).

## Admin-specific
No admin signup path exists in code · role grant only by existing admin, logged with actor · seed credentials force-rotated at first login (flag) · **TOTP 2FA is a committed fast-follow before online payments go live** — the gateway launch checklist includes it ([IMPLEMENTATION_PLAN.md §fast-follows](../PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)) · admin actions from a new device/IP → notification email to the owner (cheap canary).

## Customer-visible security UX
Sessions-and-devices list with "log out everywhere" (profile) · email notification on password change ("wasn't you? reset here + contact") · no CAPTCHA at launch (rate limits + lockouts first — CAPTCHAs tax the honest majority; add Turnstile only if bot pressure proves it, [THREAT_MODEL.md #4](THREAT_MODEL.md)).
