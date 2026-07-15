# Product Description Guidelines — Poshak

Descriptions convert doubt into confidence. Structured attributes carry the facts ([PRODUCT_ATTRIBUTE_SYSTEM.md](PRODUCT_ATTRIBUTE_SYSTEM.md)); the description carries what a shop assistant would *say*. Voice rules: [BRAND_GUIDELINES.md §Voice](../DESIGN_SYSTEM/BRAND_GUIDELINES.md).

## Structure (every description, 60–120 words)

1. **Opening line — the feel** (1 sentence): what wearing/owning it is like. "Featherlight Swiss lawn with a hand-blocked feel, made for long summer days."
2. **Detail sentence(s)**: the craft specifics photos can't fully carry — embroidery placement, print technique, finish. "Schiffli-embroidered front panel with a plain back; sleeves finished with lace edging."
3. **Practical paragraph**: styling/occasion suggestion + honest wearing notes (sheer? heavy? stiff organza?). "Sheer dupatta — pair with the included inner or your own camisole."
4. **For unstitched**: what the tailor should know beyond the contents table ("shirt front is a fixed embroidered panel — cut carefully").

## Rules

| Rule | Why |
|---|---|
| Never repeat attribute facts as prose filler ("This is a 3-piece lawn suit in blue") | The attributes block already says it; wasted words |
| Honesty over hype: state sheerness, weight, stiffness, "colors slightly deeper in person" | Returns & disputes prevention ([DISPUTE_MANAGEMENT.md](../BUSINESS/DISPUTE_MANAGEMENT.md)) |
| No superlative stacking ("stunning gorgeous premium luxury") | Brand voice; one considered adjective beats four empty ones |
| English, with natural Urdu garment terms (kameez, dupatta, gota, chikankari) unitalicized | It's the customer's vocabulary, not foreign seasoning |
| No size/fit claims in prose | Fit lives in the chart + fit note ([SIZE_SYSTEM.md](SIZE_SYSTEM.md)) — prose fit claims drift out of sync |
| No care instructions in prose | `care` attribute owns it ([FABRIC_SYSTEM.md](FABRIC_SYSTEM.md)) |
| Plain text / minimal markdown (bold, lists) — no HTML, no emoji | Sanitized rendering ([FRONTEND_SECURITY.md](../FRONTEND/FRONTEND_SECURITY.md)); consistent typography |
| Unique per product — no copy-paste across colorway siblings beyond the shared design sentence | SEO duplicate-content + genuine differentiation ([PRODUCT_SEO.md](../SEO/PRODUCT_SEO.md)) |

## Naming convention (product titles)
`{Name} — {Work/Print} {Fabric} {Type}`: "Gulnar — Embroidered Lawn 3-Piece", "Mahek — Chikankari Cotton Kurti". Name = feminine Urdu given name (the store's naming signature, memorable + searchable); ≤ 60 chars; no ALL CAPS; no SKU/season codes in titles.

## Template (admin form placeholder)
> *[Feel — one sentence.] [Craft detail — 1–2 sentences.] [Styling & honest notes — 1–2 sentences.] [Unstitched: tailor note.]*

Publish gate checks length ≥ 40 chars ([PRODUCT_LIFECYCLE.md §Gate](../ECOMMERCE_CORE/PRODUCT_LIFECYCLE.md)); the quality above is editorial discipline, spot-checked in weekly listing reviews.
