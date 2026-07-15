# Role–Permission Matrix — Poshak

The authoritative grid. Enforcement pattern: [AUTHORIZATION.md](AUTHORIZATION.md). Legend: ✅ allowed · 🔑 allowed with constraint (noted) · ❌ denied.

## Roles: **Guest** (anonymous) · **Customer** (authenticated) · **Admin**

### Catalog & discovery
| Action | Guest | Customer | Admin |
|---|---|---|---|
| Browse/search published products | ✅ | ✅ | ✅ |
| View draft/archived products | ❌ | ❌ | ✅ |
| Create/edit/publish/archive products | ❌ | ❌ | ✅ 🔑 publish gate ([PRODUCT_LIFECYCLE.md](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)) |
| Manage categories/attributes/size charts | ❌ | ❌ | ✅ 🔑 guardrails ([CATEGORY_TAXONOMY.md](../FASHION_DOMAIN/CATEGORY_TAXONOMY.md)) |

### Cart & checkout
| Action | Guest | Customer | Admin |
|---|---|---|---|
| Add/update/remove own cart lines | ✅ (anon cookie) | ✅ | ✅ |
| Place order (COD) | ✅ | ✅ | ✅ |
| Back-in-stock subscribe | ✅ (email) | ✅ | ✅ |

### Orders
| Action | Guest | Customer | Admin |
|---|---|---|---|
| View order | 🔑 own, via HMAC token | 🔑 own | ✅ any |
| Cancel order | 🔑 own+token, PENDING/CONFIRMED only | 🔑 own, same statuses | ✅ any pre-shipment, reason required |
| Request return | 🔑 own+token, window+eligibility | 🔑 own, same | ✅ on behalf |
| Transition status (confirm/pack/ship/deliver) | ❌ | ❌ | ✅ 🔑 legal transitions only |
| Edit order snapshot/amounts | ❌ | ❌ | ❌ (nobody — invariant) |
| Record refund | ❌ | ❌ | ✅ 🔑 attributed + referenced |

### Inventory
| Action | Guest | Customer | Admin |
|---|---|---|---|
| See stock states (in stock / only-N-left) | ✅ | ✅ | ✅ |
| See exact counts, ledger | ❌ | ❌ | ✅ |
| Adjust stock | ❌ | ❌ | ✅ 🔑 reason mandatory, ledger row always |
| Delete/edit ledger rows | ❌ | ❌ | ❌ (append-only) |

### Account
| Action | Guest | Customer | Admin |
|---|---|---|---|
| Register / login | ✅ | — | — |
| Manage own profile/addresses | ❌ | ✅ | ✅ own |
| View any customer's profile/orders | ❌ | ❌ | ✅ (support; access is logged) |
| Grant admin role | ❌ | ❌ | ✅ 🔑 existing admin only, logged |
| Delete/anonymize account | ❌ | ✅ own (request) | ✅ 🔑 executes anonymization ([DATA_PRIVACY.md](../SECURITY/DATA_PRIVACY.md)) |

### Platform
| Action | Guest | Customer | Admin |
|---|---|---|---|
| StoreConfig (thresholds, zones, banners) | ❌ | ❌ | ✅ |
| View dashboard/metrics | ❌ | ❌ | ✅ |
| Cron endpoints | 🔑 secret header only | — | — |
| Payment webhook | 🔑 valid signature only | — | — |

## Maintenance rule
A new action ships **with its row here** in the same PR — deny-by-default until then ([AUTHORIZATION.md §Rules](AUTHORIZATION.md)). If a future staff sub-role (e.g. PACKER) arrives, this file splits the Admin column first, then code follows.
