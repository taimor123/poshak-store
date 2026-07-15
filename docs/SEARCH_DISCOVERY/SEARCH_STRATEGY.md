# Search Strategy — Poshak

Search is Postgres-native at launch — the catalog is < 200 SKUs; an external search engine would be complexity without benefit. The seams exist to swap later (Typesense/Meilisearch at 5k+ SKUs or when typo-tolerance demand is proven).

## Architecture
- `Product.searchText` **tsvector column**, trigger-maintained from: name (weight A), category name + attribute values incl. fabric/color/occasion labels (weight B), description (weight C).
- Query: `websearch_to_tsquery('simple', q)` + prefix matching on the last term (`:*`) for search-as-you-type friendliness; ranked by `ts_rank` × availability boost (in-stock first) × recency tiebreak.
- All through `catalog.service.searchProducts(q, filters, sort, cursor)` — one implementation behind the seam ([SEARCH_ENGINE choice isolated per [BACKEND_ARCHITECTURE.md §Layering](../BACKEND/BACKEND_ARCHITECTURE.md)]).

## The vocabulary problem (this audience's actual queries)
Urdu-English shopping vocabulary needs a **synonym layer** (config table, admin-editable):

| Query term | Expands to |
|---|---|
| shadi / wedding dress | occasion:Wedding |
| mehndi dress | occasion:Wedding + color-boost Mehndi Green |
| eid dress | occasion:Eid |
| suit / 3 piece / teen piece | pieces:3-Piece |
| kurta / kurti | category Kurtis |
| kapra / fabric | Unstitched branch |
| lawn ka suit | fabric:Lawn + Unstitched |

Expansion happens at query-build: matched synonym terms become filters/boosts; remaining words go to tsquery. The synonym table grows from the zero-result log (below).

## Behavior rules
1. Search page = category grid + full filter set, `?q=` preserved alongside facets ([FILTER_SYSTEM.md](FILTER_SYSTEM.md)).
2. Zero results: never dead-end — show "check spelling" + top categories + bestsellers ([EMPTY_LOADING_ERROR_STATES.md](../UX_UI/EMPTY_LOADING_ERROR_STATES.md)).
3. **Zero-result queries are logged** (query, count, date — no PII) — the highest-signal merchandising/synonym feed we have. Weekly review.
4. Header search: expands on tap (mobile), submits on enter; recent searches (local, 5, clearable); query suggestions are P2.
5. Sold-out products rank last, never hidden (the design may be findable → notify-me capture).
6. Min query length 2; queries sanitized/length-capped like any input ([VALIDATION_RULES.md](../BACKEND/VALIDATION_RULES.md)).

## Explicitly deferred
Typo tolerance (P2 — trigram similarity fallback when tsquery yields zero), personalized ranking, semantic/vector search, search analytics dashboards beyond the zero-result log. Each waits for volume that justifies it ([FUTURE_ROADMAP.md](../PRODUCT/FUTURE_ROADMAP.md)).
