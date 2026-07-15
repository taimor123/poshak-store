# User Flows — Poshak

Screen-level flows for every major journey. Detailed state machines live in the ecommerce docs; this document is the map. Personas referenced from [USER_PERSONAS.md](USER_PERSONAS.md).

## Flow index
| # | Flow | Persona | Entry point |
|---|---|---|---|
| F1 | Browse → Purchase (guest, COD) | Ayesha | Home / category / search / social link |
| F2 | Browse → Purchase (registered, online payment) | Farah | Home, wishlist |
| F3 | Unstitched purchase | Sana | Unstitched category / seasonal collection |
| F4 | Account creation & login | All | Header, checkout prompt |
| F5 | Order tracking & cancellation | All | Order email link, account |
| F6 | Return request | Ayesha | Order detail |
| F7 | Admin: list a product | Bilal | Admin panel |
| F8 | Admin: fulfil an order | Bilal | Admin dashboard |

---

## F1 — Browse → Purchase (guest, COD) — the golden path

```
Home
 └─ Category page (e.g. Ready to Wear > Kurtis)
     ├─ apply filters (size M, under 5,000 PKR)
     └─ Product card tap
         └─ PDP
             ├─ swipe gallery, open size chart, read fit note
             ├─ select size M  → variant stock check (client display, server truth)
             └─ [Add to Cart] → mini-cart drawer opens
                 ├─ [Continue shopping] → back to category
                 └─ [Checkout]
                     └─ Checkout (single page, 3 sections; see CHECKOUT_FLOW.md)
                         1. Contact: phone (required), email (required for receipt)
                         2. Shipping: address form, city dropdown → shipping fee shown
                         3. Payment: COD selected by default
                     └─ [Place Order] → server re-validates stock, creates order
                         └─ Order Confirmation page (order #, summary, "create account?" nudge)
```

**Edge branches**
- Size out of stock on PDP → size chip disabled with "Notify me" link.
- Stock lost between add-to-cart and place-order → checkout error banner names the item, cart updated, user re-confirms (see [CHECKOUT_FLOW.md §Place Order](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)).
- Guest abandons at checkout → cart persists in localStorage 30 days.

## F2 — Registered purchase with online payment
Same as F1 through cart, then:
```
Checkout (logged in: contact + default address pre-filled)
 └─ Payment: selects Card/Wallet
     └─ [Place Order] → order created as PENDING_PAYMENT → redirect to gateway
         ├─ success → gateway webhook confirms → order PENDING → confirmation page
         ├─ failure/cancel → back to checkout, order stays PENDING_PAYMENT 60 min, retry allowed
         └─ timeout → order auto-cancelled, stock released (PAYMENT_FLOW.md)
```

## F3 — Unstitched purchase (Sana)
```
Home seasonal banner ("Lawn '26") or Unstitched category
 └─ Category page: cards show fabric + pieces badge ("3-Pc · Lawn")
     └─ PDP (unstitched)
         ├─ NO size selector — fabric contents table instead:
         │    Shirt: 3m lawn (embroidered front) · Dupatta: 2.5m chiffon · Trouser: 2.5m cambric
         ├─ quantity stepper (whole packets only)
         └─ [Add to Cart] → same cart/checkout path as F1
```
The unstitched/stitched split is a product-type flag, not a separate flow after the PDP — cart, checkout, and orders treat both identically ([SIZE_SYSTEM.md §Unstitched](../FASHION_DOMAIN/SIZE_SYSTEM.md)).

## F4 — Account creation & login
- Entry: header icon, checkout "save your details" nudge.
- Methods: email+password (verify email async, non-blocking), Google OAuth.
- Password reset: email link, 30-minute token.
- On login: guest cart merges into account cart — union of items, guest quantities win on conflict ([CART_FLOW.md](../ECOMMERCE_CORE/CART_FLOW.md)).

## F5 — Order tracking & cancellation
```
Email "order shipped" → tracking link → Order detail page (public token URL for guests)
Account → Orders → Order detail
 ├─ status timeline (placed → confirmed → shipped → delivered)
 ├─ [Cancel order] visible only in PENDING/CONFIRMED → reason dropdown → cancelled + email
 └─ [Request return] visible ≤ 7 days after DELIVERED → F6
```

## F6 — Return request
```
Order detail → [Request return] → select items + reason (+ photos if damaged/wrong item)
 └─ submit → RETURN_REQUESTED → admin approves/rejects with note
     ├─ approved → instructions email (courier drop-off) → item received → QC → refund (original method or bank details form for COD)
     └─ rejected → email with reason
```

## F7 — Admin: list a product (Bilal)
```
Admin → Products → [New Product]
 1. Basics: name, category (→ pre-fills attribute set + size chart, or switches to
    unstitched mode), description, price, compare-at
 2. Stitched: variants — tick sizes that exist (XS–XL / Free Size), per-size stock;
    optional color dimension
    Unstitched: fabric contents rows (piece, fabric, yardage, detail) + packet stock
 3. Size chart (stitched only): category chart shown inline → edit any cell to create
    a product-level override
 4. Attributes: fabric, work, occasion, pieces, care (from category's attribute set)
 5. Images: drag-drop ≥ 3 (validated per IMAGE_GUIDELINES.md), reorder, pick cover
 └─ [Save as draft] or [Publish]
```

## F8 — Admin: fulfil an order
```
Dashboard → "5 orders need confirmation" → order queue (status tabs)
 └─ Order detail: items, address, payment state
     ├─ COD: [Confirm] → CONFIRMED (customer emailed)
     ├─ Bank transfer: view uploaded proof → [Mark paid & confirm] or [Reject payment]
     └─ [Mark packed] → [Mark shipped] (courier + tracking # required) → auto email
         └─ [Mark delivered] (or via daily courier reconciliation)
```

## Cross-flow rules
- Every dead end offers a way forward (empty cart → "bestsellers", failed payment → retry or switch to COD).
- Back button never loses form state in checkout.
- All customer-visible state changes trigger the matching email in [ORDER_LIFECYCLE.md §Notifications](../ECOMMERCE_CORE/ORDER_LIFECYCLE.md).
