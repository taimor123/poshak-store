# Frontend Security — Poshak

Client-side rules. The server never trusts the client regardless ([BACKEND_SECURITY.md](../BACKEND/BACKEND_SECURITY.md)); this doc keeps the client from being the weak link anyway.

## Core rules

| Area | Rule |
|---|---|
| XSS | React escaping everywhere; `dangerouslySetInnerHTML` banned except the sanitized `<StructuredData>` JSON-LD component (serialized with `JSON.stringify` + `<`/`u2028` escaping). Product descriptions are plain text/whitelisted markdown rendered through a sanitizer — admin input is NOT trusted HTML |
| Secrets | Only `NEXT_PUBLIC_*` values reach the bundle; CI greps builds for known secret prefixes (`sk_`, `re_`, `DATABASE_URL`) ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)) |
| Auth state | Session in httpOnly cookies (Auth.js default) — never tokens in localStorage; client reads session via server-rendered props, not exposed JWTs |
| CSP | `default-src 'self'`; images: self + Cloudinary; connect: self + Sentry; script: self + nonce for JSON-LD; `frame-ancestors 'none'`; report-only first two weeks then enforce |
| Headers | `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` minimal (no camera/mic/geo) |
| CSRF | Server actions carry Next's origin checks; the payment webhook route is signature-gated instead ([PAYMENT_FLOW.md](../ECOMMERCE_CORE/PAYMENT_FLOW.md)) |
| Open redirects | `next` param validated relative-path-only ([ROUTING_STRUCTURE.md](ROUTING_STRUCTURE.md)) |
| Client storage | Guest cart mirror only (variantIds + qty — no PII, no prices trusted back); zod-validated on read, versioned, discarded if malformed |
| PII display | Order tracking via guest token shows delivery details by design; token is unguessable HMAC — never enumerate order numbers in client code |
| Admin UI | Role checks are server-side; the client merely hides admin affordances — hiding is UX, not security |
| Dependencies | `pnpm audit` in CI; no scripts from third-party CDNs, no analytics snippets pasted raw — everything through vetted packages ([CI_CD_PIPELINE.md](../DEVOPS/CI_CD_PIPELINE.md)) |
| Uploads | Admin-only, signed-URL direct to Cloudinary; client validates early but server signature constrains folder/format/size ([FILE_UPLOAD_SECURITY.md](../MEDIA/FILE_UPLOAD_SECURITY.md)) |

## Payment-adjacent (launch = COD, but rules stand)
No card data ever touches our origin (gateway-hosted page post-launch); the return-URL page trusts nothing from query params — order state comes from our server ([PAYMENT_FLOW.md §CARD](../ECOMMERCE_CORE/PAYMENT_FLOW.md)); amounts displayed client-side are echoes — the server recomputes and 409s on mismatch.

## Review hooks
Security-relevant frontend changes (new external resource, new storage key, new `dangerouslySetInnerHTML`, CSP edit) get a security checklist entry in the PR per [CODE_REVIEW_RULES.md](../AI_ASSISTANT/CODE_REVIEW_RULES.md) and an [OWASP_CHECKLIST.md](../SECURITY/OWASP_CHECKLIST.md) pass.
