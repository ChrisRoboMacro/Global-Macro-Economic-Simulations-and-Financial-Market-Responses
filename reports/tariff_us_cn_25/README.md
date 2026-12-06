# US-China tariffs 25% each way (Sample v1.2 / Global Macro Model v7.0)

**Split:** `eval` · **Engine:** `global_macro_v7` · **Series:** 47 (Q1–Q20)

**Formatted web report:** [https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/](https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/)

## Active ShockSpec

```json
{
  "bilateral_tariffs": [
    {
      "origin": "US",
      "target": "CN",
      "rate": 0.25
    },
    {
      "origin": "CN",
      "target": "US",
      "rate": 0.25
    }
  ]
}
```

## Charts

![GDP Peak Ranking](charts/gdp_peak_ranking.png)

![Top 4 GDP Paths](charts/top4_gdp_paths.png)

![3-Year CPI Ranking](charts/cpi_3yr_ranking.png)

## 30-Country Summary

| Country | GDP Peak | CPI 3yr | Dom. Infl. (pi) | Policy Rate | Real Rate (r) | Equity Peak | RER (+=depr.) |
|---|---|---|---|---|---|---|---|
| CN (China) | -0.51% (Q1) | +0.66 pp | -0.03 pp | -0.21 pp | -0.37 pp | -1.07% (Q1) | +0.17% |
| US (United States) | -0.33% (Q17) | +1.19 pp | +0.03 pp | +0.51 pp | -0.40 pp | -1.10% (Q16) | -0.70% |
| CA (Canada) | +0.19% (Q1) | -0.01 pp | +0.01 pp | +0.06 pp | +0.07 pp | +0.48% (Q1) | +0.09% |
| MX (Mexico) | +0.19% (Q1) | +0.04 pp | +0.01 pp | +0.02 pp | +0.01 pp | +0.34% (Q1) | +0.09% |
| MY (Malaysia) | +0.14% (Q1) | -0.01 pp | +0.01 pp | +0.03 pp | +0.03 pp | +0.38% (Q1) | +0.03% |
| TH (Thailand) | +0.12% (Q1) | -0.02 pp | +0.01 pp | +0.03 pp | +0.03 pp | +0.31% (Q1) | -0.04% |
| KR (South Korea) | +0.11% (Q1) | -0.00 pp | +0.01 pp | +0.03 pp | +0.03 pp | +0.28% (Q1) | -0.10% |
| CL (Chile) | +0.10% (Q1) | +0.01 pp | +0.01 pp | +0.01 pp | +0.01 pp | +0.23% (Q1) | +0.18% |
| SA (Saudi Arabia) | -0.10% (Q16) | -0.14 pp | -0.01 pp | +0.51 pp | +0.57 pp | -0.43% (Q15) | -0.38% |
| CH (Switzerland) | +0.09% (Q1) | -0.02 pp | +0.00 pp | +0.02 pp | +0.02 pp | +0.36% (Q1) | -0.05% |
| ZA (South Africa) | +0.07% (Q1) | -0.00 pp | +0.00 pp | +0.01 pp | -0.00 pp | +0.29% (Q1) | +0.14% |
| JP (Japan) | +0.06% (Q1) | -0.03 pp | -0.00 pp | -0.00 pp | +0.01 pp | +0.18% (Q2) | -0.08% |
| CO (Colombia) | +0.04% (Q1) | -0.02 pp | +0.00 pp | -0.01 pp | -0.01 pp | +0.08% (Q1) | +0.13% |
| IT (Italy) | +0.04% (Q2) | -0.02 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.08% (Q3) | -0.02% |
| DE (Germany) | +0.04% (Q2) | -0.02 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.08% (Q2) | -0.02% |
| AU (Australia) | +0.04% (Q1) | -0.01 pp | +0.00 pp | +0.01 pp | +0.01 pp | +0.10% (Q1) | +0.43% |
| SE (Sweden) | +0.04% (Q1) | -0.01 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.11% (Q1) | +0.07% |
| BR (Brazil) | +0.03% (Q1) | -0.02 pp | +0.00 pp | -0.02 pp | -0.01 pp | +0.07% (Q1) | +0.10% |
| IN (India) | +0.03% (Q16) | -0.04 pp | +0.00 pp | -0.02 pp | -0.01 pp | +0.09% (Q15) | -0.01% |
| UK (United Kingdom) | +0.03% (Q1) | -0.02 pp | +0.00 pp | -0.00 pp | +0.01 pp | +0.08% (Q1) | -0.02% |
| AR (Argentina) | +0.03% (Q15) | -0.02 pp | +0.00 pp | -0.02 pp | -0.00 pp | +0.04% (Q13) | +0.04% |
| NO (Norway) | -0.03% (Q15) | -0.02 pp | -0.00 pp | -0.02 pp | -0.02 pp | -0.06% (Q15) | +0.19% |
| TR (Turkey) | +0.03% (Q14) | -0.02 pp | +0.00 pp | -0.02 pp | -0.01 pp | +0.05% (Q13) | -0.01% |
| FR (France) | +0.03% (Q1) | -0.02 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.06% (Q2) | -0.01% |
| ID (Indonesia) | +0.03% (Q17) | -0.03 pp | +0.00 pp | -0.02 pp | +0.01 pp | +0.05% (Q16) | +0.05% |
| NG (Nigeria) | +0.02% (Q18) | -0.06 pp | -0.00 pp | -0.03 pp | +0.01 pp | +0.03% (Q16) | +0.06% |
| RU (Russia) | -0.02% (Q9) | -0.04 pp | -0.00 pp | -0.02 pp | -0.01 pp | -0.02% (Q9) | +0.10% |
| NL (Netherlands) | +0.02% (Q1) | -0.02 pp | -0.00 pp | -0.01 pp | +0.01 pp | +0.05% (Q1) | +0.03% |
| ES (Spain) | +0.02% (Q2) | -0.02 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.03% (Q3) | -0.01% |
| PL (Poland) | +0.01% (Q20) | -0.02 pp | +0.00 pp | -0.01 pp | +0.01 pp | +0.03% (Q4) | -0.02% |

