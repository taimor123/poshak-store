# Next.js Guidelines — Poshak

House rules for Next.js 15 App Router. Architecture overview: [FRONTEND_ARCHITECTURE.md](FRONTEND_ARCHITECTURE.md).

## Server/client boundary
1. **Default server.** `'use client'` only on interaction leaves (gallery, size selector, cart drawer, checkout form, filter sheet, admin forms). Never on layouts/pages.
2. Pass **serializable props** across the boundary; server actions passed as props for mutations. No context providers above the shell except theme-less essentials (toaster, cart-count hydrator).
3. `server-only` package imported in `lib/services/*` and `lib/db.ts` so a client import fails the build, not the runtime.

## Data & caching
- Fetch in server components via services; **route-level `revalidateTag`**: `product:{id}`, `category:{id}`, `config` — admin mutations call `revalidateTag`, never `revalidatePath` blanket nukes. Details: [DATA_FETCHING_STRATEGY.md](DATA_FETCHING_STRATEGY.md) / [CACHING_STRATEGY.md](../PERFORMANCE/CACHING_STRATEGY.md).
- `generateStaticParams` for top categories + static pages; PDPs are dynamic with tag cache (stock freshness).
- `unstable_cache`/`cache()` wrapping only inside services, keyed explicitly — components never construct cache keys.

## Metadata & SEO
- Every page exports `generateMetadata` (title template `%s · Poshak`, canonical, OG) — rules in [TECHNICAL_SEO.md](../SEO/TECHNICAL_SEO.md).
- JSON-LD via a `<StructuredData>` component per [STRUCTURED_DATA.md](../SEO/STRUCTURED_DATA.md).

## Files & conventions
- Route files stay thin: `page.tsx` = fetch + compose; `loading.tsx` = skeleton per [EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md); `error.tsx` = friendly boundary; `not-found.tsx` on storefront root.
- Route groups: `(storefront)`, `(auth)`, `admin` — [ROUTING_STRUCTURE.md](ROUTING_STRUCTURE.md).
- `next/image` mandatory for all product imagery with Cloudinary loader, explicit `sizes`, 3:4 aspect containers; `fetchpriority` high on the LCP image only.
- `next/font` in root layout only — the single place typefaces are named ([DESIGN_TOKENS.md §Fonts](../DESIGN_SYSTEM/DESIGN_TOKENS.md)).
- Middleware: admin gate, anon-cart cookie, canonical host — keep < 1ms logic, no DB calls.

## Server actions
- Always `zod`-parse input first line; always re-check session/role; return typed result unions, throw only for unexpected errors ([ERROR_HANDLING.md](ERROR_HANDLING.md)).
- One action = one intent (no `updateProduct(kind: 'publish'|'archive'|…)` switches).
- Mutating actions call `revalidateTag` for affected entities before returning.

## Env & config
- `NEXT_PUBLIC_*` only for genuinely public values (site URL, Cloudinary cloud name). Everything else server-side ([ENVIRONMENT_VARIABLES.md](../DEVOPS/ENVIRONMENT_VARIABLES.md)).
- Feature flags read from `StoreConfig` server-side; never ship client-side secrets-as-flags.

## Forbidden
`getServerSideProps`/pages-router patterns · `useEffect` data fetching · `router.push` for state that belongs in URL params (use `<Link>`/`useSearchParams`) · `dangerouslySetInnerHTML` except the sanitized JSON-LD component · blanket `export const dynamic = 'force-dynamic'` (justify per route).
