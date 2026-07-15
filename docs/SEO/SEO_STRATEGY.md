# SEO Strategy — Poshak

Organic search is the compounding channel that makes the store less ad-dependent over time. Ads win month 1; SEO wins month 6+ ([BUSINESS_MODEL.md §Growth](../BUSINESS/BUSINESS_MODEL.md)).

## Query landscape (what Pakistani dress shoppers actually search)

| Intent tier | Examples | Landing surface |
|---|---|---|
| Category-commercial | "unstitched lawn suits online", "ready to wear kurtis pakistan", "ladies 3 piece suit price" | Category pages + whitelisted facet URLs |
| Seasonal | "lawn collection 2026", "eid dresses for women" | Collections ([OCCASION_SYSTEM.md §Calendar](../FASHION_DOMAIN/OCCASION_SYSTEM.md)) |
| Product-specific | brand/design names (grows with the brand) | PDPs |
| Informational | "lawn vs cambric", "kameez size chart", "how to measure kameez length" | Guide content ([CONTENT_STRATEGY.md](CONTENT_STRATEGY.md)) |
| Branded | "poshak pk", "poshak lawn" | Home + brand SERP hygiene |

Priority order: category-commercial first (highest intent × achievable), seasonal second (timed pushes), informational third (compounding moat). English-dominant with Roman-Urdu variants ("kapray", "shadi dress") folded into content naturally and the on-site synonym layer ([SEARCH_STRATEGY.md](../SEARCH_DISCOVERY/SEARCH_STRATEGY.md)).

## Pillars & where they're specced
1. **Technical health** — crawlability, speed, canonical discipline → [TECHNICAL_SEO.md](TECHNICAL_SEO.md).
2. **Catalog SEO** — titles/descriptions/schema per product & category → [PRODUCT_SEO.md](PRODUCT_SEO.md), [STRUCTURED_DATA.md](STRUCTURED_DATA.md).
3. **URL discipline** → [URL_STRATEGY.md](URL_STRATEGY.md).
4. **Content moat** → [CONTENT_STRATEGY.md](CONTENT_STRATEGY.md).
5. **Authority** — earned mentions (fashion bloggers, lawn-season roundups), consistent NAP on Google Business Profile, social profiles linking home. No link buying, no PBNs — a penalty would out-cost every shortcut.

## Realism & phasing
- Launch (with the site): technical baseline + catalog SEO ship as code — P1 in [FEATURE_SPECIFICATION.md §9](../PRODUCT/FEATURE_SPECIFICATION.md).
- Months 1–3: Search Console verified, sitemap submitted, zero-result/GSC query mining feeds category copy.
- Months 3–6: guide content cadence (2/month), first seasonal collection push (Eid or winter).
- KPI set: indexed pages ≥ 95% of intended, category pages ranking top-20 for 5 target terms by month 6, organic ≥ 15% of sessions by month 6, branded SERP owned (all top-5 results ours/our profiles).

## Governance
SEO is a release concern: PRs touching routes/metadata run the checklist in [TECHNICAL_SEO.md §Checklist](TECHNICAL_SEO.md); rankings reviewed monthly; no tactic that trades user trust for crawlers (doorway pages, hidden text, fake reviews) — brand law extends to SERPs.
