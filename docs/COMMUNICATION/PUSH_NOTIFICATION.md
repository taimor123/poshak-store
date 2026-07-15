# Push Notifications — Poshak

**Status: deferred indefinitely — not in MVP, not in the first two roadmap horizons.** Documented so the decision (and the bar for reversing it) is on record.

## Why deferred
1. Web push on this audience is weak: permission prompts convert poorly, iOS Safari support requires installed-PWA, and Android Chrome push competes with the two channels Pakistani shoppers actually attend to — SMS and WhatsApp ([SMS_SYSTEM.md](SMS_SYSTEM.md), [CHAT_SYSTEM.md](CHAT_SYSTEM.md)).
2. Every notification job push could do is already assigned: transactional → email now, SMS/WhatsApp next; marketing → consent-gated email; urgency theatrics → banned by brand ([BRAND_GUIDELINES.md](../DESIGN_SYSTEM/BRAND_GUIDELINES.md)).
3. A permission prompt is a trust withdrawal — spending it near first purchase (our critical trust window, [USER_JOURNEYS.md J1](../PRODUCT/USER_JOURNEYS.md)) for a channel we'd barely use is a bad trade.

## Reconsideration bar (all three, not any)
- A PWA install habit exists (≥ 15% of repeat customers using installed app), AND
- back-in-stock/drop alerts have proven demand exceeding email's reach (subscription volume + open-rate evidence), AND
- WhatsApp channel is live and push would complement rather than duplicate it.

## If/when built (design intent)
Web Push (VAPID) via the notification dispatcher as one more channel adapter ([NOTIFICATION_SYSTEM.md](NOTIFICATION_SYSTEM.md)); permission requested **only in context** (user taps "notify me instantly" on a back-in-stock subscribe — never on page load); events limited to: back-in-stock, shipped, delivered; one-tap disable in account settings; no marketing pushes, period.

Until then: any "add push notifications" task should be challenged against this doc first ([CHANGE_MANAGEMENT.md](../PROJECT_MANAGEMENT/CHANGE_MANAGEMENT.md)).
