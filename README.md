---
pretty_name: Global Macro Economic Simulations and Financial Market Responses (v1.1)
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
  - question-answering
  - scenario-analysis
  - llm-training-data
size_categories:
  - n<1K
extra_gated_prompt: "This v1.1 10-simulation sample is free to use under CC BY 4.0, including for model training. Tell us who you are so we can share updates on the full 1,000- and 10,000-simulation packs."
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
---

# Global Macro Economic Simulations and Financial Market Responses — Version v1.1

**Version v1.1** (Engine: `Global_Macro_V6401` / contract `v6.401`, 47 series).
**This listing is the free 10-simulation sample only (CC BY 4.0, training allowed).** Two licensed training packs — **1,000 simulations** and **10,000 simulations** — are available for exclusive sale to one AI lab. Same schema, full 12-family single + stacked shock coverage.

**Contact Chris:** [chris@robomacro.com](mailto:chris@robomacro.com)

- **Web reports & training records side by side:** [https://robomacro.com/GlobalMacroTrainingDataset/](https://robomacro.com/GlobalMacroTrainingDataset/)
- **Hugging Face:** [https://huggingface.co/datasets/robomacro/global-macro-economic-simulations](https://huggingface.co/datasets/robomacro/global-macro-economic-simulations)
- **GitHub:** [https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses](https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses)

## What's New in Version v1.1

1. **Upgraded to `Global_Macro_V6401` (47 series):** Adds `y7` and `debt_gdp`, target-path shocks (labeled rate/oil/VIX/housing targets are actually delivered), fixed Poland government debt (`B`), fixed gold calibration (`P_gold`), and fixed US bilateral `USD` (`0.0` n/a instead of copying US NEER).
2. **True Annualized Real Policy Rate (`r`):** Exported as `r = i - 4 * pi_cpi` (`pp_dev`, annualized) rather than the internal quarterly nominal rate.
3. **Fixed `shock.held_fixed` Schema:** Always includes `monetary: {}` when monetary policy is not an active shock (consistent 11 held-fixed keys on single-family shocks).
4. **Fixed `train_qa.jsonl` & `eval_qa.jsonl`:** Every question is now self-contained with full scenario name, active ShockSpec JSON, `shock_id`, and globally unique `record_id` — zero conflicting answers and zero cross-split question collisions.
5. **Rebuilt `tool_use_examples.jsonl` (44 traces):** Native OpenAI/Qwen4 `messages` + `tools` multi-turn format across all 8 train shocks with explicit `countries` arguments, grounded tool observations, complete final `assistant` answers, plus 4 unsupported-lever refusal traces (`DXY`, `gold`, `unemployment`, `GDP target`).
6. **NEW Ready-to-Train SFT Splits (`sft_train.jsonl` / `sft_eval.jsonl`):** Clean ChatML/Qwen4 `messages` format covering 4 tasks (`irf_core_predict` at compact 2-decimal precision on 15 non-redundant core series, `cross_country_compare`, `tool_use`, and `shock_parse`) ready for Unsloth / TRL / Axolotl / MS-SWIFT with assistant-only loss masking.
7. **Transparent `UNITS.md`:** Explicitly documents frozen signs (`RER` vs `NEER` vs `USD`), derived bond-price durations, `lending_spread` floor, levels vs deviations, and shock-ramp profiles.

## The Ten Sample Simulations

| Split | Simulation | Training records | Human-readable report | Largest GDP move |
|---|---|---|---|---|
| train | US policy rate +200bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/us_hike_200/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/us_hike_200/) | US -1.10% |
| train | US policy rate -200bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/us_cut_200/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/us_cut_200/) | US +1.05% |
| train | Oil $200/bbl | [Records](https://robomacro.com/GlobalMacroTrainingDataset/oil_200/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/oil_200/) | TR -6.13% |
| train | Oil $50/bbl | [Records](https://robomacro.com/GlobalMacroTrainingDataset/oil_50/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/oil_50/) | SA -3.98% |
| train | Metals supply -20% | [Records](https://robomacro.com/GlobalMacroTrainingDataset/metals_cut_20/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/metals_cut_20/) | CL +0.58% |
| train | UK housing -25% | [Records](https://robomacro.com/GlobalMacroTrainingDataset/uk_housing_25/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/uk_housing_25/) | UK -1.83% |
| train | VIX 80 | [Records](https://robomacro.com/GlobalMacroTrainingDataset/vix_80/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/vix_80/) | NL -2.26% |
| train | Risk premium +250bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/risk_250/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/risk_250/) | AR -2.32% |
| eval | US-China tariffs 25% each way | [Records](https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/tariff_us_cn_25/) | CN -0.51% |
| eval | Oil $180 and US +150bp | [Records](https://robomacro.com/GlobalMacroTrainingDataset/oil180_us150/training.html) | [Report](https://robomacro.com/GlobalMacroTrainingDataset/oil180_us150/) | TR -5.27% |

## Dataset Files

| File | Config | Split | Rows | Description |
|---|---|---|---:|---|
| `train.jsonl` | `default` | train | 240 | Full 47-series Layer A records (8 shocks × 30 countries, Q1–Q20) |
| `eval.jsonl` | `default` | eval | 60 | Full 47-series Layer A records (2 OOD shocks × 30 countries, Q1–Q20) |
| `sft_train.jsonl` | `sft` | train | 376 | Ready-to-train Qwen4/ChatML multi-task `messages` SFT split |
| `sft_eval.jsonl` | `sft` | eval | 92 | Held-out Qwen4/ChatML multi-task `messages` eval split |
| `train_qa.jsonl` | `qa` | train | 280 | Shock-grounded, unambiguous QA pairs (35 per train shock) |
| `eval_qa.jsonl` | `qa` | eval | 70 | Shock-grounded, unambiguous QA pairs (35 per eval shock) |
| `tool_use_examples.jsonl` | `tool_use` | train | 44 | Native `messages` + `tools` multi-turn tool-use + refusal traces |
| `UNITS.md` | — | — | — | Complete 47-series unit, sign, duration, and shock-path reference |
| `catalog.json` | — | — | 10 | Active treatments for the 10 sample simulations |
| `MANIFEST.json` | — | — | — | Version v1.1 build metadata and row counts |

**The model is not included.** There is no solver, no weights, and no coupler in this repository. Paths are impulse responses versus a model baseline, not forecasts and not investment advice.

## License

This 10-simulation v1.1 sample is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use it for anything, including training and fine-tuning models, with credit to RoboMacro (robomacro.com). See `LICENSE.md`. The 1,000- and 10,000-simulation packs are licensed separately.
