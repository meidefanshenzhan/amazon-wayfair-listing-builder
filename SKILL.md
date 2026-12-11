---
name: amazon-wayfair-listing-builder
description: Use when building, rewriting, localizing, or auditing Amazon or Wayfair product listings from verified product facts, keyword research, competitor findings, reviews/VOC, shopping-assistant questions, images, manuals, or upload templates. v3 adds Product Truth, keyword routing, claim gates, media/backend mapping, consistency audits and post-launch feedback.
---

# Amazon and Wayfair Listing Builder v3

Build platform-native product content from evidence, not adjectives. v3 is an operational pipeline: **Research → Truth → Routing → Copy → A+/Media → Backend → Audit → Post-launch**.

## Choose the platform first

Identify `platform`, marketplace, language, category/product type and variation structure before drafting.

- Amazon: read [references/platform-amazon.md](references/platform-amazon.md).
- Wayfair: read [references/platform-wayfair.md](references/platform-wayfair.md).
- Always read [references/workflow.md](references/workflow.md).
- Read [references/compliance-and-quality.md](references/compliance-and-quality.md) before final delivery.
- Read [references/data-and-tools.md](references/data-and-tools.md) when raw files/IDs/pages must fill minimum inputs.

Do not force one marketplace's fields or rules onto another.

## Non-negotiable v3 rules

1. **Do not draft before Product Truth.** Normalize canonical dimensions, weights, materials, structure/counts, components, capacity/load, safety, assembly, care, packaging and variation facts first.
2. **Images are evidence for visible facts only.** They can verify visible structure/components/color; they cannot prove hidden material, exact dimensions, certifications or tested performance.
3. **Search Demand and semantic product language are different.** A natural descriptive phrase may be useful without being a high-demand keyword. Label it correctly.
4. **Shopping Intent becomes a Buyer Concern Map.** Cluster Alexa/Rufus/VOC/review questions; separate product-answerable concerns from price/returns/reviews/service questions.
5. **Every meaningful claim passes a Claim Gate.** Evidence determines allowed wording and prohibited expansion.
6. **Generate sequentially.** For Amazon default: Title → Item Highlight → Bullets → Description → Search Terms → QA → A+/ALT → image information architecture. Maintain a coverage ledger after each stage.
7. **Backend attributes are part of the Listing system.** When an upload template is supplied, map attributes from Product Truth. Prefer blank over guessed values; never fill slots just because they exist.
8. **Run numeric/structural consistency checks.** Dimensions, weights, capacity, load, shelf/compartment/drawer/bin counts, component quantities and package counts must agree across copy, images and backend.
9. **Pre-upload and post-launch are separate stages.** Upload readiness is not the same as performance validation.
10. **Never claim ranking, conversion or Alexa/Rufus preference from heuristic coverage.**

## Keep evidence authority explicit

Use four layers:
- Product Truth — highest authority for claims.
- Search Demand — primary authority for keyword prioritization.
- Shopping Intent — primary authority for buyer-concern coverage.
- Supplemental Semantic Assets — reference only.

Lower-authority evidence never overrides higher-authority evidence. Competitor pages/reviews/questions identify language and concerns, not focal-product facts.

Use `DATA_MISSING` for unknown facts and `ASSUMPTION` only internally. Keep both out of customer-facing copy.

## Modes

- **Full build:** run all applicable v3 stages and deliver the full package.
- **Module build:** one field/module, but still honor Product Truth and Claim Gates.
- **Audit and rewrite:** diagnose current content and provide exact replacements/actions.
- **Audit only:** identify issues/actions without silently rewriting.
- **Localization:** rebuild for target-market language and shopping behavior; do not translate mechanically.
- **Backend/template audit:** inspect product/offer attributes, evidence and operational decisions without keyword-stuffing structured fields.
- **Post-launch review:** compare live results with the original keyword/concern/claim decisions and propose evidence-based revisions.

## Input contract

Collect or infer platform, marketplace, language, category/product type, brand, focal SKU/ASIN, variations, verified product facts, manuals/images/inspection/packaging evidence, target buyer/job/use cases, current Listing, Search Demand data, Shopping Intent data, Supplemental Semantic Assets, requested outputs, and—when applicable—backend/upload template and fulfillment/offer decisions.

Use [assets/listing-brief.sample.json](assets/listing-brief.sample.json) for structured input. Never invent specifications, tests, certifications, platform limits, search metrics, buyer evidence or operational settings.

## Stop Gates

A full build must stop or hold affected fields when:
- focal SKU/variation is ambiguous;
- canonical repeated facts conflict;
- high-risk claims lack evidence;
- a keyword/product type is non-applicable;
- backend technical values require guessing;
- cross-asset numeric/structural facts conflict;
- live category/template rules are required but unverified.

A safe partial build may continue around a held field if the blocker does not contaminate other outputs.

## Validate and deliver

Save normalized JSON with top-level `platform` = `amazon` or `wayfair`, then run:

```bash
python scripts/audit_listing.py path/to/listing.json --report path/to/audit_report.md
```

The script is deterministic preflight, not marketplace approval or legal advice. Verify current marketplace/category rules in the seller/supplier portal when they affect publication. Require human review for factual accuracy, safety/compliance, trademarks, variations, required attributes, offer settings and live limits.

For v3 full builds, deliver the files listed in [references/workflow.md](references/workflow.md). End with executable-now actions, held evidence tasks, true `P0` blockers, human/platform verification, and a post-launch observation plan.
