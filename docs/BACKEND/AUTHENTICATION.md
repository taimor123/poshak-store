# Authentication — Poshak

Who you are. Authorization (what you may do): [AUTHORIZATION.md](AUTHORIZATION.md). Hardening details: [AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md).

## Stack: Auth.js v5 (NextAuth), JWT session strategy

| Method | Who | Notes |
|---|---|---|
| Credentials (email + password) | Customers, admins | argon2id hashing; zod-validated |
| Google OAuth | Customers | Auto-links to existing account with same **verified** email; never creates a second account |
| Guest token (HMAC) | Guest order tracking | Not a session — a per-order signed capability link |

## Session model
- JWT in httpOnly, `SameSite=Lax`, `Secure` cookie. Claims: `sub` (userId), `role`, `iat/exp`.
- Lifetime: 30 days rolling for customers; **8 hours absolute for admins** (re-login daily — cheap insurance).
- Role changes / password changes bump a per-user `sessionVersion` claim check → old JWTs invalid on next request (the standard JWT-revocation gap, closed at the request layer by comparing against the DB value on privileged routes).

## Flows

| Flow | Behavior |
|---|---|
| Register | Email + password + name → account created, verification email sent async — **login not blocked on verification**; unverified accounts can shop but can't claim guest orders ([CUSTOMER_RULES.md](../BUSINESS/CUSTOMER_RULES.md)) |
| Login | Rate-limited (10/15min/IP + per-account lockout curve in [AUTH_SECURITY.md](../SECURITY/AUTH_SECURITY.md)); generic "email or password incorrect" (no user-existence oracle) |
| Password reset | Single-use token, 30 min TTL, hashed at rest; request response identical whether email exists or not; all sessions invalidated on reset |
| Email verification | Signed link, 24h TTL, re-sendable with cooldown |
| Google | Standard OAuth; profile email must be verified by Google; no password set — "set a password" available in profile |
| Logout | Cookie cleared; "log out everywhere" bumps sessionVersion |
| Guest → account | On registration/login with matching verified email, guest orders (by `guestEmail`) attach to the account |

## Checkout & auth
Checkout **never requires auth** (guest right). Logged-in checkout pre-fills; the post-purchase account nudge reuses order details. Cart merge on login per [CART_FLOW.md §Merge](../ECOMMERCE_CORE/CART_FLOW.md).

## Admin authentication
Same credentials mechanism, `role=ADMIN` flag set only via seed or existing-admin action (no self-serve admin signup path exists at all). 2FA (TOTP) is a fast-follow before the store handles real volume; the seam exists in the login flow design.

## Implementation notes
Auth config in `lib/auth.ts`; `auth()` helper is the only session accessor (no direct cookie reads); middleware handles redirect UX while **every privileged action/layout re-checks server-side** — middleware is convenience, not the security boundary ([AUTHORIZATION.md](AUTHORIZATION.md)).
