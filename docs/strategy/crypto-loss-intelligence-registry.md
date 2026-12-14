# Crypto loss intelligence registry — ecosystem concept (2026-12-14)

**Status:** proposed pre-launch research and product initiative; not an operating insurer, completed dataset, or validated actuarial model.

## Vision
Build a continuously updated, historically comprehensive registry of crypto-related economic losses from Bitcoin's early years onward. Support CryptoSure underwriting and loss prevention, 4DeFi risk transfer/marketplace diligence, and a separately monetizable institutional data/API product for insurers, reinsurers, exchanges, researchers and risk managers.

## Three complementary businesses
- **CryptoSure:** regulated insurance products, claims, recovery assistance, and evidence-based underwriting.
- **Loss intelligence registry:** source-backed incident records, classification, confidence/completeness/relevance/recency assessments, exposure denominators, risk analytics, model versions and paid APIs.
- **4DeFi:** prospective regulated marketplace infrastructure for qualified parties to negotiate insurance/reinsurance risk transfer and de-risking; marketplace operations and risk transfer must comply with applicable licensing and securities/insurance rules.

## Data coverage and provenance
Collect exchange/custody incidents, self-custody theft, phishing, lost access, scams, smart-contract/bridge exploits, protocol failures, depegs, operational errors and other economically meaningful losses. Store incident time, discovery/report time, mechanism, affected entity and custody, chain/asset, gross loss, recovery, net loss, valuation method and timestamp, affected accounts, source links, claim/settlement links, confidence, uncertainty and revisions.

Preserve source snapshots and immutable provenance. Deduplicate multiple news reports of one event; separate incident, victim-level loss, insurance claim, and risk exposure to prevent double counting. Distinguish allegations, estimates, corroborated facts, on-chain observations, paid claims and recoveries. Avoid copying copyrighted articles wholesale.

## Evidence-weighting and relevance
**Keep independent factors, not one opaque universal score:**
1. **Credibility:** original on-chain/primary evidence, court or regulator records, independent corroboration, single-source reporting, self-reporting; multiple articles citing one original are not independent.
2. **Completeness:** known vs missing loss size, affected population, controls, exposure and causal mechanism.
3. **Relevance:** underwriting segment, custody arrangement, exploit vector, asset, controls and comparable environment.
4. **Recency:** time decay adjusted for structural changes in crypto technology and attack patterns.
5. **Internal claims data:** apply evidence quality and selection-bias assessment; internal does not automatically mean accurate or representative.

Store each factor and its rationale separately; compute versioned query-specific weights with uncertainty intervals and sensitivity tests. Do not treat absence of evidence as evidence of no loss.

## Actuarial modeling
Loss counts and amounts are not enough for probability. Seek denominators such as wallet-years, custody-assets-years, covered value, platform population and exposure duration, documenting biases and missingness. Estimate frequency, severity, recoveries, tail risk and correlated-event exposure by time window and risk segment. Back-test and validate with actuarial and security experts before using estimates for live premiums or capital allocations. Keep historical raw records intact and version models, outputs and decision rules.

## Commercial product and governance
Possible products: searchable incident database, risk dashboards, institutional API, custom actuarial datasets and reports, alerts, diligence packages for risk transfers. Offer public incident summaries separately from licensed analytics. Protect private policyholder and claims data with legal basis, consent/contract restrictions, aggregation, access controls, privacy review and confidentiality. Enforce organizational separation, conflict-of-interest safeguards, auditability and independent review so marketplace participants can evaluate ratings fairly.

## Pre-launch roadmap
1. Publish event schema, source taxonomy, deduplication rules, correction policy and evidence grades.
2. Ingest a small representative historical sample across eras and perils; manually verify and reconcile.
3. Build versioned risk-factor and relevance scoring with provenance, confidence intervals and data-quality dashboards.
4. Gather exposure denominators; identify unpriceable gaps.
5. Produce reproducible historical analyses and backtests.
6. Pilot institutional analytics and 4DeFi diligence use cases before proposing premium rates or regulated risk trading.

## Naming candidates (not decided)
**CryptoLoss Atlas** (recommended working name), LossLedger, ChainLoss Index, RiskAtlas, CryptoRisk Observatory, LossLens. Check trademarks, domain availability and collisions before branding.

**Core rule:** Verified loss, estimated loss, insured loss, and economic loss of access are different categories; do not merge them.
