---
pretty_name: Global Macro Economic Simulations and Financial Market Responses (v2.0 / Model v8.0)
license: cc-by-4.0
language:
  - en
task_categories:
  - time-series-forecasting
  - question-answering
  - text-generation
task_ids:
  - multivariate-time-series-forecasting
  - closed-domain-qa
tags:
  - synthetic
  - economics
  - macroeconomics
  - finance
  - financial-markets
  - time-series
  - impulse-response
  - dsge
  - multi-country
  - tool-use
  - sft
  - rlvr
  - grpo
  - question-answering
  - scenario-analysis
  - llm-training-data
  - parquet
size_categories:
  - 1K<n<10K
extra_gated_prompt: "This v2.0 (Global Macro Model v8.0) 10-simulation sample is free under CC BY 4.0, including for model training. Tell us who you are so we can share updates on the full 1,000-simulation and 10,000-simulation licensed Model v8.0 packs."
extra_gated_fields:
  Name: text
  Company: text
  Email: text
  Intended use: text
configs:
- config_name: default
  default: true
  data_files:
  - split: train
    path: train.jsonl
  - split: eval
    path: eval.jsonl
- config_name: sft
  data_files:
  - split: train
    path: sft_train.jsonl
  - split: eval
    path: sft_eval.jsonl
- config_name: rlvr
  data_files:
  - split: train
    path: rlvr_train.jsonl
  - split: eval
    path: rlvr_eval.jsonl
- config_name: live_sft
  data_files:
  - split: train
    path: live_sft_train.jsonl
  - split: eval
    path: live_sft_eval.jsonl
- config_name: live_rlvr
  data_files:
  - split: train
    path: live_rlvr_train.jsonl
  - split: eval
    path: live_rlvr_eval.jsonl
- config_name: qa
  data_files:
  - split: train
    path: train_qa.jsonl
  - split: eval
    path: eval_qa.jsonl
- config_name: tool_use
  data_files:
  - split: train
    path: tool_use_examples.jsonl
- config_name: model_registry
  data_files:
  - split: train
    path: model_registry_pilot.jsonl
---

# Global Macro Economic Simulations and Financial Market Responses — Version v2.0 (Global Macro Model v8.0)

**Generated natively by Global Macro Model v8.0** (`global_macro_v8.0`, 30 economies, 17 structural shock families, 47 macro & financial-market series, Dual Model + Live Mode).

**This listing is the free 10-simulation sample (CC BY 4.0, training allowed).** Full commercial **Model v8.0 SFT + RLVR + Parquet training packs** are available for institutional licensing and exclusive AI-lab acquisition:
- **1,000-Simulation Commercial Pack** — High-diversity LoRA / post-training SFT + RLVR + Live-Mode + Economist Prose suite across all 17 shock families (~45k–120k structured SFT/Live rows + ~32k–93k RLVR rows + curated Economist Prose).
- **10,000-Simulation Frontier Pack** — Full mid-training & GRPO/RLVR verifier bank across 10,000 ranked single, compound, and tail-risk shocks (~450k–1.2M SFT/Live rows + ~320k–930k RLVR verifier rows + Apache Parquet panels).

