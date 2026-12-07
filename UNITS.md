# Units & Conventions (Sample v2.0 / Global Macro Model v8.0)

Generated natively by **Global Macro Model v8.0** (`global_macro_v8.0`). Model-Mode paths are impulse responses versus steady-state baseline; Live-Mode splits anchor shocks to real-world macroeconomic starting conditions. Neither constitutes investment advice. The proprietary solver is not included.

## Frozen Signs & Model v8.0 Definitions

- **`RER`** (Real exchange rate): **increase = real depreciation** (home currency weaker, more competitive); **decrease = real appreciation**.
- **`NEER`** (Nominal effective exchange rate): **BIS sign — increase = nominal appreciation** (home currency stronger); opposite sign from `RER`.
- **`USD`** (Bilateral vs USD): **increase = home currency weaker vs USD**. Identically `0.0` for `US`.
- **`pi`** (Domestic Inflation): **Genuine structural domestic Phillips-curve inflation** (quarterly `pp_dev`), distinct from headline `pi_cpi` which incorporates import, tariff, energy, and housing pass-through.
- **`r`** (Real Policy Rate): **Annualized ex-post real policy rate deviation** (`r = i - 4 * pi_cpi`, `pp_dev`).
- **`CPI_3yr_pp`**: cumulative quarterly `pi_cpi` over Q1–Q12 (percentage points).
- **`lending_spread`**: non-negative credit-spread deviation (`>= 0` floor).
- **Euro Area Monetary Union (`EA`):** `DE`, `FR`, `IT`, `ES`, and `NL` share a unified ECB policy rate (`i`) and identical nominal `USD` bilateral exchange rate, while retaining country-specific inflation differentials, real exchange rates, fiscal balances, and sovereign spreads.
- **Exact National-Accounts Closure:** Real expenditure components (`C`, `I`, `G`, `NX`) reconcile identically to real GDP (`Y`) at every country and quarter.
- **Country codes**: `UK` = United Kingdom (equivalent to ISO 3166-1 alpha-2 `GB`).

## Core Output Structure

- **Global series (8):** `vix`, `P_energy`, `P_metals`, `P_food`, `P_gas`, `P_copper`, `P_wheat`, `P_gold` are shared across all 30 countries per simulation and reported in **levels**.
- **Compact SFT / RLVR Target Set (16 Core Series):** `sft_*.jsonl` and `rlvr_*.jsonl` target `Y, C, I, N, unemployment, pi_cpi, pi, i, r, y2, y10, equity, P_H, RER, NEER, B` at 2-decimal precision over Q1, Q4, Q8, Q12, Q20.
- **Live-Mode Conditional Tasks (`live_sft_*.jsonl` / `live_rlvr_*.jsonl`):** Condition shocks on real-world starting levels (policy rate, CPI, unemployment, yields, spreads, FX, commodities) and score both anchored forecast levels and net impulse deltas.

## Series (47)