## Country Notes

### China (CN)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **China (CN)** records a peak GDP deviation of **-0.51%** in **Q1** (trajectory: Q4 -0.49%, Q8 -0.48%, Q12 -0.45%, Q20 -0.36%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **+0.66 pp** (quarterly headline `pi_cpi` peak +0.09 pp in Q1 vs. structural domestic inflation `pi` peak -0.03 pp in Q1), while unemployment peaks at **+0.11 pp** (Q10). Policy rates peak at **-0.21 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.37 pp** (Q1) and 10-year yields moving **-0.20 pp** (Q14). Equities reach **-1.07%** (Q1) and house prices peak at **-0.68%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.17% (higher RER = weaker home currency) (Q20) and NEER shows a nominal depreciation of -0.23% (lower NEER = weaker currency) (Q20).

- JSON record: [`records/irf_v7_tariff_us_cn_25_cn.json`](records/irf_v7_tariff_us_cn_25_cn.json)

### United States (US)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **United States (US)** records a peak GDP deviation of **-0.33%** in **Q17** (trajectory: Q4 -0.09%, Q8 -0.18%, Q12 -0.28%, Q20 -0.32%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **+1.19 pp** (quarterly headline `pi_cpi` peak +0.14 pp in Q2 vs. structural domestic inflation `pi` peak +0.03 pp in Q5), while unemployment peaks at **+0.23 pp** (Q20). Policy rates peak at **+0.51 pp** (Q6), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.40 pp** (Q1) and 10-year yields moving **+0.12 pp** (Q1). Equities reach **-1.10%** (Q16) and house prices peak at **-0.41%** (Q20). Externally, the real exchange rate shows a real appreciation of -0.70% (lower RER = stronger home currency) (Q20) and NEER shows a nominal appreciation of +0.74% (higher NEER = stronger currency) (Q20).

- JSON record: [`records/irf_v7_tariff_us_cn_25_us.json`](records/irf_v7_tariff_us_cn_25_us.json)

### Canada (CA)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Canada (CA)** records a peak GDP deviation of **+0.19%** in **Q1** (trajectory: Q4 +0.17%, Q8 +0.13%, Q12 +0.10%, Q20 +0.07%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.01 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q10 vs. structural domestic inflation `pi` peak +0.01 pp in Q2), while unemployment peaks at **-0.09 pp** (Q7). Policy rates peak at **+0.06 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.07 pp** (Q8) and 10-year yields moving **+0.05 pp** (Q4). Equities reach **+0.48%** (Q1) and house prices peak at **+0.15%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.09% (higher RER = weaker home currency) (Q11) and NEER shows a nominal depreciation of -0.45% (lower NEER = weaker currency) (Q17).

