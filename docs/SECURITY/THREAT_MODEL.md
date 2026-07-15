# Threat Model — Poshak

What can hurt this specific store, ranked by likelihood × impact. Refreshed quarterly and before the payment-gateway launch.

## Assets worth attacking
Customer PII (names, phones, addresses) · order/payment records · admin access (= catalog + customer data + refund power) · store funds (refund fraud, COD abuse) · brand trust (defacement, fake comms) · infrastructure quota (free tiers are small).

## Threats, ranked

| # | Threat | Vector | Likelihood | Controls |
|---|---|---|---|---|
| 1 | **COD abuse / fake orders** | Bot or grudge orders to burn courier fees | High (it's the market's known failure mode) | Phone validation, rate limits, refusal tracking (P2 prepay gate), order caps ([CUSTOMER_RULES.md](../BUSINESS/CUSTOMER_RULES.md)) |
| 2 | **Return/refund fraud** | Wrong-item swap returns, fake damage claims | High | Photo evidence gates, QC photos both directions, second-eyes rule, serial-pattern flags ([RETURN_FLOW.md §Abuse](../ECOMMERCE_CORE/RETURN_FLOW.md), [DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)) |
| 3 | **Admin account takeover** | Phished/reused password | Medium, catastrophic impact | argon2, lockout curve, 8h sessions, 2FA fast-follow, no self-serve admin signup, attribution on everything ([AUTH_SECURITY.md](AUTH_SECURITY.md)) |
| 4 | **Credential stuffing (customer)** | Reused passwords from other breaches | Medium | Rate limits + lockout, breach-password rejection (zxcvbn + HIBP-list check), no PII beyond addresses exposed post-login |
| 5 | **Scraping / inventory surveillance** | Competitors scraping catalog/prices | High, low harm | Accept (public data); rate limits keep it polite; watch for quota abuse |
| 6 | **Injection/XSS via admin inputs** | Product descriptions, notes rendered to customers | Medium | Sanitized rendering, plain-text-first fields, CSP ([FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md)) |
| 7 | **Guest-order token guessing** | Enumerate order URLs | Low | HMAC tokens, constant-time compare, uniform 404 ([AUTHORIZATION.md §Guest](../BACKEND/AUTHORIZATION.md)) |
| 8 | **Webhook forgery** (post-gateway) | Fake payment confirmations | Low now, high impact later | Signature verification, idempotency, amount cross-check, out-of-order handling ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |
| 9 | **Supply-chain (npm)** | Malicious dependency update | Low-medium | Lockfile, no install scripts, audit CI, Renovate review-not-automerge ([NODEJS_GUIDELINES.md §Dependencies](../BACKEND/NODEJS_GUIDELINES.md)) |
| 10 | **Free-tier exhaustion as DoS** | Burn email/image/DB quotas | Medium | Rate limits, quota alarms at 70–80%, degradation plans ([MONITORING.md](../DEVOPS/MONITORING.md)) |
| 11 | **Brand impersonation** | Fake Instagram/WhatsApp "Poshak" accounts taking payments | Medium (market-typical) | Official channels listed on-site, "we never ask for card/password in chat" ([CHAT_SYSTEM.md](../COMMUNICATION/CHAT_SYSTEM.md)), verified profiles ASAP |

## Non-threats (explicitly out of scope)
Nation-state actors, DDoS beyond free-tier absorption (Vercel's problem + acceptable downtime), physical warehouse security (offline concern), insider threat beyond attribution logging (a 2-person team's control is trust + logs).

## Standing review triggers
New upload surface, new payment method, new role, new external integration → mini threat-model addendum in the PR before build ([CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md)).
