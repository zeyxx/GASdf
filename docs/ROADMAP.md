# GASdf Product Roadmap

Product direction: [PRD](PRD.md). This document tracks capability maturity and gates, not a second vision or an economic policy.

## Evidence baseline

- Source: main `f9abaae0e8d51846d9e2a224de0185bebcfdfac4`.
- [Draft PR #31](https://github.com/zeyxx/GASdf/pull/31), head `ca15d09c7e3fa9bfcde65f6f807f125bc2305e4c`: [offline CI run 45047467569](https://github.com/zeyxx/GASdf/actions/runs/45047467569) on 22 November 2026, Relay build + 38/38, SDK typecheck + 68/68. These results are not a main or live integration attestation.
- [GAS1-E01 receipt](https://github.com/zeyxx/GASdf/issues/30#issuecomment-7247076587), 28 November 2026: same CI head, isolated Agave 4.2.0, official Kora 3.0.0; partial local integration, business invariant failed, no-go live.
- [GAS0 R1](https://github.com/zeyxx/GASdf/issues/30#issuecomment-7247173788): convergence and component classification.

## Current capability matrix

| Capability | Source | Executed evidence | Runtime / accepted use |
| --- | --- | --- | --- |
| Relay and SDK offline tests | Present | PR #31 pass at pinned head | Unknown |
| Sponsored burn with zero user SOL | Present | E01 confirmed localnet; 10,000 test lamports sponsored, one user signature | Unknown |
| HTTP settlement, SQLite and ledger | Present | E01 first settlement persisted; business uniqueness failed | No live pilot |
| Quote / Jupiter swap / conditional rent | Present | Quote and integrity unit coverage; full swap/rent not re-proven in E01 | Unknown |
| Consumer SDK and merchant activation | Present / illustrative | Offline SDK tests; full path not executed | Unknown |
| Refill and batch burn | Decision logic / utility code | Offline tests; automatic execution not proven | Unknown |
| x402 exact / upto | Present | Kit peer conflict observed; end-to-end not tested here | Unknown |
| Recurring billing | Proposed | Native-first research, no integration | Unknown |
| Privacy | Research | No integration | Unknown |

E01's confirmation is not finality. Pricing used free/mock configuration; it is not evidence of margin or market cost. Merchant offers and adoption are unverified.

## Ordered gates

1. **GAS0 convergence:** reconcile source authorities, review offline CI independently, read back runtime only under authorization; preserve the accepted ADRs and mark proposed/legacy surfaces. No automatic merge.
2. **GAS1-E02:** correct the business uniqueness/reconciliation invariant and execute a targeted regression of E01, including recovery and evidence of finality. This requires its own implementation authorization.
3. **Consumer validation:** test the SDK contract, complete swap/burn/rent composition and an isolated merchant entitlement flow. Validate the release and compatibility before retiring historical SDK exports.
4. **Product and economic qualification:** obtain an independently authorized consumer need and measure service costs, retained revenue, funding and operational constraints. No live pilot without the necessary approvals and evidence.
5. **Conditional expansion:** native recurring settlement, agent payments, x402, broader tokens, privacy and trust mechanisms only where a gap and use case are demonstrated. Trading-agent strategies and TTX are not GASdf milestones.

GAS0 remains open. Source changes, merges, deployments and financial operations are separately authorized. Historical phases and claims remain available in the [previous roadmap](https://github.com/zeyxx/GASdf/blob/f9abaae0e8d51846d9e2a224de0185bebcfdfac4/docs/ROADMAP.md).