**Product Brochure (10-page PDF):** [Global_Macro_Model_v8_Brochure.pdf](https://robomacro.com/GlobalMacroTrainingDataset/Global_Macro_Model_v8_Brochure.pdf)
**Contact Chris:** [chris@robomacro.com](mailto:chris@robomacro.com)

- **Web reports & downloads:** [https://robomacro.com/GlobalMacroTrainingDataset/index.html](https://robomacro.com/GlobalMacroTrainingDataset/index.html)
- **Hugging Face:** [https://huggingface.co/datasets/robomacro/global-macro-economic-simulations](https://huggingface.co/datasets/robomacro/global-macro-economic-simulations)
- **GitHub:** [https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses](https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses)

## What's New in Version v2.0 (Global Macro Model v8.0)

1. **Dual Operating Modes — Model Mode + Live Mode (`live_sft_*` / `live_rlvr_*`):** Ships both pure steady-state impulse responses AND live macro-anchored conditional forecasts conditioned on current real-world policy rates, inflation, unemployment, yields, spreads, FX, and commodities.
2. **Unified Euro Area / ECB Monetary Union (`EA`):** `DE`, `FR`, `IT`, `ES`, and `NL` share a single ECB policy rate and identical nominal EUR/USD path while preserving country-specific inflation, real exchange rates, fiscal paths, and sovereign spreads.
3. **Endogenous Preferred-Habitat Term Premia & Flight-to-Quality:** Explicit fiscal-supply, inflation-uncertainty, QE/QT duration, and safe-haven VIX term-premia channels (safe-haven 10Y rallies in `US`/`DE`/`CH` under VIX spikes vs. EM risk-off widening).
4. **Nonlinear Sovereign–Bank Doom Loop & Endogenous OPEC+ Commodities:** Convex high-debt sovereign risk transmission, banking capital-buffer kinks, and cyclical commodity demand with lagged producer supply response.
5. **Exact National-Accounts Closure:** Real expenditure components reconcile identically to GDP (`Y = C + I + G + NX`) across every country and quarter.
6. **17 Structural Shock Families (5 New Modern v8 Shocks):** Adds `ai_capex`, `qe_qt`, `labor_supply`, `supply_chain`, and `carbon_tax` alongside the 12 core monetary, fiscal, energy, housing, tariff, banking, equity, VIX, and sovereign shocks.
7. **Native Apache Parquet Panel (`panel_sample.parquet`):** Direct columnar export (6,000 rows × 51 columns) ready for DuckDB, Polars, and PyTorch data loaders alongside JSONL SFT and GRPO/RLVR splits.

## The Ten Sample Simulations (Model v8.0)

| Split | Simulation | Training records | Human-readable report | Largest GDP move |
|---|---|---|---|---|
| train | US policy rate +200bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/us_hike_200/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/us_hike_200/) | US -1.05% |
| train | Euro Area (ECB) policy rate -100bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/ecb_cut_100/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/ecb_cut_100/) | IT +0.30% |
| train | Oil $160/bbl | [Records](https://robomacro.com/GlobalMacroTrainingDataset/oil_160/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/oil_160/) | RU +3.77% |
| train | US AI & Data-Center Capex +3% GDP | [Records](https://robomacro.com/GlobalMacroTrainingDataset/ai_capex_us_3pct/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/ai_capex_us_3pct/) | US +3.19% |
| train | US Quantitative Easing +8% GDP | [Records](https://robomacro.com/GlobalMacroTrainingDataset/qe_us_8pct/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/qe_us_8pct/) | US +0.18% |
| train | UK housing -25% | [Records](https://robomacro.com/GlobalMacroTrainingDataset/uk_housing_25/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/uk_housing_25/) | UK -1.85% |
| train | Global Volatility Surge VIX 60 | [Records](https://robomacro.com/GlobalMacroTrainingDataset/vix_60/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/vix_60/) | SA -1.68% |
| train | Global Supply-Chain Stress +3.0 SD | [Records](https://robomacro.com/GlobalMacroTrainingDataset/supply_chain_3sd/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/supply_chain_3sd/) | MY -1.59% |
| eval | US-China reciprocal tariffs 25% | [Records](https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/) | CN -0.51% |
| eval | Oil $160 and US +150bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/oil160_us150/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/oil160_us150/) | KR -3.80% |

## Files Included

| File | Config | Split | Rows | Description |
|---|---|---|---|---|
| `train.jsonl` / `eval.jsonl` | `default` | train / eval | 240 / 60 | Layer A: 47 complete Q1–Q20 series per country-shock (`30 countries × 10 sims`) |
| `sft_train.jsonl` / `sft_eval.jsonl` | `sft` | train / eval | 380 / 93 | Ready-to-train ChatML SFT messages (16 core series, comparisons, tool-use, RAG orchestration) |
| `rlvr_train.jsonl` / `rlvr_eval.jsonl` | `rlvr` | train / eval | 268 / 66 | Verifiable prompt + ground-truth target bundles for GRPO / RLVR |
| `live_sft_train.jsonl` / `live_sft_eval.jsonl` | `live_sft` | train / eval | 600 / 150 | **NEW v8.0:** Live-Mode conditional forecasting SFT anchored to real macro starting levels |
| `live_rlvr_train.jsonl` / `live_rlvr_eval.jsonl` | `live_rlvr` | train / eval | 496 / 124 | **NEW v8.0:** Live-Mode verifiable GRPO / RLVR targets (50% level + 50% impulse delta scoring) |
| `panel_sample.parquet` | — | — | 6,000 | **NEW v8.0:** Zstd-compressed Apache Parquet panel (10 sims × 30 countries × 20Q × 47 series) |
| `train_qa.jsonl` / `eval_qa.jsonl` | `qa` | train / eval | 280 / 70 | Shock-grounded analytical QA pairs |
| `tool_use_examples.jsonl` | `tool_use` | train | 44 | Native multi-turn simulator tool-use trajectories |
| `model_registry_pilot.jsonl` | `model_registry` | train | 20 | Pilot 20-model standardized econometric RAG Model Cards |
| `Global_Macro_Model_v8_Brochure.pdf` | — | — | 10 pp | Institutional brochure & architecture overview (PDF) |
| `UNITS.md` | — | — | — | 47-series unit, sign, and 17-shock reference |
| `reports/` | — | — | 10 sims | Human-readable Markdown + HTML reports, 50 PNG charts, per-country JSONs |

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (training and fine-tuning allowed with attribution to RoboMacro). See `LICENSE.md`.
