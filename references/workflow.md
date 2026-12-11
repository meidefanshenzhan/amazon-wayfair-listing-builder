# Shared Workflow and Output Schemas — v3

Use this workflow as an operational pipeline. Do not jump directly from raw keyword files to copy. Every full build passes through Research → Truth → Routing → Copy → A+/Media → Backend → Audit → Post-launch.

## Stage 0 — Resolve scope and sources

Record platform, marketplace, language, category/product type, brand, SKU/ASIN, variation structure, requested outputs, current Listing state, and available files.

Classify every input into one evidence layer:

| Layer | Typical inputs | Authority | Purpose |
|---|---|---|---|
| Product Truth | specs, manuals, drawings, inspection reports, packaging, verified product facts, product images | highest for claims | determines what may be said |
| Search Demand | ABA/search volume, relevance, intent, traffic tiers, competitor ranks, root analysis | primary for keyword decisions | determines how shoppers search |
| Shopping Intent | Alexa/Rufus questions, VOC, reviews, buyer questions | primary for concern coverage | determines what shoppers need answered |
| Supplemental Semantic Assets | plugin/AI roots and suggested phrases | low / reference only | inspiration and gap discovery |

Never allow a lower-authority layer to override a higher-authority layer. Product images may verify visible structure/color/components, but do not infer hidden material, performance, certification or exact measurements from appearance alone.

**STOP GATE 0:** Do not draft if the focal SKU/variation is ambiguous or if supplied sources materially conflict without being surfaced.

## Stage 1 — Build the Product Truth Sheet

Create a normalized fact ledger before writing copy.

| Fact / attribute | Value | Variation scope | Source | Evidence class | Confidence | Customer-facing? | Backend? | Conflict / action |
|---|---|---|---|---|---|---|---|---|

Evidence classes:
- `verified_document`: manual, drawing, inspection/BOM, authenticated record.
- `user_confirmed`: explicit user confirmation.
- `image_observed`: directly visible in supplied images.
- `inferred`: plausible but not proven; never publish as fact without qualification/approval.
- `missing`: unknown.

Normalize at minimum when relevant: dimensions, item weight vs package weight, materials, finish, structure/counts, included components, capacity, load, mobility, safety hardware, assembly, care, power/battery, package count/dimensions/weights, colors/variations, compliance/certification, warranty.

Distinguish carefully:
- item dimensions vs package dimensions;
- item weight vs shipping/package weight;
- number of shelf boards vs number of compartments;
- drawers vs removable bins/boxes;
- item count vs number of shipping packages;
- visible safety design vs tested/certified safety claim.

**STOP GATE 1:** Any fact likely to appear repeatedly (dimensions, capacity, load, component counts, material) must have one canonical value or be explicitly held before drafting.

## Stage 2 — Build the Keyword Decision Matrix

Filter category-wide research to the focal SKU. Search Demand remains the primary keyword authority.

| Keyword | Relevance | Volume/tier | Intent | Root precision | Semantic role | Competitor organic evidence | Product applicability | Search-language class | Evidence state | Decision | Target field | Coverage | Rationale |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Recommended values:
- Relevance: `high`, `medium`, `low`, `irrelevant`.
- Decision: `use`, `qualified_use`, `backend_only`, `semantic_only`, `evidence_pending`, `brand_isolate`, `reject`.
- Coverage: `exact`, `close_variant`, `semantic_root`, `backend`, `uncovered`, `not_applicable`.
- Search-language class: `search_demand`, `semantic_product_language`, `both`.

### Search Demand vs semantic/product language

Do not treat every useful product phrase as a search keyword.
- `search_demand`: supported by the researched search dataset.
- `semantic_product_language`: natural, accurate language that helps explain the product even if search demand is weak/unknown.
- `both`: supported search language that also naturally describes the product.

A phrase with little/no search evidence may still deserve frontend use when it accurately communicates a meaningful differentiator. Do not mislabel it as a high-priority keyword.

Do not use a rigid tier-to-field formula. Route by factual fit → relevance → demand/intent → competitive evidence → precision → existing coverage → natural target-language expression.

**STOP GATE 2:** Remove competitor brands/ASINs, non-applicable product types/features, and unsupported claims before routing.

## Stage 3 — Build the Buyer Concern Map

Keep raw Shopping Intent evidence, then cluster near-duplicate questions into concerns. Question frequency is not search volume.

| Priority | Concern cluster | Raw questions | Frequency signal | Source | Purchase stage | Product-answerable? | Answer status | Verified answer | Best field | Evidence needed | Publish status |
|---|---|---|---:|---|---|---|---|---|---|---|---|

Separate:
- product-answerable concerns: size/fit, capacity, structure, material, assembly, cleaning, safety, stability/load, mobility, compatibility, etc.;
- platform/service/social-proof concerns: price, returns, delivery promise, review summaries, promotions. Do not force these into product copy unless the platform field legitimately owns them.

Answer statuses: `answerable`, `evidence_pending`, `irrelevant`.
Publish statuses: `publish`, `hold`.

**STOP GATE 3:** A frequent concern never creates evidence. Hold any answer that Product Truth cannot support.

## Stage 4 — Claim Gate

Every meaningful claim passes through an evidence gate before copy generation.

| Claim / opportunity | Evidence | Status | Allowed wording now | Prohibited expansion | Evidence needed | Fields allowed | Priority |
|---|---|---|---|---|---|---|---|

Statuses: `verified`, `observed`, `user_confirmed`, `evidence_pending`, `prohibited`.

Apply bounded wording. Example pattern: a verified soft-close mechanism may support “closes slowly/quietly” and, when appropriate, “reduces the risk of pinched fingers”; it does not support an absolute “cannot pinch fingers.” Certifications, patents, chemical/safety claims and tested performance require their own evidence.

