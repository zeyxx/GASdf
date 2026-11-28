# GASdf — Agent Protocol

## Authorities

- [PRD](docs/PRD.md): product boundaries and requirements.
- [ARCHITECTURE](docs/ARCHITECTURE.md): source-level components, interfaces and authority of configuration.
- [ROADMAP](docs/ROADMAP.md): capability maturity, evidence and gates.
- [TOKENOMICS](docs/TOKENOMICS.md): economic model; do not invent tariffs, margins or distributions.
- [ADRs](docs/adr): accepted decisions and proposed changes; proposed is not implemented.
- [LICENSE](LICENSE): license terms. [Collaboration policy](docs/COLLABORATION_POLICY.md) remains a draft.

The default branch is the product source of truth. CI and distribution branches are not independent product authorities. Historical documents are provenance, not active instructions.

## Engineering conventions

- Code and commits: English.
- Preserve the light hexagonal / functional-core imperative-shell decision in ADR-001; keep domain logic pure and I/O behind adapters. Do not create abstractions without a demonstrated need.
- Reuse Solana, Kora and Jupiter primitives first. Do not rebuild a signer, facilitator or on-chain program without a demonstrated gap.
- Keep merchant entitlement, scanner, trading decisions and agent orchestration outside GASdf. No mandatory dependency on TTX or CYNIC.
- Preserve accepted ADR-002 intent and test the rent lifecycle before claiming it works.
- Document configuration in its owning source; do not duplicate fees, token baskets, TTLs or test counts across documents.
- Keep releases traceable to source. Do not remove public exports or the historical distribution branch without a consumer inventory and explicit migration decision.

## Evidence and permissions

Distinguish source present, tests executed at a pinned revision, isolated integration, observed runtime and accepted usage. Report unknowns explicitly. Never infer production readiness from a successful build or transaction confirmation alone.

Keep tests offline or isolated by default. No live signing, spending, treasury operations, deployment, secret access, external integration or merge without separate authorization. Do not publish exploitable security details. GAS0/E01 evidence is recorded in [issue #30](https://github.com/zeyxx/GASdf/issues/30).