| Key | Name | Unit | Type |
|---|---|---|---|
| `Y` | GDP | `pct_dev_from_baseline` | structural |
| `C` | Consumption | `pct_dev_from_baseline` | structural |
| `pi_cpi` | CPI Inflation (quarterly) | `pp_dev` | structural |
| `i` | Policy Rate (annualized) | `pp_dev` | structural |
| `RER` | Real Exchange Rate (+ = depreciation) | `pct_dev_from_baseline` | structural |
| `P_H` | House Prices | `pct_dev_from_baseline` | structural |
| `Q_B` | Bond Price (7Y, derived -6.2*y7) | `pct_dev_from_baseline` | derived |
| `equity` | Equity Index | `pct_dev_from_baseline` | structural |
| `y2` | Govt 2Y Yield (annualized) | `pp_dev` | structural |
| `y5` | Govt 5Y Yield (annualized) | `pp_dev` | structural |
| `y10` | Govt 10Y Yield (annualized) | `pp_dev` | structural |
| `N` | Employment | `pct_dev_from_baseline` | structural |
| `w` | Real Wages | `pct_dev_from_baseline` | structural |
| `I` | Investment | `pct_dev_from_baseline` | structural |
| `K` | Capital Stock | `pct_dev_from_baseline` | structural |
| `Q` | Tobin's Q | `pct_dev_from_baseline` | structural |
| `G` | Gov Spending | `pct_dev_from_baseline` | structural |
| `B` | Gov Debt (pp of annual baseline GDP) | `pct_dev_from_baseline` | structural |
| `NX` | Net Exports | `pct_dev_from_baseline` | structural |
| `pi` | Domestic Inflation (structural Phillips curve, quarterly) | `pp_dev` | structural |
| `mc` | Marginal Cost | `pct_dev_from_baseline` | structural |
| `unemployment` | Unemployment Rate | `pp_dev` | structural |
| `credit_supply` | Bank Credit | `pct_dev_from_baseline` | structural |
| `lending_spread` | Credit Spread (non-negative floor) | `pp_dev` | structural |
| `gdp_services` | Services GDP | `pct_dev_from_baseline` | structural |
| `gdp_manufacturing` | Manufacturing GDP | `pct_dev_from_baseline` | structural |
| `r` | Real Policy Rate (annualized, i - 4*pi_cpi) | `pp_dev` | structural |
| `bank_equity` | Bank Equity | `pct_dev_from_baseline` | structural |
| `vix` | VIX | `index_level` | structural |
| `y3m` | Govt 3M Yield (annualized) | `pp_dev` | structural |
| `y7` | Govt 7Y Yield (annualized) | `pp_dev` | structural |
| `y30` | Govt 30Y Yield (annualized) | `pp_dev` | structural |
| `Q_B_3m` | Bond Price 3M (derived -0.25*y3m) | `pct_dev_from_baseline` | derived |
| `Q_B_2y` | Bond Price 2Y (derived -1.90*y2) | `pct_dev_from_baseline` | derived |
| `Q_B_5y` | Bond Price 5Y (derived -4.50*y5) | `pct_dev_from_baseline` | derived |
| `Q_B_10y` | Bond Price 10Y (derived -8.20*y10) | `pct_dev_from_baseline` | derived |
| `Q_B_30y` | Bond Price 30Y (derived -18.0*y30) | `pct_dev_from_baseline` | derived |
| `NEER` | NEER (+ = appreciation, BIS sign) | `pct_dev_from_baseline` | structural |
| `USD` | Bilateral vs USD (+ = weaker vs USD; 0 for US) | `pct_dev_from_baseline` | structural |
| `P_energy` | Energy Price | `USD/bbl (level)` | structural |
| `P_metals` | Metals Price | `index (level)` | structural |
| `P_food` | Food Price | `index (level)` | structural |
| `P_gas` | Gas Price | `USD/mmBtu (level)` | structural |
| `P_copper` | Copper Price | `index (level)` | structural |
| `P_wheat` | Wheat Price | `index (level)` | structural |
| `P_gold` | Gold Price | `USD/oz (level)` | structural |
| `debt_gdp` | Debt-to-GDP Ratio Deviation | `pp_dev` | structural |

## Supported Structural Shock Families (17)

| Field | Unit | Neutral / Held Fixed | Economic Profile |
|---|---|---|---|
| `monetary` | bp deviation by ISO2 (or `EA`/`ECB`) | `{}` | Gradual policy ramp, hold, and mean reversion |
| `oil` | USD/bbl level | `80.0` | Sustained energy shock with endogenous producer supply response |
| `metals` | supply fraction | `0.0` | Persistent industrial metals supply disruption |
| `housing` | fraction by ISO2 | `{}` | Multi-quarter housing valuation cycle & collateral channel |
| `fiscal` | GDP fraction by ISO2 | `{}` | Multi-quarter fiscal impulse and gradual consolidation |
| `tfp` | fraction by ISO2 | `{}` | Persistent total factor productivity shift |
| `risk_premium` | bp | `0.0` | Global risk-aversion and financial-conditions tightening |
| `vix` | index level | `15.0` | Volatility spike with safe-haven flight-to-quality vs EM risk-off |
| `bank_equity` | fraction by ISO2 | `{}` | Banking capital impairment and nonlinear credit crunch |
| `equity` | fraction by ISO2 | `{}` | Equity valuation shock and wealth / Tobin-Q channel |
| `sovereign_spread` | bp by ISO2 | `{}` | Sovereign risk widening and sovereign-bank nexus |
| `bilateral_tariffs` | list of `{origin, target, rate}` | `[]` | Persistent bilateral trade tariff wedge |
| `ai_capex` | GDP investment fraction by ISO2 | `{}` | **NEW v8.0:** AI / data-center investment boom with lagged productivity & power/metals demand |
| `qe_qt` | CB balance sheet / GDP fraction | `{}` | **NEW v8.0:** Preferred-habitat duration supply / term-premia shift |
| `labor_supply` | labor force fraction by ISO2 | `{}` | **NEW v8.0:** Disinflationary potential-output & labor-force expansion/contraction |
| `supply_chain` | GSCPI std. deviations | `0.0` | **NEW v8.0:** Global shipping & bottleneck cost-push stagflation shock |
| `carbon_tax` | USD / ton CO2 by ISO2 | `{}` | **NEW v8.0:** Energy-cost transition and green-investment reallocation shock |

Invalid endogenous target levers (`DXY`, `gold`, `unemployment`, `GDP-target`) are rejected explicitly by the shock compiler.
