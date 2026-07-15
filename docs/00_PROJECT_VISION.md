# Poshak — Project Vision & Documentation Index

**Poshak** is a single-vendor ecommerce website selling Pakistani ladies' eastern wear (unstitched suits, ready-to-wear pret, formals) to customers in Pakistan. Admin adds dresses; customers buy them. PKR currency, COD-first, mobile-first, **UI quality is the primary product differentiator**.

Full vision: [PRODUCT/PRODUCT_VISION.md](PRODUCT/PRODUCT_VISION.md) · Launch plan: [PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md](PROJECT_MANAGEMENT/IMPLEMENTATION_PLAN.md)

## Non-negotiables (apply everywhere)
1. **No rentals, ever.** Sell-only. No marketplace/multi-vendor concepts — one store, one admin team.
2. **Single-file theming:** every color and font in the product comes from `src/styles/tokens.css` — change the brand by editing that one file. Spec: [DESIGN_SYSTEM/DESIGN_TOKENS.md](DESIGN_SYSTEM/DESIGN_TOKENS.md).
3. **Reusable components only:** UI is assembled from the component library; no one-off styled markup. Spec: [FRONTEND/COMPONENT_ARCHITECTURE.md](FRONTEND/COMPONENT_ARCHITECTURE.md).
4. Money is integer paisa; never floats, never client-side money math.
5. Never oversell (conditional stock UPDATE inside the order transaction).

## Documentation map

| Folder | Contents |
|---|---|
| [PRODUCT/](PRODUCT/) | Vision, PRD, personas, journeys, flows, feature spec, MVP scope, roadmap |
| [BUSINESS/](BUSINESS/) | Business model, customer rules, refund/cancellation policies, disputes |
| [ECOMMERCE_CORE/](ECOMMERCE_CORE/) | Order/cart/checkout/payment/shipping/return/exchange/inventory/product lifecycles |
| [DESIGN_SYSTEM/](DESIGN_SYSTEM/) | Brand, **design tokens (single theming file)**, color, typography, spacing, icons, motion, components, UI states |
| [UX_UI/](UX_UI/) | UX principles, page architecture, screen specs, responsive/mobile-first, accessibility, empty/loading/error states |
| [FASHION_DOMAIN/](FASHION_DOMAIN/) | Taxonomy, attributes, sizes, measurements, fabrics, color variants, occasions, images, descriptions |
| [FRONTEND/](FRONTEND/) | Next.js architecture, component architecture, state, data fetching, routing, forms, errors, security |
| [BACKEND/](BACKEND/) | Architecture, API design/endpoints, authn/authz, roles, validation, errors, security |
| [DATABASE/](DATABASE/) | Architecture, schema, ERD, Prisma guidelines, migrations, indexing, security |
| [SEARCH_DISCOVERY/](SEARCH_DISCOVERY/) | Search, filters, sorting, recommendations, search SEO |
| [MEDIA/](MEDIA/) | Image management/optimization, CDN, upload security |
| [COMMUNICATION/](COMMUNICATION/) | Notifications, email, SMS, push, chat |
| [SEO/](SEO/) | Strategy, technical, product SEO, content, structured data, URLs |
| [PERFORMANCE/](PERFORMANCE/) | Budgets, Next.js/database/API performance, caching |
| [SECURITY/](SECURITY/) | Policy, threat model, OWASP, auth security, privacy, audit logging |
| [TESTING/](TESTING/) | Strategy, unit/integration/E2E, QA checklist |
| [DEVOPS/](DEVOPS/) | Setup, env vars, CI/CD, deployment, monitoring, logging, backups |
| [AI_ASSISTANT/](AI_ASSISTANT/) | Rules for AI-assisted development (coding, architecture, review, task execution) |
| [PROJECT_MANAGEMENT/](PROJECT_MANAGEMENT/) | Implementation plan, phases, tasks, releases, change management, tech debt |

## Scope notes on this structure
- The original doc-tree template listed RENTAL_RULES, RENTAL_LIFECYCLE, MARKETPLACE_RULES, SELLER_RULES, and COMMISSION_MODEL. **These are intentionally absent** — they contradict locked scope (sell-only, single vendor). Store economics live in [BUSINESS/BUSINESS_MODEL.md](BUSINESS/BUSINESS_MODEL.md).
- The template listed DRIZZLE_GUIDELINES; the decided ORM is Prisma, so the doc is [DATABASE/PRISMA_GUIDELINES.md](DATABASE/PRISMA_GUIDELINES.md).
- The operational CLAUDE.md lives at the **repo root** (the tool reads it there); [AI_ASSISTANT/](AI_ASSISTANT/) holds the extended rule set it links to.
