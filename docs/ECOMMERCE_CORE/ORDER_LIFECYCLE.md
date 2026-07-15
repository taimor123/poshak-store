# Order Lifecycle — Poshak

The single source of truth for order states, legal transitions, side effects, and notifications. The `Order.status` enum in [DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md) must match this document exactly.

## States

| Status | Meaning | Terminal? |
|---|---|---|
| `PENDING_PAYMENT` | Created; awaiting online payment or bank-transfer proof | No |
| `PENDING` | Placed (COD) or paid; awaiting admin confirmation | No |
| `CONFIRMED` | Admin accepted; stock committed; picking begins | No |
| `PACKED` | Physically packed, awaiting courier pickup | No |
| `SHIPPED` | Handed to courier; tracking number recorded | No |
| `DELIVERED` | Courier confirmed delivery | No (returns window) |
| `COMPLETED` | Return window (7 days) elapsed without return | Yes |
| `CANCELLED` | Cancelled before shipment (customer or admin) | Yes |
| `RETURN_REQUESTED` | Customer requested return post-delivery | No |
| `RETURNED` | Return received, QC passed, refund settled | Yes |
| `REFUNDED` | Fully refunded without physical return (e.g. lost parcel) | Yes |

Payment state is tracked separately on the Payment record ([PAYMENT_FLOW.md](PAYMENT_FLOW.md)); order status never encodes partial payment detail.

## State machine

```
                       ┌────────────────── payment timeout (60 min) ─────────────┐
                       │                                                         ▼
 place (online pay) ─► PENDING_PAYMENT ── payment confirmed ──► PENDING      CANCELLED
                                                                  ▲  │            ▲
 place (COD) ────────────────────────────────────────────────────┘  │            │
                                                                     ▼            │
                                                  admin confirm ► CONFIRMED ──────┤ cancel (customer/admin)
                                                                     │            │
                                                                     ▼            │
                                                                  PACKED ─────────┘ cancel (admin only)
                                                                     │
                                                   ship + tracking # ▼
                                                                  SHIPPED ──► delivery failed ×3 → RETURNED-to-sender (admin: CANCELLED+restock or reship)
                                                                     │
                                                                     ▼
                                                                 DELIVERED ── 7 days elapse ──► COMPLETED
                                                                     │
                                                                     ▼
                                                             RETURN_REQUESTED ── admin reject ──► COMPLETED
                                                                     │
                                                       item received + QC + refund
                                                                     ▼
                                                                 RETURNED
```

## Transition table

| From → To | Actor | Guard | Side effects |
|---|---|---|---|
| (none) → PENDING_PAYMENT | System | Online/bank-transfer method chosen; stock reserved | Stock **reserved** (not decremented); payment intent created |
| (none) → PENDING | System | COD; stock available | Stock **decremented**; emails: customer *order placed*, admin *new order* |
| PENDING_PAYMENT → PENDING | System (webhook) / Admin (bank proof) | Payment verified | Reservation converted to decrement; email *payment received / order placed* |
| PENDING_PAYMENT → CANCELLED | System | 60 min without payment | Reservation released; no email (silent expiry) unless bank-transfer pending → email nudge at 30 min first |
| PENDING → CONFIRMED | Admin | — | Email *order confirmed*; appears in pick list |
| PENDING → CANCELLED | Customer or Admin | — | Restock; refund if prepaid; email *cancelled* |
| CONFIRMED → PACKED | Admin | — | Packing slip printable |
| CONFIRMED → CANCELLED | Customer or Admin | — | Restock; refund if prepaid; email |
| PACKED → SHIPPED | Admin | Tracking # + courier required | Email *shipped* with tracking link |
| PACKED → CANCELLED | Admin only | — | Restock; refund if prepaid |
| SHIPPED → DELIVERED | Admin (courier reconciliation) | — | Email *delivered*; COD payment marked collected; return-window timer starts |
| DELIVERED → COMPLETED | System (cron) | 7 days, no open return | COD remittance reconciled |
| DELIVERED → RETURN_REQUESTED | Customer | ≤ 7 days; item return-eligible | Admin notified |
| RETURN_REQUESTED → RETURNED | Admin | Item received + QC pass | Restock (if sellable); refund issued; email *refund issued* |
| RETURN_REQUESTED → COMPLETED | Admin | Reject with reason | Email *return declined* with reason |
| SHIPPED → REFUNDED | Admin | Parcel lost/claim settled | Refund; no restock |

**Any transition not in this table is rejected server-side**, including by admins. Every applied transition writes an `OrderEvent` row (order id, from, to, actor, note, timestamp) — this powers the customer-facing timeline and the admin audit log.

## Cancellation rules
- Customer self-serve cancel: only `PENDING` / `CONFIRMED`, via order page, reason required (dropdown: changed mind, ordered wrong size, found better price, delivery too slow, other).
- Admin cancel: any pre-shipment state, free-text reason required.
- Prepaid cancellations trigger automatic refund initiation ([PAYMENT_FLOW.md §Refunds](PAYMENT_FLOW.md)); COD cancellations only restock.

## Returns policy (encoded, not just prose)
- Window: 7 calendar days from `DELIVERED` timestamp.
- Eligibility per line item: `product.isFinalSale == false`.
- Reasons: wrong size, damaged/defective (photos required), wrong item shipped (photos required), not as described.
- Refund amount: item price; original shipping non-refundable except *wrong item* / *damaged*, where full order refund + return courier cost applies.
- COD refunds: customer supplies bank/wallet details in the return form; settled by manual transfer, recorded on the Payment record.

## Amounts snapshot
An order snapshots at placement: unit prices, product name/size/color per line, shipping fee, discounts, total. Later catalog price changes never affect placed orders. All amounts integer paisa ([DATABASE_SCHEMA.md](../DATABASE/DATABASE_SCHEMA.md)).

## Notifications matrix

| Event | Customer email | Admin notification |
|---|---|---|
| Placed (PENDING) | ✅ order summary + track link | ✅ dashboard + email |
| Payment received | ✅ receipt | ✅ |
| Confirmed | ✅ | — |
| Shipped | ✅ tracking # | — |
| Delivered | ✅ + return-policy reminder | — |
| Cancelled | ✅ + refund note if prepaid | ✅ if customer-initiated |
| Return decision | ✅ | — |
| Refund issued | ✅ | — |

## Edge cases
- **Courier returns parcel (COD refused):** admin marks delivery failed; after 3 attempts order → CANCELLED with restock; customer phone flagged for COD-risk review on future orders (P2).
- **Partial return:** supported at line-item level; order stays RETURNED only when all requested lines settle; otherwise remains COMPLETED with line-level return records.
- **Order edit:** not supported. Admin cancels and re-creates; the events log links the two.
