# LegacyKey × CryptoSure: verifiable recovery and loss-of-access coverage

**Working design note — 2026-12-14.** Based on LegacyKey README and contracts/README.md, not a verified implementation of shard distribution. Legal, security and actuarial review required.

## What exists vs. what is planned
LegacyKey documents a compiled estate-switch contract (heartbeat, grace period, private heir quorum, execution state). **Shamir seed-shard release is on its roadmap** as `shard_release.compact`; the current documentation does not establish that shard distribution, retrieval or recoverability are implemented. The existing dead-man's switch is primarily an inheritance/liveness flow; using it for a living owner's lost-key recovery needs a distinct, safe authorization path.

## Proposed zero-knowledge evidence
1. Owner locally creates a recovery secret and Shamir `m-of-n` shares using an audited implementation; never submit seed, full shares or reconstructed secret to CryptoSure or public chain.
2. At enrollment, commit to the recovery scheme's parameters, policy ID, guardian set, version and a cryptographic commitment to the protected secret/public wallet relationship. Prefer verifiable secret sharing (VSS) commitments and authenticated encrypted delivery; ordinary Shamir splitting alone does **not** prove valid shares.
3. Each designated guardian returns a signed receipt binding the policy, scheme version, share commitment and delivery nonce. A privacy-preserving proof can show that at least `m` distinct authorized guardians have valid receipts and that shares are consistent with the committed sharing polynomial, **if the protocol and proof circuit implement those predicates**.
4. Store only commitments, proof verification result, dates, expiry and revocation/version state in an insurance attestation record. No plaintext shares or identifying guardian roster need be public.
5. Reattest periodically; test recovery in a non-secret-leaking manner, ideally with a dedicated test secret. A successful receipt proof does **not** establish that a guardian will remain available, can decrypt later, or that a customer has not leaked their original seed.
6. Rotate/revoke compromised guardians or shares. Never allow inheritance timeout alone to unlock a living customer's recovery; define separate recovery, anti-coercion, dispute, challenge and owner-veto processes.

**Critical proof distinction:** A ZK proof can establish a precise mathematical statement (e.g. valid commitments, quorum of receipts, share consistency), not physical custody, safe storage, future availability or honest human intent. Insurers should price these residual unknowns.

## Underwriting and product structure
- **Base theft/unauthorized-transfer cover:** Covered losses are defined perils; an unchanged on-chain balance with an inaccessible key is ordinarily *not* a theft, but can still be a severe economic loss.
- **Optional permanent loss-of-access rider:** Explicitly cover specified irrecoverable access failures, subject to a defined waiting period, reasonable recovery attempts, independent assessment, deductible/sublimit, fraud safeguards and applicable law. Consider a narrower recovery-assistance service before promising full asset-value indemnity.
- **Evidence and pricing:** Give provisional credit for independently verified recovery controls, but discount only to the extent supported by credible risk reduction and the new attack surface introduced by guardians. Unverified practices require an explicit uncertainty allowance. Education completion is not proof of safe behavior.
- **Claim trigger challenge:** Proving permanent inability to access an address is exceptionally difficult; proving a negative or the absence of undisclosed backup keys is generally impossible. A claimant may later regain access. Design contingent settlement, recovery/subrogation rights and anti-double-recovery provisions with counsel.
- **Scope:** Keep individual self-custody coverage separate from institutional exchange custody insurance. State whether the rider pays for recovery services, asset value, or both, and whether asset price volatility is excluded.

## Recommended proof acceptance levels
- Level 0: Self-declaration only; high uncertainty.
- Level 1: Enrolled commitments and guardian receipts; proves documented enrollment, not recoverability.
- Level 2: VSS consistency and distinct guardian authorization proven; stronger evidence of valid distribution.
- Level 3: Periodic non-destructive recovery rehearsal plus current attestations; strongest operational evidence, still not a guarantee.

## Open implementation questions
- Does LegacyKey release shares or transfer assets, and what prevents release while the owner is alive?
- Can guardians prove receipt without revealing their identities or share material, and how are receipts revoked?
- How are living-owner recovery and inheritance safely separated?
- Which covered losses warrant an actuarially justified premium discount, and how large?
- Can permanent access loss be insured at all under the intended license and policy language?

**Core principle:** Price every material unverifiable risk; never confuse inability to verify with proof of fraud.