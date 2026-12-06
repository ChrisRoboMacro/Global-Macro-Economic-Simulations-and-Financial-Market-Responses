---
pretty_name: Global Macro Economic Simulations and Financial Market Responses (v1.2 / Model v7.0)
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
size_categories:
  - n<1K
extra_gated_prompt: "This v1.2 (Global Macro Model v7.0) 10-simulation sample is free under CC BY 4.0, including for model training. Tell us who you are so we can share updates on the full 1,000- and 10,000-simulation packs."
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

# Global Macro Economic Simulations and Financial Market Responses — Version v1.2 (Global Macro Model v7.0)

**Generated natively by Global Macro Model v7.0** (`global_macro_v7`, training-native architecture, 47 series).
**This listing is the free 10-simulation sample only (CC BY 4.0, training allowed).** Two licensed training packs — **1,000 simulations** (LoRA / mid-size SFT sweet spot) and **10,000 simulations** (frontier mid-training + GRPO/RLVR verifier bank) — are available for exclusive sale to one AI lab.

**Contact Chris:** [chris@robomacro.com](mailto:chris@robomacro.com)

- **Web reports & training records:** [https://robomacro.com/GlobalMacroTrainingDataset/index.html](https://robomacro.com/GlobalMacroTrainingDataset/index.html)
- **Hugging Face:** [https://huggingface.co/datasets/robomacro/global-macro-economic-simulations](https://huggingface.co/datasets/robomacro/global-macro-economic-simulations)
- **GitHub:** [https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses](https://github.com/ChrisRoboMacro/Global-Macro-Economic-Simulations-and-Financial-Market-Responses)

## What's New in Version v1.2 (Global Macro Model v7.0)

1. **Native Model v7.0 Engine (`global_macro_v7`):** Built from the ground up to emit LLM-ready SFT, QA, Tool-Use, and GRPO/RLVR training splits directly from every simulation solve.
2. **Genuine Structural Domestic Inflation (`pi`):** Preserves true structural Phillips-curve domestic inflation from the solver's price stack (95%+ distinct from the legacy `0.70 * pi_cpi` proxy), allowing models to learn headline energy/tariff pass-through vs. core domestic second-round inflation.
3. **True Annualized Real Policy Rate (`r = i - 4 * pi_cpi`):** Computed natively in Model v7 alongside 47 complete Q1–Q20 series, target-path shocks, fixed Poland `B`, fixed Gold `P_gold`, fixed US `USD = 0.0`, and complete 12-lever `held_fixed`.
4. **NEW Native GRPO / RLVR Splits (`rlvr_train.jsonl` / `rlvr_eval.jsonl`):** Ready-to-run verifiable prompt + ground-truth target bundles for deterministic reinforcement learning (`TRL GRPOTrainer` / Unsloth GRPO).
5. **NEW Pilot RAG Model Registry (`model_registry_pilot.jsonl`) + Multi-Model Orchestration Trajectories:** 20 standardized econometric Model Cards (`FEER`, `BEER`, `NATREX`, `PPP`, `UIP/Carry`, `Taylor Rule`, `HLW r*`, `Nelson-Siegel`, `Sovereign DSA`, `LPPL`, etc.) plus worked multi-turn `search_model_registry` → `run_econometric_model` → divergence-reconciliation SFT traces included in `sft_train.jsonl` / `sft_eval.jsonl`.

## The Ten Sample Simulations (Model v7.0)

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

| File | HF Config | Split | Rows | Description |
|---|---|---|---:|---|
| `train.jsonl` | `default` | train | 240 | Full 47-series Layer A records (8 shocks × 30 countries, Q1–Q20) |
| `eval.jsonl` | `default` | eval | 60 | Full 47-series Layer A records (2 OOD shocks × 30 countries, Q1–Q20) |
| `sft_train.jsonl` | `sft` | train | 380 | Ready-to-train Qwen4/ChatML multi-task `messages` SFT split (16 core series + comparisons + tool-use + RAG model orchestration) |
| `sft_eval.jsonl` | `sft` | eval | 93 | Held-out Qwen4/ChatML multi-task `messages` eval split |
| `rlvr_train.jsonl` | `rlvr` | train | 268 | Native GRPO / RLVR verifiable prompt + ground-truth targets |
| `rlvr_eval.jsonl` | `rlvr` | eval | 66 | Held-out GRPO / RLVR evaluation verifier targets |
| `train_qa.jsonl` | `qa` | train | 280 | Shock-grounded, globally unique QA pairs (0 conflicts) |
| `eval_qa.jsonl` | `qa` | eval | 70 | Held-out shock-grounded QA pairs (0 train collisions) |
| `tool_use_examples.jsonl` | `tool_use` | train | 44 | Native OpenAI/Qwen4 `messages` + `tools` multi-turn + refusal traces |
| `model_registry_pilot.jsonl` | `model_registry` | train | 20 | Pilot RAG Model Cards (FEER, BEER, Taylor, DSA, LPPL, etc.) |
| `UNITS.md` | — | — | — | Complete 47-series unit, sign, duration, and v7 target-path reference |

**The model is not included.** Paths are impulse responses versus a model baseline, not forecasts and not investment advice.

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (training allowed with attribution to RoboMacro). See `LICENSE.md`.
