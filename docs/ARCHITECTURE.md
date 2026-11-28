# GASdf Architecture

Source-level description at the GAS0 reconciliation baseline `f9abaae0`, with separately scoped experimental evidence in [ROADMAP](ROADMAP.md). It is not a current deployment read-back.

## 1. Responsibility and topology

```text
Application / agent (offer, wallet, entitlement)
                   |
              SDK / HTTP
                   |
    GASdf gateway: domain + orchestration
         |          |            |
     persistence  Jupiter      Kora
         |          |            |
     SQLite/JSONL   +------ Solana SPL / consensus
```

[PRD](PRD.md) owns the product boundaries. [ADR-001](adr/ADR-001-hexagonal-domain-extraction.md) accepts a light hexagonal approach. Its implementation is partial: HTTP routes still contain orchestration. No generic framework or extra ports are required by this document.

## 2. Current source components

| Component | Source-level state |
| --- | --- |
| Checkout SDK | `packages/sdk/src/subscription/`, exported as `GasdfClient`; uses wallet-standard-shaped signing, current convenience path specifies mainnet chain identifier |
| Historical SDK | `packages/sdk/src/client.ts`, React hooks and instruction exports; compatibility surface remains present, not a second product authority |
| HTTP composition | `relay-gateway/src/index.ts`; mounts subscription router and experimental x402 relay paths |
| Pure decisions | `relay-gateway/src/domain/`: gasless, quote, priority, subscription, atomic |
| Checkout orchestration | `relay-gateway/src/subscription/router.ts`; quote, session, prepare, submit and settlement paths |
| Transaction building | `relay-gateway/src/adapters/builder/`, Jupiter quote and priority adapters; conditional ATA lifecycle per ADR-002 |
| Execution | `relay-gateway/src/kora/client.ts`: HTTP client to external Kora; fee estimation and sign/send. Actual deployed version and configuration unknown |
| State and proof | `relay-gateway/src/adapters/storage/sqlite-session-store.ts` and `relay-gateway/src/ledger/ledger.ts`; session persistence and JSONL records, not yet a proven atomic business settlement |
| x402 | `relay-gateway/src/facilitator/` plus relay example paths; separate evaluation, compatibility with resolved Kit dependencies unproven |
| Economics | `relay-gateway/src/burn/`, `refill/`, `calibration/`: decision functions and proof helpers; presence does not establish automatic workers |
| Historical on-chain surface | `programs/gasdf` and SDK vault instruction; no demonstrated dependency of current checkout |

## 3. HTTP and data authorities

The route mount is `/subscription`. The router exposes `GET /plans`, `GET /tokens`, `GET /quote/live`, `POST /sessions` and session-specific `/quote`, `/settle`, `/prepare-tx`, `/submit-tx`. These are source-level paths relative to the mount, not a guarantee of deployed availability or a recommendation to invoke mutations. The gateway also declares `/health`, `/relay/send` and a conditional `/relay/send-upto`. Facilitator HTTP is separate.

The historical generic SDK calls routes such as `/quote`, `/submit`, `/tokens` and `/stats`, which are not mounted in that form in the current composition. Inventory consumers before deprecation or removal.

| Data | Source in current checkout |
| --- | --- |
| Accepted checkout tokens and session limits | [payment-tokens.json](../contracts/subscription-reference/fixtures/payment-tokens.json), loaded by index.ts |
| Example plan registry | [plans.json](../contracts/subscription-reference/fixtures/plans.json), loaded by index.ts; merchant authorization is not established by the fixture |
| Default live quote lifetime | `relay-gateway/src/domain/quote/decision.ts`; distinct from the session lifetime in the registry |
| Economic policy | [TOKENOMICS](TOKENOMICS.md); not a runtime config read-back |
| SDK release source | `packages/sdk` on main; standalone `sdk` branch is a distribution snapshot |

Current storage has separate session and ledger implementations. A settlement needs durable reconciliation of the obligation, transaction result and receipt; confirmation alone is not finality. E01 exercised these components but did not establish business-level uniqueness. Detailed security review stays private.

## 4. Execution and trust boundary

The user authorizes their wallet transaction; the merchant validates its entitlement decision; GASdf coordinates the obligation and evidence; Kora applies execution/sponsor policies; Solana supplies consensus evidence. Jupiter/SPL execution is external. Verify claims rather than treating a returned signature or an HTTP success as sufficient evidence.

ADR-002 documents conditional rent recovery for a transient ATA. Its accepted intent is preserved; the complete swap/rent flow has not been re-proven by E01.

## 5. Runtime and candidate extensions

The previous architecture recorded a Caddy ingress, a gateway and an isolated Kora service. Current deployment, availability, version, configuration, security settings and worker activity are **unknown in this cycle**. The former topology remains in the [historical architecture snapshot](https://github.com/zeyxx/GASdf/blob/f9abaae0e8d51846d9e2a224de0185bebcfdfac4/docs/ARCHITECTURE.md), not as current runtime instructions.

Recurring authorization, multisig, native allowances, x402 provider changes and privacy are candidate extensions. Prefer proven native functionality; do not require new proprietary programs without evidence of a gap.
