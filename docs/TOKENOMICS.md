# GASdf service tokenomics

> Economic reference from the November 5 cleanup, not a verified runtime tariff or proof of profitability. GAS0 does not authorize a new tariff, treasury allocation, funding mechanism or burn operation. The historical PRD/AGENTS markup statement (2.0x, 5,000 lamport network fee) was inconsistent with the formula below; no choice of effective production tariff is inferred.

## Accounting boundary

Record separately: merchant consideration (including an ASDF burn where the offer calls for it), network fee, priority fee, rent advanced/recovered, GASdf service revenue retained, sponsor funding and operating costs. A merchant burn is not automatically GASdf revenue. Sustainability remains unknown until retained revenue and actual costs are demonstrated. E01 used synthetic tokens and free/mock pricing; the observed local network fee is not a tariff.


Flat fee model. No tiers, no rewards, no yield gate, no golden ratio split.
The burn worker burns 100% of received $ASDF directly. All amounts append-only
in the cost ledger.

## 1. Fee model

Hybrid fee per sponsored transaction: base + compute units + priority fee.
No negotiation, no tiers, no scores.

```
fee = BASE_FEE_LAMPORTS
    + CU_PRICE_PER_KCU_LAMPORTS * ceil(min(requestedCU, CU_CAP) / 1000)
    + priorityFeeLamports
```

- `BASE_FEE_LAMPORTS`: 50000
- `CU_PRICE_PER_KCU_LAMPORTS`: 100 (per 1000 CU)
- `CU_CAP`: 1400000 CU (transactions above the cap are refused)
- Priority fee: Helius estimate (fallback 1000 µCU per CU)
- Quote TTL: 60s (`QUOTE_TTL_SECONDS`)

Slippage quote→swap is paid by the user. ATA rents are measured service costs.

## 2. Burn

The previous economic design describes a 60s burn cycle (distributed lock, 120s TTL). The following is the intended behavior; automatic runtime execution has not been verified:

1. Checks $ASDF balance in the treasury ATA. If > 0, burns 100% directly.
2. Checks stablecoin balances (USDC, USDT, PYUSD). If >= $5.00, swaps to
   $ASDF via Jupiter, then burns.
3. Minimum burn threshold: $5.00 (5_000_000 base units for 6-decimal tokens).

No split. No treasury reserve from burns. All received $ASDF is burned.

Burn proof recorded per cycle: signature, amount, method, network.

## 3. Accepted tokens

The historical economic model listed USDC, USDT, PYUSD, SOL, WSOL and $ASDF and contemplated HolDex expansion. This is not the current checkout acceptance list. The source checkout registry loaded by the gateway lists SOL, USDC and USDT; consult [payment-tokens.json](../contracts/subscription-reference/fixtures/payment-tokens.json) and [ARCHITECTURE](ARCHITECTURE.md). No expansion is authorized here.

No K-score, no tiers, no conviction gating. Whitelist only.

## 4. Token

- Mint: `9zB5wRarXMj86MymwLumSKA1Dx35zPqqKfcZtK1Spump`
- Symbol on-chain: `asdfasdfa` (short name: `$ASDF`)
- Decimals: 6
- Origin: pump.fun (not mintable)
- ~15% already burned via creator fees

## 5. Previously documented constants (not a runtime read-back)

| Constant | Value | Source |
|----------|-------|--------|
| Default live quote TTL | 60s | `relay-gateway/src/domain/quote/decision.ts`; distinct from session TTL |
| Burn threshold | $5.00 | `relay-gateway/src/burn/batch-burn.ts` (5_000_000 base units) |
| Burn interval | 60s | `relay-gateway/src/burn/batch-burn.ts` |
| Base fee | 50000 lamports | `config.BASE_FEE_LAMPORTS` |
| CU price | 100 lamports / 1000 CU | `config.CU_PRICE_PER_KCU_LAMPORTS` |
| CU cap | 1400000 CU | `config.CU_CAP` |
| Jito tip min | 0.0002 SOL | `JITO_TIP_LAMPORTS` |
| Max tx size | 1232 bytes | `MAX_TX_SIZE` |

## 6. What is NOT implemented

- Golden ratio split (removed from code and on-chain program)
- Tier system (DIAMOND/PLATINUM/GOLD/etc. — dead code, removed)
- K-score token gating (removed)
- Conviction gating (removed from ROADMAP)
- Yield gate / margin waterfall (never implemented)
- Cashback / revenue sharing (never implemented)
- Staking (never implemented)
- Rewards on holdings (never implemented)

These are superseded or unimplemented historical mechanisms, not active policy. Any reconsideration requires a demonstrated need and a new decision. The earlier cost and burn assumptions require verification; no economic implementation is changed by this reconciliation.