**STOP GATE 4:** Unsupported/high-risk claims must be removed or held before customer-facing copy.

## Stage 5 — Decide product positioning before writing the title

Create a one-line `SERP positioning decision` answering: what must a shopper understand from the search result to know this product is relevant and differentiated?

Possible leading differentiators include size, material, capacity, set quantity, form factor or signature feature. Use category/competitor conventions only as context; never copy a competitor formula mechanically.

Then define field jobs before drafting:
- Title: product identity + strongest relevant search language + supported differentiator(s).
- Item Highlight (when exposed): complementary decision-useful information, not a duplicate title.
- Bullets: one buyer job/concern per bullet.
- Description: deepen role, structure, scenarios, specifications and boundaries.
- Search Terms: complementary discoverability; avoid wasteful duplication, competitor brands and unsupported terms.
- QA/A+: answer high-value buyer concerns naturally.
- ALT: describe the actual asset accurately; semantic coverage is secondary.

## Stage 6 — Generate copy sequentially and maintain a coverage ledger

Generate in this order for Amazon unless the live product type differs:

**Title → Item Highlight → Bullets → Description → Search Terms → QA → A+/ALT → image information architecture.**

After each field, update:
- keywords newly covered and coverage state;
- buyer concerns answered;
- product facts/claims consumed;
- remaining gaps.

Do not optimize each field independently. Later fields should fill useful gaps rather than mechanically repeat earlier language.

For Search Terms, optimize complementarity rather than phrase-density scores. Treat third-party coverage percentages as diagnostics, not objectives.

## Stage 7 — A+, QA, ALT and image information architecture

### QA
QA is not a bullet rewrite. Build it from the Buyer Concern Map and buyer journey. Prefer questions that resolve purchase uncertainty. Do not manufacture questions solely to repeat keywords.

### A+
Each module should have a job, buyer question, message, proof, image concept, mobile-crop consideration and dependency. A+ may deepen information that is too dense for bullets.

### ALT
Finalize ALT only after the actual image/module is known. ALT must accurately describe visible content; never claim a feature absent from the image. Use natural relevant entities where appropriate, but do not keyword-stuff.

### Image sequence
Design a narrative rather than a gallery: recognition/scale → core structure/capacity → signature differentiation → use cases → proof/details → objection handling/outcome. Remove redundant lifestyle images when another asset adds more decision information.

## Stage 8 — Backend Attribute Mapping

For Amazon full builds, create a backend recommendation table when a template/export is supplied.

| Backend field | Recommended value | Variation scope | Evidence | Required? | Confidence | Leave blank if | Notes |
|---|---|---|---|---|---|---|---|

Rules:
- Use Product Truth, not keyword demand, to populate structured attributes.
- Do not fill every available slot merely because it exists.
- Prefer blank over guessed material/finish/thickness/shape/technical attributes.
- Distinguish offer fields from product attributes and supplemental condition fields.
- Validate parent/child relationships and variation theme separately.
- Treat fulfillment, inventory, handling time, shipping template, price/reference price, EPR, battery/hazmat and launch/release dates as operational fields requiring current seller decisions, not copy defaults.

## Stage 9 — Cross-asset consistency audit

Create a canonical numeric/structure ledger and compare all customer-facing and backend assets.

Audit at minimum:
- dimensions and units;
- item/package weights;
- capacities/load limits;
- shelf/compartment/drawer/bin/box counts;
- included component quantities;
- package count;
- material/finish;
- color/variation names;
- safety/assembly statements;
- Title, Item Highlight, bullets, description, QA, ALT, image text and backend attributes.

Classify conflicts as `P0 factual conflict`, `P1 clarification`, or `P2 style`.

**STOP GATE 9:** Do not mark ready while a repeated numeric/structural fact conflicts across assets.

## Stage 10 — Pre-upload audit

Check the selected platform reference plus live template/category requirements. For Amazon, include when relevant:
- parent/child relationship and variation theme;
- SKU/ASIN/GTIN identifiers;
- title/highlight/bullets/description/Search Terms limits;
- colors and variation-specific assets;
- price/reference price/UVP decisions;
- inventory and FBM/FBA fulfillment settings;
- handling time/shipping template;
- images and swatches;
- package/item measurements;
- EPR, battery/hazmat and compliance fields;
- launch/release dates;
- backend attribute completeness and evidence;
- cross-field truth consistency.

Separate `P0 blockers`, `P1 should-fix`, `P2 optional`, and `human/platform verification`.

## Stage 11 — Post-launch feedback loop

A Listing build is not finished at upload. When post-launch data is available, compare assumptions with reality without retroactively inventing causality.

Track as applicable:
- upload/variation success and suppressed fields;
- review/ratings variation behavior;
- frontend category and attribute rendering;
- indexing/search-term coverage and organic rank trends;
- actual shopping-assistant questions/answers;
- CTR/CVR and sales trend;
- advertising search terms and conversion evidence;
- returns/VOC/new buyer objections.

Update the Keyword Decision Matrix, Buyer Concern Map and Product Truth conflicts. Distinguish observed correlation from proven causal effect.

## Full-build deliverables

A v3 full build should produce:
1. `input_summary.md`
2. `product_truth.md`
3. `keyword_decision_matrix.md`
4. `buyer_concern_map.md`
5. `claim_gate.md`
6. `listing_package.md`
7. `media_plan.md`
8. `backend_attributes.md` (when applicable)
9. `execution_changes.md`
10. `listing_output.json`
11. `audit_report.md`
12. `post_launch_plan.md`

For a module build, produce only the relevant subset but still respect upstream Stop Gates.
