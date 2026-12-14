# CryptoSure — Coverage, Wallet Risk, Uncertainty Pricing and Claims Guidelines

**Status:** Working discussion record and proposed rules, not approved policy language. **Date:** 2026-12-14.

## Governing principle
**Whenever a material risk cannot be independently verified, CryptoSure must explicitly price the resulting uncertainty or adjust eligibility, limits, or deductibles.** Lack of verification is not proof of fraud and is not, by itself, a valid reason to deny a covered claim. Document the evidence gap and the underwriting response.

## Curated discussion transcript (paraphrase, not verbatim)
- **Per-occurrence coverage:** The intent is to sell protection against each separate qualifying loss, not a $100,000 annual pot that diminishes. A $30,000 covered loss and a later independent $90,000 loss may both be payable under a $100,000-per-occurrence policy. Two independent $100,000 losses could likewise result in $200,000 total paid. Any annual aggregate must be explicit.
- **Correlated losses:** A single exchange hack could impact many wallets and customers. Define common-cause event aggregation, per-event exposure, reinsurance and capital requirements. An internal budget cannot override valid policy obligations.
- **Two separate products:** Institutional exchange custody coverage protects defined custodial exposure, with contractual rules for how affected customer funds are compensated. Individual self-custody wallet coverage is separately purchased, priced and underwritten. Exchange internal subaccounts are not necessarily distinct blockchain wallets. Avoid double indemnification of the same loss.
- **Insured tranches:** Establish before a loss which customer balances or custodial exposures are protected. Maintain verifiable, privacy-preserving eligibility and allocation records; never allocate retroactively after a hack.
- **After a breach:** Keep separate (a) a hold on new underwriting, (b) a security hold on unsafe payouts, and (c) the legal coverage determination. Do not automatically cancel existing protection. A wallet migration requirement must be clear in lawful policy terms; changing addresses within a compromised custodian may be ineffective.
- **Customer conduct:** Distinguish external attacks, ordinary mistakes, reckless or grossly negligent behavior, and deliberate fraud or collusion. Seek to cover honest mistakes within defined insured risks. Intent cannot be inferred merely from a blockchain transfer or a security lapse.
- **Self-custody evidence:** A hardware wallet or signed attestation cannot prove a seed phrase was never copied. Customer claims about key storage may be unverifiable. Record what is verified, independently attested, self-declared, or unknown; price residual uncertainty.
- **Claims fairness:** Investigate with chain records, authenticated logs, forensics and claimant input. Suspicion triggers review, not automatic denial. Provide explanations and appeal. Never request a seed phrase or private key.

## Proposed operating rules
1. Define the covered peril, wallet/custody scope, named policyholder, insured beneficiaries, effective dates, deductibles and per-occurrence/event/aggregate limits precisely.
2. Rate every material unverifiable control using a documented uncertainty allowance grounded in available evidence; where reliable pricing is impossible, narrow or decline the risk rather than silently assuming certainty.
3. Record each attestation's source, scope, time, expiration and limitations. Never treat a self-declaration as independent proof.
4. Set product-specific minimum security controls and reasonable post-incident mitigation obligations in the policy before a loss; follow applicable law for notices and changes.
5. Do not treat ordinary negligence as fraud. Define any gross-negligence or reckless-conduct exclusion narrowly and review applicable jurisdictional law and causation.
6. Use independent human review and a dispute process for alleged collusion, misrepresentation or fraud.
7. Stress-test repeated independent incidents and one common-cause catastrophic incident; align premiums, capital, reserves and reinsurance with the coverage promised.
8. Prevent claim splitting and double recovery while respecting separate legitimate occurrences.
9. Separate Approved, Payment Pending and Paid; verify safe current payout authorization and actual settlement. Use unique claim IDs and idempotency.
10. Use Midnight selectively for privacy-preserving pre-loss eligibility, attestations, timestamped commitments and claims transitions. Proofs verify statements about supplied data; they do not establish off-chain truth or subjective intent.

## Claims workflow
Enroll and record risk evidence → verify policy and insured exposure at incident time → group related losses by cause → investigate facts and alleged security violations → apply clearly disclosed coverage terms and limits → provide a reasoned decision and appeal → reserve approved liability → validate current payout destination → pay and confirm settlement exactly once.