- JSON record: [`records/irf_v7_tariff_us_cn_25_ca.json`](records/irf_v7_tariff_us_cn_25_ca.json)

### Mexico (MX)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Mexico (MX)** records a peak GDP deviation of **+0.19%** in **Q1** (trajectory: Q4 +0.17%, Q8 +0.14%, Q12 +0.11%, Q20 +0.09%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **+0.04 pp** (quarterly headline `pi_cpi` peak +0.00 pp in Q8 vs. structural domestic inflation `pi` peak +0.01 pp in Q3), while unemployment peaks at **-0.02 pp** (Q7). Policy rates peak at **+0.02 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q13) and 10-year yields moving **+0.03 pp** (Q18). Equities reach **+0.34%** (Q1) and house prices peak at **+0.21%** (Q17). Externally, the real exchange rate shows a real depreciation of +0.09% (higher RER = weaker home currency) (Q13) and NEER shows a nominal depreciation of -0.40% (lower NEER = weaker currency) (Q17).

- JSON record: [`records/irf_v7_tariff_us_cn_25_mx.json`](records/irf_v7_tariff_us_cn_25_mx.json)

### Malaysia (MY)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Malaysia (MY)** records a peak GDP deviation of **+0.14%** in **Q1** (trajectory: Q4 +0.13%, Q8 +0.11%, Q12 +0.10%, Q20 +0.08%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.01 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.01 pp in Q2), while unemployment peaks at **-0.03 pp** (Q8). Policy rates peak at **+0.03 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.03 pp** (Q11) and 10-year yields moving **+0.03 pp** (Q11). Equities reach **+0.38%** (Q1) and house prices peak at **+0.19%** (Q20). Externally, the real exchange rate shows nearly unchanged (+0.03%) (Q4) and NEER shows a nominal depreciation of -0.08% (lower NEER = weaker currency) (Q13).

- JSON record: [`records/irf_v7_tariff_us_cn_25_my.json`](records/irf_v7_tariff_us_cn_25_my.json)

### Thailand (TH)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Thailand (TH)** records a peak GDP deviation of **+0.12%** in **Q1** (trajectory: Q4 +0.12%, Q8 +0.10%, Q12 +0.09%, Q20 +0.08%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.01 pp in Q2), while unemployment peaks at **-0.01 pp** (Q9). Policy rates peak at **+0.03 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.03 pp** (Q12) and 10-year yields moving **+0.03 pp** (Q17). Equities reach **+0.31%** (Q1) and house prices peak at **+0.17%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.04%) (Q20) and NEER shows essentially flat (-0.03%) (Q10).

- JSON record: [`records/irf_v7_tariff_us_cn_25_th.json`](records/irf_v7_tariff_us_cn_25_th.json)

### South Korea (KR)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **South Korea (KR)** records a peak GDP deviation of **+0.11%** in **Q1** (trajectory: Q4 +0.10%, Q8 +0.09%, Q12 +0.08%, Q20 +0.06%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.00 pp** (quarterly headline `pi_cpi` peak +0.00 pp in Q20 vs. structural domestic inflation `pi` peak +0.01 pp in Q3), while unemployment peaks at **-0.04 pp** (Q8). Policy rates peak at **+0.03 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.03 pp** (Q10) and 10-year yields moving **+0.03 pp** (Q8). Equities reach **+0.28%** (Q1) and house prices peak at **+0.12%** (Q20). Externally, the real exchange rate shows a real appreciation of -0.10% (lower RER = stronger home currency) (Q20) and NEER shows essentially flat (+0.04%) (Q3).

- JSON record: [`records/irf_v7_tariff_us_cn_25_kr.json`](records/irf_v7_tariff_us_cn_25_kr.json)

### Chile (CL)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Chile (CL)** records a peak GDP deviation of **+0.10%** in **Q1** (trajectory: Q4 +0.09%, Q8 +0.08%, Q12 +0.07%, Q20 +0.06%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **+0.01 pp** (quarterly headline `pi_cpi` peak +0.00 pp in Q20 vs. structural domestic inflation `pi` peak +0.01 pp in Q3), while unemployment peaks at **-0.03 pp** (Q8). Policy rates peak at **+0.01 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q20) and 10-year yields moving **+0.02 pp** (Q19). Equities reach **+0.23%** (Q1) and house prices peak at **+0.12%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.18% (higher RER = weaker home currency) (Q8) and NEER shows a nominal depreciation of -0.27% (lower NEER = weaker currency) (Q13).

