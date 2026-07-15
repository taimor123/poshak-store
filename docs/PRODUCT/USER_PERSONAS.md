# User Personas — Poshak

Four personas drive design decisions. When features conflict, priority order is: Ayesha > Sana > Farah > Bilal (admin needs are gated separately — Bilal never blocks a customer-facing decision, but admin features are scoped to what Bilal can actually operate).

---

## 1. Ayesha — the everyday buyer (primary)

| | |
|---|---|
| Age / location | 27, Lahore |
| Occupation | Marketing executive |
| Device | Android phone (mid-range), Chrome; shops during commute and at night |
| Payment habit | COD strongly preferred; occasionally JazzCash/card |

**Goals**
- Buy 2–4 kurtis / ready-to-wear 2-piece suits per month within 2,500–7,000 PKR each.
- Know the dress will fit *before* ordering — she's been burned by inconsistent sizing.

**Frustrations**
- "Medium" means nothing across brands; size charts are often stock images unrelated to the actual garment.
- Instagram sellers ghost her after payment; no tracking.
- Long checkout forms on mobile.

**What she needs from Poshak**
- Measurement chart on every PDP with the *actual* garment's measurements (this is exactly the per-product override in [SIZE_SYSTEM.md](../FASHION_DOMAIN/SIZE_SYSTEM.md)).
- Guest checkout + COD in under 2 minutes.
- SMS/email with tracking number.

**Success looks like:** Ayesha reorders within 30 days and saves her address.

---

## 2. Sana — the unstitched / seasonal shopper

| | |
|---|---|
| Age / location | 33, Faisalabad |
| Occupation | School teacher; gets her suits stitched by a local tailor |
| Device | Android phone; heavy WhatsApp user |
| Payment habit | COD almost exclusively |

**Goals**
- Buy 4–6 unstitched 3-piece suits per lawn season (2,000–6,000 PKR each), plus khaddar/linen in winter.
- Know exactly what's in the packet: fabric of each piece, yardage, whether the dupatta is printed or plain.

**Frustrations**
- Listings that don't state yardage or which pieces are included — her tailor needs this.
- Being shown "select size" UI for unstitched fabric (a sign the seller doesn't understand the product).
- Color looking different on arrival than in photos.

**What she needs from Poshak**
- Unstitched PDPs that lead with fabric contents per piece (shirt: 3m lawn, dupatta: 2.5m chiffon, trouser: 2.5m cambric) — no size selector ([SIZE_SYSTEM.md §Unstitched](../FASHION_DOMAIN/SIZE_SYSTEM.md)).
- True-to-color photography standards ([IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)).
- Seasonal browsing: lawn collections surfaced prominently Feb–Jun, khaddar/linen Oct–Jan.

**Success looks like:** Sana buys a full lawn-season haul in one order and returns nothing.

---

## 3. Farah — the considered formal buyer

| | |
|---|---|
| Age / location | 38, Islamabad |
| Occupation | Homemaker; buys for herself and daughters |
| Device | Tablet + phone; shops in the afternoon, deliberately |
| Payment habit | Bank transfer or COD for large amounts |

**Goals**
- Buy formal/semi-formal outfits at 15,000–60,000 PKR; often 2–3 outfits per event season.
- Compare fabric, work detail, and embellishment closely.

**Frustrations**
- Low-quality photos hide fabric texture and embroidery detail.
- No fabric/care information; can't tell chiffon from crinkle chiffon.
- Doesn't trust card entry on unfamiliar sites.

**What she needs from Poshak**
- High-resolution zoomable detail shots ([IMAGE_GUIDELINES.md](../FASHION_DOMAIN/IMAGE_GUIDELINES.md)).
- Full attribute detail: fabric, work type, includes (kameez/dupatta/trouser), care ([PRODUCT_ATTRIBUTE_SYSTEM.md](../FASHION_DOMAIN/PRODUCT_ATTRIBUTE_SYSTEM.md)).
- Bank-transfer payment with proof upload; a human confirms her order.

**Success looks like:** Farah's average order value is 3× Ayesha's; she becomes a repeat high-value customer.

---

## 4. Bilal — the store admin

| | |
|---|---|
| Age / location | 31, Lahore (the store's operator, possibly the owner's sibling) |
| Occupation | Runs store operations solo, part-time initially |
| Device | Laptop for admin work, phone for quick checks |
| Technical skill | Comfortable with Excel and Instagram; not technical |

**Goals**
- List new stock the day it arrives (10–20 products at a time, mixed stitched and unstitched).
- Process the day's orders in one sitting: confirm, pack, dispatch, mark shipped.
- Never oversell.

**Frustrations**
- Complex admin panels with 40 fields per product.
- Not knowing what needs attention today.
- Stock spread between the physical rack and the website going out of sync.

**What he needs from Poshak**
- Product form with smart defaults: category pre-fills the size chart and attribute set; unstitched categories switch the form to fabric-contents mode; only override what differs.
- A dashboard that is a to-do list: orders to confirm, orders to ship, low stock ([PRD.md §5.4](PRD.md)).
- One-click status advancement with automatic customer emails.
- Stock adjustment with a reason field so discrepancies are auditable.

**Success looks like:** Bilal runs daily operations in under 1 hour/day and trusts the numbers.

---

## Anti-persona
**The wholesale/B2B buyer** — bulk pricing, trade accounts, and quotation flows are explicitly out of scope. If such requests arrive, they're handled off-platform.
