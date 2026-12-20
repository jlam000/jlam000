### Dr. Tsz Leung Lam
**Independent Derivatives Researcher · Hong Kong** · [jlam000.github.io](https://jlam000.github.io)  
*FICC & Crypto Market Microstructure · Covered Interest Parity · Digital Options & Skew*

---

#### Working Papers & Replication Packages
| Title | Venue | Code & Data | Key Empirical Finding |
|---|---|---|---|
| **Staking-Adjusted Covered Interest Parity on Solana: Validator Yields, Perpetual Carry, and Dated Futures Basis** | SSRN Working Paper (Dec 2026) | [`solana-staking-cip`](https://github.com/jlam000/solana-staking-cip) | Unstaked CIP fails by `-3.97%` p.a. ($p = 1.52 \times 10^{-9}$); `Save USDC` passes 1-for-1 into dated/perp carry ($\beta = +0.972, R^2 = 0.412$), `JitoSOL` pulls basis down ($\beta = -1.856$); `BNSOL` de-pegged `-228.5 bps` on Oct 10. |
| **Do Prediction Markets Price Digital Options Efficiently? Evidence from Polymarket, Deribit, and CME Fed Funds Futures** | SSRN Working Paper (Dec 2026) | [`polymarket-digital-options`](https://github.com/jlam000/polymarket-digital-options) | Breeden-Litzenberger skew adjustment halves error (0.575% MAE); significant favourite-longshot bias (+0.49% / -0.52%, $p < 0.0001$); Jan 2027 FOMC tracks CME `ZQ` at $r = 0.9403$. |
| **Funding-Rate Dispersion and Basis Dynamics Across Centralised and On-Chain Perpetual Futures: Evidence from Solana** | SSRN Working Paper (Dec 2026) | [`solana-perp-funding-econometrics`](https://github.com/jlam000/solana-perp-funding-econometrics) | Drift–CEX funding spread mean-reverts with a 7.4h half-life around a +6.77% p.a. premium; CEX dispersion (4.93% p.a.) decays too fast to clear two-leg taker fees. |

---

#### Core Research Stack
`Python` · `pandas` · `statsmodels` · `scipy` · `pytest` · Option Skew, CIP & CEX/On-Chain Data Plumbing