- JSON record: [`records/irf_v7_tariff_us_cn_25_cl.json`](records/irf_v7_tariff_us_cn_25_cl.json)

### Saudi Arabia (SA)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Saudi Arabia (SA)** records a peak GDP deviation of **-0.10%** in **Q16** (trajectory: Q4 -0.00%, Q8 -0.04%, Q12 -0.08%, Q20 -0.08%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.14 pp** (quarterly headline `pi_cpi` peak -0.01 pp in Q8 vs. structural domestic inflation `pi` peak -0.01 pp in Q13), while unemployment peaks at **+0.04 pp** (Q19). Policy rates peak at **+0.51 pp** (Q6), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.57 pp** (Q6) and 10-year yields moving **+0.12 pp** (Q1). Equities reach **-0.43%** (Q15) and house prices peak at **-0.18%** (Q20). Externally, the real exchange rate shows a real appreciation of -0.38% (lower RER = stronger home currency) (Q15) and NEER shows a nominal appreciation of +0.30% (higher NEER = stronger currency) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_sa.json`](records/irf_v7_tariff_us_cn_25_sa.json)

### Switzerland (CH)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Switzerland (CH)** records a peak GDP deviation of **+0.09%** in **Q1** (trajectory: Q4 +0.08%, Q8 +0.07%, Q12 +0.06%, Q20 +0.06%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q1), while unemployment peaks at **-0.04 pp** (Q7). Policy rates peak at **+0.02 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.02 pp** (Q11) and 10-year yields moving **+0.02 pp** (Q19). Equities reach **+0.36%** (Q1) and house prices peak at **+0.10%** (Q20). Externally, the real exchange rate shows a real appreciation of -0.05% (lower RER = stronger home currency) (Q20) and NEER shows essentially flat (-0.02%) (Q14).

- JSON record: [`records/irf_v7_tariff_us_cn_25_ch.json`](records/irf_v7_tariff_us_cn_25_ch.json)

### South Africa (ZA)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **South Africa (ZA)** records a peak GDP deviation of **+0.07%** in **Q1** (trajectory: Q4 +0.07%, Q8 +0.06%, Q12 +0.06%, Q20 +0.05%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.00 pp** (quarterly headline `pi_cpi` peak +0.00 pp in Q20 vs. structural domestic inflation `pi` peak +0.00 pp in Q2), while unemployment peaks at **-0.02 pp** (Q10). Policy rates peak at **+0.01 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.00 pp** (Q7) and 10-year yields moving **+0.01 pp** (Q19). Equities reach **+0.29%** (Q1) and house prices peak at **+0.10%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.14% (higher RER = weaker home currency) (Q9) and NEER shows a nominal depreciation of -0.19% (lower NEER = weaker currency) (Q11).

- JSON record: [`records/irf_v7_tariff_us_cn_25_za.json`](records/irf_v7_tariff_us_cn_25_za.json)

### Japan (JP)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Japan (JP)** records a peak GDP deviation of **+0.06%** in **Q1** (trajectory: Q4 +0.06%, Q8 +0.04%, Q12 +0.04%, Q20 +0.04%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.03 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak -0.00 pp in Q4), while unemployment peaks at **-0.03 pp** (Q7). Policy rates peak at **-0.00 pp** (Q12), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q1) and 10-year yields moving **+0.00 pp** (Q20). Equities reach **+0.18%** (Q2) and house prices peak at **+0.06%** (Q20). Externally, the real exchange rate shows a real appreciation of -0.08% (lower RER = stronger home currency) (Q15) and NEER shows a nominal appreciation of +0.06% (higher NEER = stronger currency) (Q3).

- JSON record: [`records/irf_v7_tariff_us_cn_25_jp.json`](records/irf_v7_tariff_us_cn_25_jp.json)

### Colombia (CO)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Colombia (CO)** records a peak GDP deviation of **+0.04%** in **Q1** (trajectory: Q4 +0.04%, Q8 +0.03%, Q12 +0.03%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q2), while unemployment peaks at **-0.00 pp** (Q7). Policy rates peak at **-0.01 pp** (Q5), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.01 pp** (Q8) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.08%** (Q1) and house prices peak at **+0.05%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.13% (higher RER = weaker home currency) (Q16) and NEER shows a nominal depreciation of -0.28% (lower NEER = weaker currency) (Q16).

