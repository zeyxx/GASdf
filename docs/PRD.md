# GASdf Product Requirements Document

> **Owner:** zeyxx. Product boundaries reconciled through [GAS0 R1](https://github.com/zeyxx/GASdf/issues/30#issuecomment-7247173788). This defines direction, not a claim of delivery or authorization of a financial pilot.

## 1. Product

GASdf is independent, non-custodial admission and programmable settlement infrastructure on Solana for applications and agents.

Its value is to coordinate a verifiable settlement under application and execution policies, reducing wallet and transaction friction without taking custody of user keys. Sponsored execution is one capability. The first experimental vertical is a token-denominated checkout, including a sponsored burn where the merchant's offer requires it.

The initial distribution model is B2B2C: integrators embed GASdf in their own interfaces. An agent can also be a consumer of the same settlement contract. Demand, pricing and willingness to pay must be established independently of token-price effects.

## 2. Boundaries

| GASdf owns | External authority |
| --- | --- |
| Admission and application-level execution policy | Kora owns signer and fee-payer execution primitives |
| Offer reference, quote, session and settlement orchestration | Merchant owns the offer, price, commercial agreement and entitlement |
| Evidence, reconciliation, idempotency and service accounting | Solana owns transaction execution and consensus; Jupiter supplies swap routing |
| Service economics and consumer contract | Consumer owns wallet integration, customer experience and access decisions |

GASdf is not a trading agent, token scanner, price oracle, custodial wallet or merchant subscription business. It may coordinate a recurring settlement without owning merchant entitlement. TTX, CYNIC and other projects are independent, optional consumers or infrastructure providers.

## 3. V1: first vertical

The intended checkout flow is offer reference → quote → session → prepared transaction → user signature → sponsored submission → independently verified settlement evidence → merchant entitlement decision.

Requirements:
- No custody of user keys; explicit user authorization and bounded sponsor policy.
- Verify the agreed amount, asset, transaction authority and business obligation before settlement.
- At most one economic settlement per obligation; safe retry and recovery after ambiguous or interrupted execution.
- Distinguish confirmation, finality, durable receipt and merchant activation.
- Account separately for network fees, rent, merchant payment/burn and GASdf revenue.
- Consumer contract must be coherent with the shipped SDK and gateway.

Zero user SOL and a single user signature are checkout design targets, not unconditional guarantees for every transaction. Current evidence and gaps are in [ROADMAP](ROADMAP.md). Technical ownership is in [ARCHITECTURE](ARCHITECTURE.md); economics are in [TOKENOMICS](TOKENOMICS.md).

## 4. Conditional exploration

- Recurring settlement: bounded native authorization, revocation, schedule and replay-safe renewal. [ADR-003](adr/ADR-003-autonomous-subscriptions-and-recurring-billing.md) and [ADR-004](adr/ADR-004-recurring-subscription-v2.md) are proposals; compare Solana Subscriptions & Allowances before building any proprietary PDA.
- Agent payments and x402: demonstrate differentiated admission, policy, accounting or reconciliation; reuse an external facilitator if adequate.
- Privacy: qualify Privacy Rings/Zolana separately; no promise of end-to-end confidentiality.
- Broader token support, trust mechanisms and new on-chain programs: only with demonstrated need, risk review and evidence.

No dependency on a future trading-agent cohort; no trading logic or scanner integration belongs in this repository merely because a consumer uses it.

## 5. Open product questions

Which independently authorized merchant or agent problem is most valuable? Can GASdf demonstrate unique and recoverable settlement, a coherent consumer contract and sustainable service economics? What additional functionality is not already supplied by native primitives? Which service levels and trust assumptions are acceptable?

See the roadmap for gates. The historical PRD at the [pre-reconciliation revision](https://github.com/zeyxx/GASdf/blob/f9abaae0e8d51846d9e2a224de0185bebcfdfac4/docs/PRD.md) retains the previous V1/V2 sketches and the unrelated proposed trading-agent webhook as provenance.
