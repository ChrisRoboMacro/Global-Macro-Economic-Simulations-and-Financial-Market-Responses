# Units & Conventions (Version v1.1 / Engine v6.401)

These files are impulse responses versus a model baseline, not forecasts and not market data. The solver is not included.

## Frozen Signs & Definitions

- **`RER`** (Real exchange rate): **increase = real depreciation** (home currency weaker, more competitive); **decrease = real appreciation**.
- **`NEER`** (Nominal effective exchange rate): **BIS sign — increase = nominal appreciation** (home currency stronger); **decrease = nominal depreciation** (opposite sign from `RER`).
- **`USD`** (Bilateral real exchange rate vs USD): `RER_i - RER_US` (**increase = home currency weaker vs USD**). For `US`, `USD` is identically `0.0` (n/a — the US cannot be measured against itself).
- **`r`** (Real Policy Rate): **annualized ex-post real policy rate deviation**, computed as `r = i - 4 * pi_cpi` (`pp_dev`, annualized). *(Fixed in v1.1; v1.0 exported the solver's internal quarterly nominal rate `shadow_ann / 4`.)*
- **`CPI_3yr_pp`**: sum of quarterly `pi_cpi` over Q1–Q12 (percentage points). Not an annualized rate and not the CPI peak.
- **`lending_spread`**: non-negative credit-spread deviation (`>= 0` floor under benign shocks).
- **Country codes**: `UK` is used for United Kingdom (matching the solver's internal 30-country panel; equivalent to ISO 3166-1 alpha-2 `GB`).

## Derived / Post-Processed Series Transparency

Several financial-market series in the 47-series Layer A schema are deterministic post-processing transforms on the solved core paths (so AI labs and fine-tuners know which series carry independent structural dynamics vs. accounting/duration identities):

- **Tenor bond prices** (`Q_B_*`, `pct_dev_from_baseline`): modified-duration approximation `ΔP/P ≈ -D × Δy` (clipped at crisis caps):
  - `Q_B_3m = -0.25 * y3m`, `Q_B_2y = -1.90 * y2`, `Q_B_5y = -4.50 * y5`, `Q_B = -6.20 * y7` (7Y), `Q_B_10y = -8.20 * y10`, `Q_B_30y = -18.0 * y30`.
- **Domestic inflation (`pi`)**: `0.70 * pi_cpi` core domestic-share proxy in `v6.401` post-processing.
- **Global series (8)**: `vix`, `P_energy`, `P_metals`, `P_food`, `P_gas`, `P_copper`, `P_wheat`, `P_gold` are global paths (identical across all 30 countries within a simulation) and are reported in **levels**, not deviations.
- **Note for LLM SFT**: `sft_train.jsonl` and `sft_eval.jsonl` (`irf_core_predict` task) intentionally target the **15 non-redundant core series** at 2-decimal precision (`Y, C, I, N, unemployment, pi_cpi, i, r, y2, y10, equity, P_H, RER, NEER, B`) to avoid wasting token capacity on deterministic duration multiples and 6-decimal float noise.

## Series (47)

| Key | Name | Unit |
|---|---|---|
| `Y` | GDP | `pct_dev_from_baseline` |
| `C` | Consumption | `pct_dev_from_baseline` |
| `pi_cpi` | CPI Inflation (quarterly) | `pp_dev` |
| `i` | Policy Rate (annualized) | `pp_dev` |
| `RER` | Real Exchange Rate (+ = depreciation) | `pct_dev_from_baseline` |
| `P_H` | House Prices | `pct_dev_from_baseline` |
| `Q_B` | Bond Price (7Y, derived -6.2*y7) | `pct_dev_from_baseline` |
| `equity` | Equity Index | `pct_dev_from_baseline` |
| `y2` | Govt 2Y Yield (annualized) | `pp_dev` |
| `y5` | Govt 5Y Yield (annualized) | `pp_dev` |
| `y10` | Govt 10Y Yield (annualized) | `pp_dev` |
| `N` | Employment | `pct_dev_from_baseline` |
| `w` | Real Wages | `pct_dev_from_baseline` |
| `I` | Investment | `pct_dev_from_baseline` |
| `K` | Capital Stock | `pct_dev_from_baseline` |
| `Q` | Tobin's Q | `pct_dev_from_baseline` |
| `G` | Gov Spending | `pct_dev_from_baseline` |
| `B` | Gov Debt (pp of annual baseline GDP) | `pct_dev_from_baseline` |
| `NX` | Net Exports | `pct_dev_from_baseline` |
| `pi` | Domestic Inflation (core proxy 0.70*pi_cpi) | `pp_dev` |
| `mc` | Marginal Cost | `pct_dev_from_baseline` |
| `unemployment` | Unemployment Rate | `pp_dev` |
| `credit_supply` | Bank Credit | `pct_dev_from_baseline` |
| `lending_spread` | Credit Spread (non-negative floor) | `pp_dev` |
| `gdp_services` | Services GDP | `pct_dev_from_baseline` |
| `gdp_manufacturing` | Manufacturing GDP | `pct_dev_from_baseline` |
| `r` | Real Policy Rate (annualized, i - 4*pi_cpi) | `pp_dev` |
| `bank_equity` | Bank Equity | `pct_dev_from_baseline` |
| `vix` | VIX | `index_level` |
| `y3m` | Govt 3M Yield (annualized) | `pp_dev` |
| `y7` | Govt 7Y Yield (annualized) | `pp_dev` |
| `y30` | Govt 30Y Yield (annualized) | `pp_dev` |
| `Q_B_3m` | Bond Price 3M (derived -0.25*y3m) | `pct_dev_from_baseline` |
| `Q_B_2y` | Bond Price 2Y (derived -1.90*y2) | `pct_dev_from_baseline` |
| `Q_B_5y` | Bond Price 5Y (derived -4.50*y5) | `pct_dev_from_baseline` |
| `Q_B_10y` | Bond Price 10Y (derived -8.20*y10) | `pct_dev_from_baseline` |
| `Q_B_30y` | Bond Price 30Y (derived -18.0*y30) | `pct_dev_from_baseline` |
| `NEER` | NEER (+ = appreciation, BIS sign) | `pct_dev_from_baseline` |
| `USD` | Bilateral vs USD (+ = weaker vs USD; 0 for US) | `pct_dev_from_baseline` |
| `P_energy` | Energy Price | `USD/bbl (level)` |
| `P_metals` | Metals Price | `index (level)` |
| `P_food` | Food Price | `index (level)` |
| `P_gas` | Gas Price | `USD/mmBtu (level)` |
| `P_copper` | Copper Price | `index (level)` |
| `P_wheat` | Wheat Price | `index (level)` |
| `P_gold` | Gold Price | `USD/oz (level)` |
| `debt_gdp` | Debt-to-GDP Ratio Deviation | `pp_dev` |

## Shock Inputs (Active Treatment Only; v6.401 Target-Path Profiles)

| Field | Unit | Neutral / Held Fixed | v6.401 Path Profile |
|---|---|---|---|
| `monetary` | bp deviation by ISO2 | `{}` | Linear ramp Q1–Q4 to target, hold Q4–Q8, decay `0.85^(q-7)` |
| `oil` | USD/bbl level | `80.0` | Hold Q1–Q4 at target level, decay excess `0.90^(q-3)` |
| `metals` | supply fraction | `0.0` | AR(1) supply disruption |
| `housing` | price-level fraction by ISO2 | `{}` | Linear ramp Q1–Q6 to target, hold Q6–Q7, decay `0.92^(q-6)` |
| `fiscal` | GDP fraction by ISO2 | `{}` | Ramp Q1–Q4, decay from Q9 |
| `tfp` | fraction by ISO2 | `{}` | 12Q ramp |
| `risk_premium` | bp | `0.0` | Global risk-aversion impulse |
| `vix` | index level | `15.0` (active if `> 16`) | Peak at target in Q1, decay `exp(-0.25*t)` |
| `bank_equity` | fraction by ISO2 | `{}` | Banking capital shock |
| `equity` | price fraction by ISO2 | `{}` | Direct valuation shock |
| `sovereign_spread` | bp by ISO2 | `{}` | Decay `0.97^t` |
| `bilateral_tariffs` | list of `{origin, target, rate}` (0–0.60) | `[]` | Persistent bilateral tariff wedge |

There is **no** `DXY`, `gold`, `unemployment`, or `GDP-target` input lever.
