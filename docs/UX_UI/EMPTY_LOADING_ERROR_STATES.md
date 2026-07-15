# Empty, Loading & Error States — Poshak

Page-level compositions for the three non-happy states. Component-level matrix: [UI_STATES.md](../DESIGN_SYSTEM/UI_STATES.md). Copy voice: [BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md). Principle #5 applies: never strand the user.

## Loading — skeletons, not spinners
Rule: **the skeleton is the layout.** Every async page renders a skeleton matching its final geometry (image containers pre-sized 3:4) so content swap causes zero shift. Spinners are allowed only *inside* a button that was just pressed.

| Surface | Skeleton |
|---|---|
| Category grid | 6 card skeletons (image block + 2 text lines + price line) |
| PDP | Gallery block + title/price lines + chip row + button block |
| Cart/account | 3 line-row skeletons |
| Admin tables | 8 row skeletons, real column widths |
| Shimmer | 1.6s sweep, stops under `prefers-reduced-motion` |

Slow-response addendum: past 5s, add "Still loading — your connection looks slow" under the skeleton; never time out client-side before 30s.

## Empty — always an invitation, never a void
Anatomy: small illustration/icon (`icon-xl`, ink-600) → one-line message (what + why) → **one** forward CTA. Never two CTAs, never a paragraph.

| Surface | Message | CTA |
|---|---|---|
| Empty cart | "Your cart is empty — see what's new" | New In |
| No search results | "Nothing for '{q}' — check spelling or browse" | Categories + bestsellers rail |
| Filtered to zero | "No items match these filters" (filters stay visible) | Clear filters |
| No orders yet | "Your orders will appear here" | Start shopping |
| Empty category | "New pieces coming soon" | Sibling categories |
| Admin: no pending orders | "All caught up 🎉" | — (earned emptiness is a reward) |
| Admin: no products | "List your first product" | New product |

## Errors — apologize once, fix fast
Anatomy: what happened (plain words) → what to do next (action) → escape hatch (WhatsApp/contact for checkout-critical failures). Never: codes as the message, blame ("invalid input"), or dead ends.

| Failure | Treatment |
|---|---|
| Route error (`error.tsx`) | "Something went wrong on our side." + Retry + home link; auto-reported to Sentry with digest ID shown small ("ref: a1b2") |
| 404 | "That page doesn't exist — maybe the dress sold out?" + search + bestsellers |
| Stock conflict at checkout | Banner names the item(s), cart auto-adjusted, "Review and place again" ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)) |
| Payment/gateway down (post-launch) | Card option disabled inline: "Card payments are temporarily down — COD still works" |
| Form validation | Inline per field on blur + submit summary linking first error |
| Network failure on action | Toast "Couldn't reach the store — tap to retry" (retains payload) |
| Partial page failure | Failed block degrades alone (e.g., related-products rail hides); page never dies for a rail |
| Admin destructive failure | Dialog stays open with the error inside it — never close-and-toast on failure |

## Enforcement
Each new page/PR declares its three states in the description; Playwright asserts skeleton→content swap on the golden paths; the copy table above is the source for i18n keys later.
