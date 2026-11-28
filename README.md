# GASdf

**Independent, non-custodial admission and programmable settlement infrastructure on Solana for applications and agents.**

The first experimental vertical is sponsored checkout: a user signs a transaction, GASdf coordinates its execution through Kora, and the application verifies settlement before granting access. Gasless execution is a capability, not the entire product. The application retains ownership of its offer, pricing and entitlement.

## Current state

- A sponsored SPL burn with a zero-SOL test wallet was confirmed on an isolated local validator using Kora 3.0.0 and the existing GASdf client. The HTTP route, SQLite session and JSONL ledger were exercised.
- The business invariant of a unique settlement per obligation did not pass. Swap, end-to-end SDK integration, finality, operating economics and current production deployment remain unverified.
- **No live financial pilot is approved by this evidence.** See the [roadmap](docs/ROADMAP.md) and [GAS0](https://github.com/zeyxx/GASdf/issues/30) for the evidence and outstanding gates.

## Integration

The source package is [gasdf-sdk](packages/sdk/README.md), in `packages/sdk`. The current checkout client is `GasdfClient`. The following is a source-level example for an explicitly authorized isolated test gateway, not a live integration instruction:

```ts
import { GasdfClient } from 'gasdf-sdk';

const client = new GasdfClient({
  gatewayUrl: 'http://127.0.0.1:3000',
});
const quote = await client.getLiveQuote('USDC', 'pro-monthly', 'trenchscanner');
console.log(quote.status, quote.inputAmountFormatted, quote.ttlSeconds);
```

The example plan is a fixture, not evidence of an accepted merchant offer. See the [integration guide](docs/INTEGRATION_GUIDE.md) for the contract and limitations. The standalone `sdk` branch is a historical 2.0.0 distribution; it is not the current source of truth.

## Repository

| Location | Responsibility |
| --- | --- |
| [packages/sdk](packages/sdk) | TypeScript client and compatibility exports |
| [relay-gateway](relay-gateway) | HTTP gateway, domain decisions, adapters and experimental facilitator |
| [contracts](contracts) | Reference fixtures |
| [programs/gasdf](programs/gasdf) | Historical Pinocchio program, not a required checkout dependency |
| [scripts](scripts) | Development and operational utilities; inspect scope before execution |

## Documentation

- [PRD](docs/PRD.md): product boundaries.
- [Architecture](docs/ARCHITECTURE.md): source-level system and contracts.
- [Roadmap](docs/ROADMAP.md): evidence and gates.
- [Tokenomics](docs/TOKENOMICS.md): economic model and unresolved questions.
- [ADRs](docs/adr): historical decisions and proposals.
- [Integration guide](docs/INTEGRATION_GUIDE.md): consumer-facing interface.

Offline test evidence belongs to the exact tested revision, not automatically to main. See [draft CI PR #31](https://github.com/zeyxx/GASdf/pull/31).

## License

See [LICENSE](LICENSE): MIT with Commons Clause and an additional Paid Product condition. Prior express written permission is required for the uses specified there.