## Conceptual system entities (not compiler-verified Compact)
- Policy: product kind, covered custody scope, effective period, per-occurrence limit, any event or annual aggregate limit, exclusions version.
- Attestation: control, evidence commitment, source, observed time, expiration, verification class.
- InsuredTranche: eligibility commitment, customer allocation rule, effective interval.
- Incident: root cause, affected wallets, aggregation identifier, investigation state.
- Claim: unique ID, policy, incident, requested/approved amount, decision and appeal status.
- Payout: authorized destination version, idempotency key, settlement status and proof.

## Decisions still open
- Define precise institutional custody coverage and beneficiary payout mechanism.
- Confirm whether per-occurrence coverage has any disclosed annual or common-event cap.
- Determine self-custody tiers, minimum controls, deductible schedules and uncertainty pricing model.
- Define standards of evidence and causation for security-condition breaches.
- Specify which incident response actions are mandatory and which require customer consent.

**Implementation warning:** Insurance policy language, licensing, claims handling and exclusions require jurisdiction-specific legal and actuarial review before sale. This record is a product-design artifact, not binding coverage.
## Dual-model granular risk pricing — decision recorded 2026-12-14

**Product design:** Present customers with a simple, comprehensible coverage/security **tier** while calculating an individualized premium using a granular, evidence-weighted **risk score**. The tier is a user-facing explanation, not a substitute for the actual filed/approved rating rules where required.

### Pricing mechanics (conceptual; not actuarially calibrated)
1. Establish a **base rate** by covered peril, policy limit, deductible, insured asset/custody type, jurisdiction and exposure duration.
2. Assess each relevant security control separately: hardware-backed signing, multi-factor authorization where applicable, transaction approvals, guardian quorum, LegacyKey recovery enrollment, tested recoverability, incident notification and education.
3. For each control record its **state** (verified / third-party attested / self-declared / unknown / failed), evidence source, timestamp, expiry and scope. A completed course proves attendance, not safe behavior. Shamir/VSS commitments and guardian receipts prove only their specified cryptographic predicates, not durable custody or future recoverability.
4. Assign control-specific **risk adjustments** based on expected loss frequency and severity, not arbitrary points. Avoid double counting correlated safeguards. Keep unverified exposure in an explicit uncertainty component, rather than classifying the customer as fraudulent.
5. Translate the actuarially supported adjustments into a granular score and a clear tier label (e.g., Standard / Verified / Enhanced). Publish the actual requirements, discounts, exclusions, and reasons for material changes in plain language.
6. Apply bounded credits, minimum premiums, underwriting floors and caps consistent with solvency, fairness and jurisdictional insurance rules. Premium changes normally apply prospectively under the policy, not retroactively after a claim.
7. Reassess on evidence expiry, verified security changes and renewal; preserve versioned decisions and appeal/correction mechanisms.

**Illustrative formula only:**
`indicatedPremium = baseExpectedLoss + uncertaintyLoad + expenses + capitalAndReinsuranceCost + margin - validatedControlCredits`.
No numerical discounts or tier thresholds are adopted until loss data, stress testing, legal review and actuarial calibration support them.

### Midnight role and privacy
- Use commitments and zero-knowledge proofs to verify **eligibility for a defined rating factor or tier** without publishing underlying sensitive guardian identities, wallet details or attestations.
- Keep the underlying evidence and actuarial rationale auditable by authorized reviewers; a ZK proof does not make self-reported evidence true.
- Do not put seed phrases, Shamir shares, plaintext private keys or customer security answers on-chain.
- Maintain policy/rating versioning, evidence expiry, revocation and safeguards against duplicate credit claims.

### Product boundary
Institutional custody and self-custody policies must have separate risk models. Lost-access protection remains an optional, separately priced rider rather than being silently included in theft coverage.

### Open implementation tasks
Define factor catalog and evidence schema; threat-model correlated controls; establish loss-data collection and calibration; define tier mapping; evaluate privacy-preserving rating proofs; have insurance counsel and actuaries review any live pricing plan.
