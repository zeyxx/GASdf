# GASdf Consumer Integration Guide

> Source-level checkout contract, not a production onboarding authorization. The configured historical ingress was `https://gasdf.talaria.build`; availability, deployed revision and merchant adoption are unverified. See [ROADMAP](ROADMAP.md). Use an explicitly authorized isolated gateway for development.

## 1. Consumer responsibilities

The consumer owns the offer, price, wallet interface and entitlement. GASdf coordinates a settlement under execution policy. The intended atomic swap/burn path uses Jupiter, SPL and an external Kora fee payer. Do not grant access solely on HTTP success or retry an ambiguous submission as a new obligation. The complete checkout, finality and business uniqueness have not passed the current gate.

Paid-product integrations require permission under [LICENSE](../LICENSE). The following examples describe source contracts; they do not imply a partnership or grant.

## 2. SDK and registry

The canonical source package is `gasdf-sdk` in [packages/sdk](../packages/sdk), with checkout export `GasdfClient`. Verify the package build/release and its version before installation. The branch `sdk` is an older standalone 2.0.0 distribution, not the current source. It is retained pending consumer inventory.

The checkout SDK accepts `'USDC' | 'SOL' | 'USDT'`; the [registry](../contracts/subscription-reference/fixtures/payment-tokens.json) is loaded by the gateway. The [plan fixture](../contracts/subscription-reference/fixtures/plans.json) contains example identifiers, not accepted commercial offers:

| appId | planId | Fixture target ASDF | Duration |
| --- | --- | ---: | --- |
| trenchscanner | pro-monthly | 30,000 | 30 days |
| cultscreener | cultify-12h | 5,000 | 12 hours |
| cultscreener | holder-behavior-12h | 10,000 | 12 hours |

## 3. Source-level quote example

```ts
import { GasdfClient } from 'gasdf-sdk';

const client = new GasdfClient({
  gatewayUrl: 'http://127.0.0.1:3000',
  timeoutMs: 15000,
});
const quote = await client.getLiveQuote('USDC', 'pro-monthly', 'trenchscanner');
if (quote.status !== 'valid') throw new Error('Quote unavailable');
console.log(quote.inputAmountFormatted, quote.validUntil, quote.ttlSeconds);
```

Requires a separately configured test gateway. The quote returns price impact, input/target amounts, quote time and expiry. Default live quote lifetime is 60 seconds; session lifetime is distinct. Do not treat a displayed quote as a binding commercial obligation or settlement proof.

## 4. Checkout interface

The following methods and fields are defined in [client.ts](../packages/sdk/src/subscription/client.ts) and [types.ts](../packages/sdk/src/subscription/types.ts). Mutating methods are listed as a contract, not as a live execution recipe.

| SDK method | HTTP path under /subscription | Result |
| --- | --- | --- |
| getLiveQuote(token, planId, appId) | GET /quote/live | LiveQuote |
| createSession(appId, planId, buyerPubkey) | POST /sessions | SubscriptionSession |
| prepareAtomicSubscription(sessionId, inputToken) | POST /sessions/:sessionId/prepare-tx | PreparedAtomicTx, base64WireTx |
| submitAtomicSubscription(sessionId, base64SignedTx) | POST /sessions/:sessionId/submit-tx | SettlementReceipt |
| executeOneClickSubscription(params) | Composes create, prepare, wallet sign and submit | SettlementReceipt |

The wallet-standard-shaped signer consumes transaction bytes and returns signed transaction bytes. The convenience method currently supplies a mainnet chain identifier; do not assume the unmodified path is appropriate for localnet. The declared receipt includes status, sessionId, txSignature and explorerUrl; verify actual response contracts and independently reconcile before activation.

## 5. Integration gates

- Test amount, mint, wallet authorization, fee payer, quote expiration and failure cases.
- Verify the intended atomic swap/burn and conditional rent recovery against the actual execution policy.
- Test unique settlement, interruption recovery and finality; maintain merchant-side entitlement deduplication.
- Test the SDK release, wallet flow and HTTP compatibility; obtain merchant authorization before a real integration.

TrenchScanner/CultScreener/HolDex examples are candidate integrations. The previous guide's snippets and proposed consumer claim paths are preserved in the [historical revision](https://github.com/zeyxx/GASdf/blob/f9abaae0e8d51846d9e2a224de0185bebcfdfac4/docs/INTEGRATION_GUIDE.md), not asserted as runnable or accepted. The previously referenced consumer verification script is absent from the current tree; use evidence in GAS0 rather than an invented script path.