- JSON record: [`records/irf_v7_tariff_us_cn_25_co.json`](records/irf_v7_tariff_us_cn_25_co.json)

### Italy (IT)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Italy (IT)** records a peak GDP deviation of **+0.04%** in **Q2** (trajectory: Q4 +0.04%, Q8 +0.04%, Q12 +0.03%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q20), while unemployment peaks at **-0.01 pp** (Q9). Policy rates peak at **-0.01 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.08%** (Q3) and house prices peak at **+0.05%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.02%) (Q13) and NEER shows essentially flat (-0.01%) (Q14).

- JSON record: [`records/irf_v7_tariff_us_cn_25_it.json`](records/irf_v7_tariff_us_cn_25_it.json)

### Germany (DE)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Germany (DE)** records a peak GDP deviation of **+0.04%** in **Q2** (trajectory: Q4 +0.04%, Q8 +0.03%, Q12 +0.02%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q2), while unemployment peaks at **-0.02 pp** (Q7). Policy rates peak at **-0.01 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.08%** (Q2) and house prices peak at **+0.04%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.02%) (Q5) and NEER shows essentially flat (-0.02%) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_de.json`](records/irf_v7_tariff_us_cn_25_de.json)

### Australia (AU)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Australia (AU)** records a peak GDP deviation of **+0.04%** in **Q1** (trajectory: Q4 +0.03%, Q8 +0.03%, Q12 +0.02%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.01 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q1), while unemployment peaks at **-0.02 pp** (Q7). Policy rates peak at **+0.01 pp** (Q20), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q3) and 10-year yields moving **+0.02 pp** (Q20). Equities reach **+0.10%** (Q1) and house prices peak at **+0.03%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.43% (higher RER = weaker home currency) (Q9) and NEER shows a nominal depreciation of -0.49% (lower NEER = weaker currency) (Q11).

- JSON record: [`records/irf_v7_tariff_us_cn_25_au.json`](records/irf_v7_tariff_us_cn_25_au.json)

### Sweden (SE)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Sweden (SE)** records a peak GDP deviation of **+0.04%** in **Q1** (trajectory: Q4 +0.04%, Q8 +0.03%, Q12 +0.03%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.01 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q19), while unemployment peaks at **-0.02 pp** (Q9). Policy rates peak at **-0.01 pp** (Q6), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.11%** (Q1) and house prices peak at **+0.05%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.07% (higher RER = weaker home currency) (Q11) and NEER shows a nominal depreciation of -0.08% (lower NEER = weaker currency) (Q12).

- JSON record: [`records/irf_v7_tariff_us_cn_25_se.json`](records/irf_v7_tariff_us_cn_25_se.json)

### Brazil (BR)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Brazil (BR)** records a peak GDP deviation of **+0.03%** in **Q1** (trajectory: Q4 +0.03%, Q8 +0.03%, Q12 +0.03%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q20), while unemployment peaks at **-0.01 pp** (Q10). Policy rates peak at **-0.02 pp** (Q5), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.01 pp** (Q6) and 10-year yields moving **+0.01 pp** (Q15). Equities reach **+0.07%** (Q1) and house prices peak at **+0.05%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.10% (higher RER = weaker home currency) (Q15) and NEER shows a nominal depreciation of -0.21% (lower NEER = weaker currency) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_br.json`](records/irf_v7_tariff_us_cn_25_br.json)

### India (IN)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **India (IN)** records a peak GDP deviation of **+0.03%** in **Q16** (trajectory: Q4 +0.02%, Q8 +0.03%, Q12 +0.03%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.04 pp** (quarterly headline `pi_cpi` peak -0.01 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q20), while unemployment peaks at **-0.00 pp** (Q18). Policy rates peak at **-0.02 pp** (Q5), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.01 pp** (Q8) and 10-year yields moving **+0.01 pp** (Q17). Equities reach **+0.09%** (Q15) and house prices peak at **+0.05%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.01%) (Q2) and NEER shows essentially flat (-0.04%) (Q14).

- JSON record: [`records/irf_v7_tariff_us_cn_25_in.json`](records/irf_v7_tariff_us_cn_25_in.json)

