# Mechanics: Claim approval, payment status, and duplicate-payment prevention

## Core rule

**Claim approval and payment are separate facts.** An approved claim stays approved if a payment attempt fails because the treasury lacks available funds. It must not be marked Paid until settlement is confirmed, nor sent back to Submitted merely because funding failed.

## Minimal state

For each uniquely identified claim, track:
- `claimId`: stable unique identifier, used to look up the same claim on retries.
- `claimStatus`: Submitted, Approved, Denied (or equivalent). Approval is a decision about eligibility.
- `paymentStatus`: Unpaid, Pending, Paid, Failed (or equivalent). Payment is a separate settlement lifecycle.
- `paymentReference`: optional unique transfer/transaction identifier, recorded after verified settlement.
- `paymentAttemptId` / idempotency key: stable identifier for a payout operation, used to prevent duplicate submissions and reconcile ambiguous outcomes.

At a bare minimum, a per-claim `hasBeenPaid` Boolean can flag completion, but **a payment status plus unique reference is safer** for pending, failed, retried, or uncertain transfers.

## Required payout invariants

1. Only approved, eligible claims may enter payout.
2. A claim already marked Paid must never be paid again.
3. Before initiating a new payout, check for an existing Pending attempt; reconcile its outcome first. A timeout is **not** proof that a transfer failed.
4. Check authorization, treasury balance, claim amount, coverage limits, and destination.
5. Use a unique idempotency key/claim ID with the payment system where supported. Record and reconcile external payment references.
6. Mark Paid **only after confirmed settlement**. A failed attempt leaves the claim Approved, with payment status Failed or Unpaid as appropriate.
7. Keep an auditable record of each attempt, its status, and any retries.

## Example

CryptoSure policy coverage: $100,000. Approved claim: $30,000. Treasury payout fails for insufficient available funds.

**Correct state:** `claimStatus = Approved`; `paymentStatus = Failed` (or Unpaid with recorded failure); `hasBeenPaid = false`. Do not decrement a paid-claims accounting balance or mark Paid on an uncompleted transfer. If coverage is reserved at approval, account for that reservation separately from settled payments.

When treasury funds are replenished, the payment process can retry after checking whether a previous attempt actually settled. If settlement is confirmed, record its reference and mark Paid once.

## Compact / Midnight implementation note

These are **business invariants and conceptual state-machine mechanics**, not verified compile-ready Compact syntax. Within one contract, successful ledger updates can be atomic, but an off-chain or cross-contract transfer is not automatically atomic with the Compact ledger update. Design for retries, reconciliation, authorization, and potential partial failures; validate actual transfer APIs and semantics against the target Midnight SDK/compiler version.

## Interview takeaway

**“Approved” means the claim qualifies; “Paid” means funds were actually delivered. A unique claim/payment identifier, payment status, and settlement reference prevent duplicate payouts and make retries safe.**
