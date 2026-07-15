# Data Privacy — Poshak

What we collect, why, how long, and the customer's rights. The public privacy page is generated from this doc (one source). Regulatory frame: Pakistan's PDPB is in flux — we hold ourselves to GDPR-shaped discipline as the safe superset.

## Data inventory (collect nothing not listed)

| Data | Purpose | Basis | Retention |
|---|---|---|---|
| Name, phone, address, city | Delivery + COD contact | Contract (the order) | Orders: 7 years (accounting); anonymized on account deletion |
| Email | Receipts, order lifecycle, auth | Contract / account | With account; guest: with order record |
| Password hash | Auth | Account | Until deletion |
| Order/payment history | Fulfillment, disputes, accounting | Contract + legal | 7 years |
| COD refund bank details | Refund execution | Contract | **Purged 90 days post-settlement** (cron) |
| Return claim photos | Dispute evidence | Legitimate interest | 180 days post-resolution |
| Marketing consent flag + email | Marketing (opt-in only) | Consent | Until withdrawn |
| Back-in-stock email | One notification | Consent | Cleared after send |
| Server logs (hashed user ids, last-4 phones) | Ops, security | Legitimate interest | 30 days |
| Zero-result search queries | Merchandising | Anonymous (no user linkage) | 1 year |

**Never collected:** CNIC, card numbers (gateway-held post-launch), birthdays, gender, precise location, contacts, browsing profiles for ad targeting.

## Customer rights (self-serve or one email)

| Right | Mechanism |
|---|---|
| Access | Account pages show everything we hold; full export on email request ≤ 7 days |
| Correction | Self-serve (profile/addresses) |
| Deletion | Request in profile → anonymization script: PII → tombstones, orders/ledger retained (legal), account login destroyed, confirmation email. Irreversible, stated clearly |
| Marketing withdrawal | One-click unsubscribe + profile toggle; takes effect immediately |
| Complaint | privacy@poshak.pk (owner-aliased), acknowledged ≤ 72h |

## Engineering rules
1. PII stays in the columns designed for it — never in free-text notes, logs, analytics events, or error messages (review item, [CODE_REVIEW_RULES.md](../AI_ASSISTANT/CODE_REVIEW_RULES.md)).
2. Logs: user ids hashed, phones last-4, addresses never ([LOGGING.md](../DEVOPS/LOGGING.md)); Sentry scrubs request bodies on auth/checkout routes.
3. Third-party processors (the complete list, each contractually bound by their DPA): Vercel, Neon, Cloudinary, Resend, Upstash, Sentry. Adding one = row here + privacy page update **before** integration.
4. No third-party ad/analytics trackers at launch (also a performance rule); if analytics arrive, cookieless/aggregate-first options get first look.
5. Cookies: session (essential), anon-cart id (essential) — that's the list; hence no cookie banner theater, and the privacy page says exactly this.
6. Data residency honesty: processors are global (Singapore/US regions); the privacy page states this plainly rather than implying local hosting.
