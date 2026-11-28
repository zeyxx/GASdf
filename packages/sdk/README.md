# gasdf-sdk

TypeScript client source for GASdf. Product scope: [PRD](../../docs/PRD.md); integration contract: [guide](../../docs/INTEGRATION_GUIDE.md).

## Current checkout interface

The source manifest is version 2.0.1 at the reconciliation baseline. It exports `GasdfClient` for the checkout API. This is a source-level example with an independently authorized isolated gateway:

```ts
import { GasdfClient } from 'gasdf-sdk';

const client = new GasdfClient({ gatewayUrl: 'http://127.0.0.1:3000' });
const quote = await client.getLiveQuote('USDC', 'pro-monthly', 'trenchscanner');
console.log(quote.status, quote.inputAmountFormatted);
```

The plan is an example fixture. See [subscription/client.ts](src/subscription/client.ts) and [subscription/types.ts](src/subscription/types.ts) for signatures. The guide documents session, preparation and submission contracts. Full SDK/wallet integration is not established by the offline tests or E01.

## Compatibility surfaces

The legacy `GASdf` class, React hooks and Pinocchio vault instruction are still exported. The generic routes expected by the old class are not exposed in that form by the current gateway. These exports are candidates for deprecation, not removed; do not build new integrations on them without verifying compatibility. Historical examples in `examples/` and the [previous SDK README](https://github.com/zeyxx/GASdf/blob/f9abaae0e8d51846d9e2a224de0185bebcfdfac4/packages/sdk/README.md) are retained for provenance.

The standalone `sdk` branch is a version 2.0.0 distribution snapshot. Verify release provenance, package contents and license before installation; this document does not assert the npm registry version or remove an existing distribution.

## Economics and testing

Use the gateway's checkout registry and [TOKENOMICS](../../docs/TOKENOMICS.md). Golden Ratio, holder tiers and K-Score are superseded; they are not active pricing mechanisms.

Offline test evidence is revision-specific; see [ROADMAP](../../docs/ROADMAP.md). No live financial pilot is established by this SDK description.

## License

See the repository [LICENSE](../../LICENSE) for MIT with Commons Clause and the additional Paid Product condition.
