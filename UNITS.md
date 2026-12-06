# Units & Conventions (Sample v1.2 / Global Macro Model v7.0)

Generated natively by **Global Macro Model v7.0** (`global_macro_v7`). Paths are impulse responses versus model baseline, not forecasts and not market data. The solver is not included.

## Frozen Signs & Model v7 Definitions

- **`RER`** (Real exchange rate): **increase = real depreciation** (home currency weaker, more competitive); **decrease = real appreciation**.
- **`NEER`** (Nominal effective exchange rate): **BIS sign — increase = nominal appreciation** (home currency stronger); opposite sign from `RER`.
- **`USD`** (Bilateral vs USD): `RER_i - RER_US` (**increase = home weaker vs USD**). Identically `0.0` for `US` (n/a).
- **`pi`** (Domestic Inflation): **Genuine structural domestic Phillips-curve inflation** from `_price_stack` (quarterly `pp_dev`), distinct from headline `pi_cpi` which adds import, tariff, energy, and rent pass-through. *(Upgraded natively in Model v7.0; v6.4/v6.401 exported a `0.70 * pi_cpi` proxy.)*
- **`r`** (Real Policy Rate): **Annualized ex-post real policy rate deviation** (`r = i - 4 * pi_cpi`, `pp_dev`), computed natively by Model v7.0.
- **`CPI_3yr_pp`**: sum of quarterly `pi_cpi` over Q1–Q12 (percentage points).
- **`lending_spread`**: non-negative credit-spread deviation (`>= 0` floor).
- **Country codes**: `UK` = United Kingdom (equivalent to ISO 3166-1 alpha-2 `GB`).

## Derived Post-Processing Identities

- **Tenor bond prices** (`Q_B_*`, `pct_dev_from_baseline`): modified-duration approximation `ΔP/P ≈ -D × Δy` (with crisis clips):
  - `Q_B_3m = -0.25 * y3m`, `Q_B_2y = -1.90 * y2`, `Q_B_5y = -4.50 * y5`, `Q_B = -6.20 * y7`, `Q_B_10y = -8.20 * y10`, `Q_B_30y = -18.0 * y30`.
- **Global series (8)**: `vix`, `P_energy`, `P_metals`, `P_food`, `P_gas`, `P_copper`, `P_wheat`, `P_gold` are identical across all 30 countries per simulation and are reported in **levels**.
- **Compact SFT / RLVR Target Set (16 Core Series):** `sft_*.jsonl` and `rlvr_*.jsonl` target `Y, C, I, N, unemployment, pi_cpi, pi, i, r, y2, y10, equity, P_H, RER, NEER, B` at 2-decimal precision over Q1, Q4, Q8, Q12, Q20 (eliminating deterministic duration-multiple bloat).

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

## Shock Inputs (Active Treatment Only; Model v7 Target-Path Compiler)

| Field | Unit | Neutral / Held Fixed | v7 Path Profile |
|---|---|---|---|
| `monetary` | bp deviation by ISO2 | `{}` | Ramp Q1–Q4, hold Q4–Q8, decay `0.85^(q-7)` |
| `oil` | USD/bbl level | `80.0` | Hold Q1–Q4 at target, decay excess `0.90^(q-3)` |
| `metals` | supply fraction | `0.0` | AR(1) supply disruption |
| `housing` | fraction by ISO2 | `{}` | Ramp Q1–Q6, hold Q6–Q7, decay `0.92^(q-6)` |
| `fiscal` | GDP fraction by ISO2 | `{}` | Ramp Q1–Q4, decay from Q9 |
| `tfp` | fraction by ISO2 | `{}` | 12Q ramp |
| `risk_premium` | bp | `0.0` | Global risk-aversion impulse |
| `vix` | index level | `15.0` (active if `> 16`) | Peak at target Q1, decay `exp(-0.25*t)` |
| `bank_equity` | fraction by ISO2 | `{}` | Banking capital shock |
| `equity` | fraction by ISO2 | `{}` | Valuation shock decaying `0.88^t` |
| `sovereign_spread` | bp by ISO2 | `{}` | Decay `0.97^t` |
| `bilateral_tariffs` | list of `{origin, target, rate}` (0–0.60) | `[]` | Persistent bilateral tariff wedge |

There is **no** `DXY`, `gold`, `unemployment`, or `GDP-target` input lever (the v7 compiler rejects them explicitly).
