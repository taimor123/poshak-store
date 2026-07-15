# Brand Guidelines — Poshak

Who Poshak is visually and verbally. Token-level specifics live in [COLOR_SYSTEM.md](COLOR_SYSTEM.md) and [TYPOGRAPHY_SYSTEM.md](TYPOGRAPHY_SYSTEM.md); components in [COMPONENT_LIBRARY.md](COMPONENT_LIBRARY.md).

## Brand essence

- **Name:** Poshak (پوشاک — "attire"). Latin script for the wordmark; the Urdu word may appear as a supporting motif, never as the primary lockup.
- **Personality:** a trusted boutique, not a bazaar. Refined but warm; confident but never loud. Think of a well-run designer outlet where the staff tells you honestly that a cut runs small.
- **Positioning line (internal):** *Eastern wear you can trust to fit.*
- **Tagline (customer-facing):** "Pehno apni pehchaan" — wear your identity. (Working option; validate before launch.)

## Brand pillars → design consequences

| Pillar | What it means in UI |
|---|---|
| **Honesty** | Real measurements, real colors, visible stock states. Never dark patterns: no fake countdown timers, no invented "3 people are viewing this". "Only 2 left" appears only when literally true ([FEATURE_SPECIFICATION.md §1.4](../PRODUCT/FEATURE_SPECIFICATION.md)). |
| **Craft** | Generous whitespace, disciplined type scale, one accent used sparingly. The product photography is the hero; chrome stays quiet. |
| **Ease** | COD-first checkout, plain language, no jargon. Every error tells the user what to do next. |
| **Heritage, modern** | Eastern-wear soul (deep maroon, gold accents) in a contemporary, minimal layout — not ornamental borders and paisley overload. |

## Voice & tone

- **Language:** English UI with natural Roman-Urdu warmth where it helps ("Shukriya! Your order is confirmed."). Never forced. Product copy in English.
- **Register:** talk like a knowledgeable friend, not a corporation. "This kameez runs small — we'd size up" beats "Please consult the size chart."
- Numbers concrete: "Delivered in 2–3 days in Lahore", never "fast shipping".
- Errors: apologize once, state the fix. "That size just sold out — S and L are still available."
- Never: ALL-CAPS urgency, exclamation stacking, "Hurry!!", guilt copy ("Don't miss out!").

### Microcopy reference
| Moment | Copy |
|---|---|
| Add to cart | "Added to your cart" |
| Empty cart | "Your cart is empty — see what's new" |
| Order placed (COD) | "Order placed! Keep PKR {total} ready — we'll confirm shortly." |
| Shipped | "Your order is on its way 🎉 Track it with {courier}." |
| Out-of-stock size | "Sold out — get an email when it's back" |

## Logo & wordmark
- Wordmark: "Poshak" set in the display serif ([TYPOGRAPHY_SYSTEM.md](TYPOGRAPHY_SYSTEM.md)), letterspaced +2%. No icon in v1; the wordmark is the mark.
- Clearspace: ≥ 1× cap-height on all sides. Minimum size 24 px height on screen.
- On light: ink color; on maroon: ivory. Never gold text on ivory (contrast, [COLOR_SYSTEM.md §Accessibility](COLOR_SYSTEM.md)).

## Imagery direction
Product photography rules are governed by [IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md) — brand adds: warm-neutral set dressing, natural light look, no heavy vignettes or filters; lifestyle banners show garments in motion (dupatta drape, walking shots) rather than static catalog poses.

## Applications
- **Email templates:** ivory background, maroon header band with ivory wordmark, single-column, system-safe fallback fonts.
- **Packing slip:** monochrome, wordmark top-left, order number top-right, thank-you line with tagline at foot.
- **Social/OG images:** cover photo + ivory frame + wordmark bottom-left.

## Don'ts
- No gradients on brand surfaces; flat color only.
- No more than one gold-accent element per screen.
- No decorative Urdu calligraphy as texture (respect: it's language, not wallpaper).
- No stock photos of models in western dresses — every image is our inventory.
