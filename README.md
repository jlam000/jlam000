### Dr. Tsz Leung Lam
**Independent Derivatives Researcher · Hong Kong** · [jlam000.github.io](https://jlam000.github.io)  
*FICC & Crypto Market Microstructure · Covered Interest Parity · Digital Options & Tail Risk · PoS & DEX Economics*

---

#### Working Papers & Replication Packages
| Title | Venue | Code & Data | Key Empirical Finding |
|---|---|---|---|
| **On-Chain Banking Without Central Banks: Credit Utilization Kinks, Competition, and Multi-Issuer Stablecoin Transmission on Solana** | Working Paper (Dec 2026) | [`solana-credit-stablecoins`](https://github.com/jlam000/solana-credit-stablecoins) | Across `1,167` days (`$12.85B` stablecoins), Kamino debt share fell `90.11% → 48.62%` as Jupiter Lend scaled to `44.19%`; excess spreads kink `+1.08 pp` above `45%` util ($t = +2.25$) and compress `-6.57 bps/pp` under competition ($t = -3.69$). |
| **24/7 Tokenized Equities on Solana (`xStocks`) vs. Nasdaq/NYSE** | Live Collector (Dec 2026) | [`solana-tokenized-equities`](https://github.com/jlam000/solana-tokenized-equities) | Automated hourly GitHub Actions collector archiving `13` liquid `xStocks` Raydium/Orca pools (`SPYx`, `QQQx`, `TSLAx`, `NVDAx`, `AAPLx`, `MSTRx`, etc.) against Yahoo regular/extended equity quotes. |
| **Leverage Crowding, Deleveraging Cascades, and Tail-Risk Margining in Cryptocurrency Perpetual Futures** | Working Paper (Dec 2026) | [`perp-tail-risk-engine`](https://github.com/jlam000/perp-tail-risk-engine) | Across `12,906` 8h bars (`6` perps), OI velocity predicts 5m OI flushes ($t = +7.62$) and cascades (`Logit` $z = +2.69$); Crowding-HAR FHS halves Kupiec `LR` ($82.8 \to 44.2$) and raises cascade protection to `82.0%`. |
| **Who Captures the On-Chain Rent? Fat Protocols vs. Thin Apps Across \$3.4 Trillion in Solana Execution-Stack Flows** | Working Paper (Dec 2026) | [`solana-dex-rent-capture`](https://github.com/jlam000/solana-dex-rent-capture) | Over `1,085` days (`$3.397T` DEX vol), pools + launchpads + front-ends captured `$10.00B` vs. `$1.57B` Solana L1 (`11.09x` in `2026`); Prop AMMs (`41.16%` share) compress pool take rates (`-0.456 bps/pp`) and MEV (`-0.172 bps/pp`). |
| **Validator Consolidation, MEV Rents, and Protocol Cost Shocks: Econometric Evidence from 608,157 Solana Epoch-Validator Observations** | Working Paper (Dec 2026) | [`solana-validator-economics`](https://github.com/jlam000/solana-validator-economics) | Active validators fell **64.9%** (`1,949 → 685`) across `559` epochs while HHI rose (`78.5 → 104.8`). Alpenglow's `0.80 SOL` VAT cut small-validator loss share by `-32.54 pp` ($t = -16.74$); BAM (`41.5%` stake) boosts delegator yield ($t = +11.13$). |
| **Staking-Adjusted Covered Interest Parity on Solana: Validator Yields, Perpetual Carry, and Dated Futures Basis** | SSRN Working Paper (Dec 2026) | [`solana-staking-cip`](https://github.com/jlam000/solana-staking-cip) | Unstaked CIP fails by `-3.97%` p.a. ($p = 1.52 \times 10^{-9}$); `Save USDC` passes 1-for-1 into dated/perp carry ($\beta = +0.972, R^2 = 0.412$), `JitoSOL` pulls basis down ($\beta = -1.856$); `BNSOL` de-pegged `-228.5 bps` on Oct 10. |
| **Do Prediction Markets Price Digital Options Efficiently? Evidence from Polymarket, Deribit, and CME Fed Funds Futures** | SSRN Working Paper (Dec 2026) | [`polymarket-digital-options`](https://github.com/jlam000/polymarket-digital-options) | Breeden-Litzenberger skew adjustment halves error (0.575% MAE); significant favourite-longshot bias (+0.49% / -0.52%, $p < 0.0001$); Jan 2027 FOMC tracks CME `ZQ` at $r = 0.9403$. |
| **Funding-Rate Dispersion and Basis Dynamics Across Centralised and On-Chain Perpetual Futures: Evidence from Solana** | SSRN Working Paper (Dec 2026) | [`solana-perp-funding-econometrics`](https://github.com/jlam000/solana-perp-funding-econometrics) | Drift–CEX funding spread mean-reverts with a 7.4h half-life around a +6.77% p.a. premium; CEX dispersion (4.93% p.a.) decays too fast to clear two-leg taker fees. |

---

#### Core Research Stack
`Python` · `pandas` · `statsmodels` · `scipy` · `pytest` · Option Skew, CIP, PoS/MEV Econometrics, Tail-Risk Margining & On-Chain Data Plumbing