### United Kingdom (UK)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **United Kingdom (UK)** records a peak GDP deviation of **+0.03%** in **Q1** (trajectory: Q4 +0.03%, Q8 +0.01%, Q12 -0.00%, Q20 +0.01%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q1), while unemployment peaks at **-0.01 pp** (Q5). Policy rates peak at **-0.00 pp** (Q15), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.00 pp** (Q20). Equities reach **+0.08%** (Q1) and house prices peak at **+0.02%** (Q8). Externally, the real exchange rate shows nearly unchanged (-0.02%) (Q12) and NEER shows a nominal depreciation of -0.08% (lower NEER = weaker currency) (Q18).

- JSON record: [`records/irf_v7_tariff_us_cn_25_uk.json`](records/irf_v7_tariff_us_cn_25_uk.json)

### Argentina (AR)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Argentina (AR)** records a peak GDP deviation of **+0.03%** in **Q15** (trajectory: Q4 +0.01%, Q8 +0.02%, Q12 +0.03%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q18), while unemployment peaks at **-0.01 pp** (Q18). Policy rates peak at **-0.02 pp** (Q4), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.00 pp** (Q6) and 10-year yields moving **+0.01 pp** (Q9). Equities reach **+0.04%** (Q13) and house prices peak at **+0.04%** (Q20). Externally, the real exchange rate shows nearly unchanged (+0.04%) (Q15) and NEER shows a nominal depreciation of -0.09% (lower NEER = weaker currency) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_ar.json`](records/irf_v7_tariff_us_cn_25_ar.json)

### Norway (NO)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Norway (NO)** records a peak GDP deviation of **-0.03%** in **Q15** (trajectory: Q4 -0.01%, Q8 -0.02%, Q12 -0.03%, Q20 -0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak -0.00 pp in Q12), while unemployment peaks at **+0.02 pp** (Q18). Policy rates peak at **-0.02 pp** (Q16), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.02 pp** (Q19) and 10-year yields moving **-0.01 pp** (Q1). Equities reach **-0.06%** (Q15) and house prices peak at **-0.03%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.19% (higher RER = weaker home currency) (Q17) and NEER shows a nominal depreciation of -0.23% (lower NEER = weaker currency) (Q17).

- JSON record: [`records/irf_v7_tariff_us_cn_25_no.json`](records/irf_v7_tariff_us_cn_25_no.json)

### Turkey (TR)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Turkey (TR)** records a peak GDP deviation of **+0.03%** in **Q14** (trajectory: Q4 +0.01%, Q8 +0.02%, Q12 +0.03%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q16), while unemployment peaks at **-0.01 pp** (Q16). Policy rates peak at **-0.02 pp** (Q4), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.01 pp** (Q6) and 10-year yields moving **+0.01 pp** (Q14). Equities reach **+0.05%** (Q13) and house prices peak at **+0.04%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.01%) (Q2) and NEER shows essentially flat (-0.03%) (Q13).

- JSON record: [`records/irf_v7_tariff_us_cn_25_tr.json`](records/irf_v7_tariff_us_cn_25_tr.json)

### France (FR)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **France (FR)** records a peak GDP deviation of **+0.03%** in **Q1** (trajectory: Q4 +0.02%, Q8 +0.02%, Q12 +0.01%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q1), while unemployment peaks at **-0.01 pp** (Q6). Policy rates peak at **-0.01 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.06%** (Q2) and house prices peak at **+0.03%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.01%) (Q4) and NEER shows essentially flat (-0.03%) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_fr.json`](records/irf_v7_tariff_us_cn_25_fr.json)

### Indonesia (ID)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Indonesia (ID)** records a peak GDP deviation of **+0.03%** in **Q17** (trajectory: Q4 +0.02%, Q8 +0.02%, Q12 +0.02%, Q20 +0.03%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.03 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q20), while unemployment peaks at **-0.00 pp** (Q19). Policy rates peak at **-0.02 pp** (Q6), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.05%** (Q16) and house prices peak at **+0.04%** (Q20). Externally, the real exchange rate shows nearly unchanged (+0.05%) (Q15) and NEER shows a nominal depreciation of -0.07% (lower NEER = weaker currency) (Q13).

- JSON record: [`records/irf_v7_tariff_us_cn_25_id.json`](records/irf_v7_tariff_us_cn_25_id.json)

