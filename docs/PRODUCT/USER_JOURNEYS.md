# User Journeys — Poshak

End-to-end emotional journeys (discovery → post-purchase), one per persona ([USER_PERSONAS.md](USER_PERSONAS.md)). Screen-level detail lives in [USER_FLOWS.md](USER_FLOWS.md); this doc captures *context, feelings, and drop-off risks* so design decisions have a why.

## J1 — Ayesha: Instagram ad → first COD purchase (the acquisition journey)

| Stage | What happens | She feels | Drop-off risk → mitigation |
|---|---|---|---|
| Discover | Sees a kurti reel/ad, taps through to PDP | Curious, skeptical of unknown store | Slow load on 4G → LCP budget ([PERFORMANCE_BUDGET.md](../PERFORMANCE/PERFORMANCE_BUDGET.md)); landing on PDP not home |
| Evaluate | Checks photos, price, then *immediately* the size chart | "Will M actually fit me?" | Generic chart kills trust → real measurements + fit note ([SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)) |
| Trust check | Scrolls for COD badge, return policy | "Can I pay on delivery?" | COD + 7-day returns surfaced on PDP, not buried in footer |
| Purchase | Guest checkout, phone + address, COD | Wants this over in a minute | Any forced signup = abandon → guest checkout is P0 |
| Wait | 1–3 days; checks status once | Mild anxiety ("was this real?") | Instant confirmation email + shipped email with tracking |
| Receive | Pays courier, tries it on | Moment of truth | Fit matches chart = trust earned |
| Return? | If size wrong: requests return in-app | Dreads arguing | Clear 7-day window, no-questions size returns ([RETURN_FLOW.md](../ECOMMERCE_CORE/RETURN_FLOW.md)) |
| Retain | "Create account" nudge post-purchase; next visit sees order history | Store feels legitimate | Post-purchase account claim ([FEATURE_SPECIFICATION.md §5](FEATURE_SPECIFICATION.md)) |

**Journey KPI:** ad-click → placed order ≥ 3%; first-order return rate < 10%.

## J2 — Sana: lawn season haul (the seasonal repeat journey)

Discovery is *calendar-driven* (Feb–Jun lawn drops), not ad-driven. She arrives intent-loaded: "new lawn, 3-piece, under 6,000."
1. Lands on home → seasonal banner ("Lawn '26") is her entry point — it must be the first thing she sees in season.
2. Filters: 3-Piece + Lawn + price. Facets must combine cleanly ([FILTER_SYSTEM.md](../SEARCH_DISCOVERY/FILTER_SYSTEM.md)).
3. Opens 6–10 PDPs, compares fabric contents tables (her tailor needs yardage). Missing yardage = instant bounce.
4. Single order, 4–6 packets, COD. Watches free-shipping threshold — the progress bar actively raises her basket size.
5. Post-delivery: checks color truthfulness against photos. A color mismatch is the one thing that loses her forever ([IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)).

**Journey KPI:** items per order ≥ 3 in season; repeat rate next season ≥ 40%.

## J3 — Farah: considered formal purchase (the high-AOV journey)

Multi-session, multi-device, 3–10 days from first visit to order.
1. Session 1 (tablet, afternoon): browses Formals, zooms detail shots, reads fabric/work attributes. Adds 2–3 to wishlist (P1) or leaves tabs open.
2. Session 2 (phone): returns via direct URL/WhatsApp-shared link — **PDP URLs must be stable and shareable** ([URL_STRATEGY.md](../SEO/URL_STRATEGY.md)).
3. Decision blockers: card distrust → bank transfer (post-launch) or COD for large amounts; sizing on a 24,500 PKR outfit → measurement chart + WhatsApp query (contact visible).
4. Orders 2 outfits for an event date; delivery estimate text matters ("will it arrive before the 14th?").
5. Post-purchase: careful unboxing; packaging quality influences her review-by-word-of-mouth.

**Journey KPI:** AOV ≥ 3× store average; wishlist→order conversion ≥ 15% (post-launch metric).

## J4 — Bilal: daily operations loop (the admin journey)

Morning (20 min): dashboard → confirm overnight orders → print packing slips → hand to packer.
Midday (10 min): mark packed → courier pickup → enter tracking numbers → mark shipped (emails fire automatically).
Evening (15 min): reconcile courier delivery report → mark delivered; check low-stock card; answer WhatsApp queries.
Weekly: add new arrivals (photo → form → publish), review cancelled/refused orders for patterns.

**Journey KPI:** total admin time ≤ 1 hr/day; order confirm→ship ≤ 24h.

## Cross-journey truths
1. **The size chart is the conversion moment** for stitched; **the fabric-contents table** is it for unstitched. Both get design priority over everything except checkout.
2. Trust is built in the first order and spent thereafter — every journey's retention hinges on delivery matching promise.
3. Every journey has a WhatsApp escape hatch (visible contact) until self-serve flows mature.