### Nigeria (NG)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Nigeria (NG)** records a peak GDP deviation of **+0.02%** in **Q18** (trajectory: Q4 -0.00%, Q8 +0.01%, Q12 +0.01%, Q20 +0.02%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.06 pp** (quarterly headline `pi_cpi` peak -0.01 pp in Q3 vs. structural domestic inflation `pi` peak -0.00 pp in Q5), while unemployment peaks at **-0.00 pp** (Q20). Policy rates peak at **-0.03 pp** (Q5), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q19). Equities reach **+0.03%** (Q16) and house prices peak at **+0.03%** (Q20). Externally, the real exchange rate shows a real depreciation of +0.06% (higher RER = weaker home currency) (Q17) and NEER shows a nominal depreciation of -0.11% (lower NEER = weaker currency) (Q15).

- JSON record: [`records/irf_v7_tariff_us_cn_25_ng.json`](records/irf_v7_tariff_us_cn_25_ng.json)

### Russia (RU)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Russia (RU)** records a peak GDP deviation of **-0.02%** in **Q9** (trajectory: Q4 -0.01%, Q8 -0.02%, Q12 -0.02%, Q20 -0.00%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.04 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak -0.00 pp in Q7), while unemployment peaks at **+0.01 pp** (Q12). Policy rates peak at **-0.02 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **-0.01 pp** (Q12) and 10-year yields moving **-0.01 pp** (Q1). Equities reach **-0.02%** (Q9) and house prices peak at **-0.02%** (Q16). Externally, the real exchange rate shows a real depreciation of +0.10% (higher RER = weaker home currency) (Q17) and NEER shows a nominal depreciation of -0.08% (lower NEER = weaker currency) (Q10).

- JSON record: [`records/irf_v7_tariff_us_cn_25_ru.json`](records/irf_v7_tariff_us_cn_25_ru.json)

### Netherlands (NL)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Netherlands (NL)** records a peak GDP deviation of **+0.02%** in **Q1** (trajectory: Q4 +0.01%, Q8 +0.00%, Q12 -0.00%, Q20 -0.00%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak -0.00 pp in Q12), while unemployment peaks at **-0.01 pp** (Q5). Policy rates peak at **-0.01 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.05%** (Q1) and house prices peak at **+0.01%** (Q8). Externally, the real exchange rate shows nearly unchanged (+0.03%) (Q17) and NEER shows a nominal depreciation of -0.11% (lower NEER = weaker currency) (Q17).

- JSON record: [`records/irf_v7_tariff_us_cn_25_nl.json`](records/irf_v7_tariff_us_cn_25_nl.json)

### Spain (ES)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Spain (ES)** records a peak GDP deviation of **+0.02%** in **Q2** (trajectory: Q4 +0.02%, Q8 +0.01%, Q12 +0.01%, Q20 +0.01%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q3 vs. structural domestic inflation `pi` peak +0.00 pp in Q1), while unemployment peaks at **-0.01 pp** (Q6). Policy rates peak at **-0.01 pp** (Q8), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q2) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.03%** (Q3) and house prices peak at **+0.02%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.01%) (Q4) and NEER shows essentially flat (-0.04%) (Q16).

- JSON record: [`records/irf_v7_tariff_us_cn_25_es.json`](records/irf_v7_tariff_us_cn_25_es.json)

### Poland (PL)

Under **US-China tariffs 25% each way** (Global Macro v7 model impulse responses vs. baseline, not a forecast), **Poland (PL)** records a peak GDP deviation of **+0.01%** in **Q20** (trajectory: Q4 +0.01%, Q8 +0.01%, Q12 +0.01%, Q20 +0.01%). Cumulative 3-year headline CPI (`CPI_3yr_pp`, Q1–Q12 sum) shifts by **-0.02 pp** (quarterly headline `pi_cpi` peak -0.00 pp in Q2 vs. structural domestic inflation `pi` peak +0.00 pp in Q20), while unemployment peaks at **-0.01 pp** (Q20). Policy rates peak at **-0.01 pp** (Q6), with the annualized real policy rate (`r = i - 4*pi_cpi`) peaking at **+0.01 pp** (Q1) and 10-year yields moving **+0.01 pp** (Q20). Equities reach **+0.03%** (Q4) and house prices peak at **+0.02%** (Q20). Externally, the real exchange rate shows nearly unchanged (-0.02%) (Q4) and NEER shows essentially flat (+0.01%) (Q2).

- JSON record: [`records/irf_v7_tariff_us_cn_25_pl.json`](records/irf_v7_tariff_us_cn_25_pl.json)
