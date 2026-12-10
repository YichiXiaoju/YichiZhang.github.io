---
layout: profile
title: "Selected Projects"
permalink: /projects/
---

## What Dr. GRPO and DAPO Change in GRPO

*Team course project, CS 8803 Deep Reinforcement Learning, Georgia Tech · Fall 2026*

Dr. GRPO and DAPO report their gains for whole recipes on 7B–32B models. We trained OLMo 2 1B on GSM8K and changed one component at a time, giving every run the same budget of 3.45M generated tokens, including samples that Dynamic Sampling discards. Main comparisons use three training seeds; we trained about 50 runs in total.

- **Dynamic Sampling** helped on every seed (+4.6 points over GRPO) and accounts for most of the full DAPO-style recipe's gain (+4.4).
- **Dr. GRPO:** removing reward standardization helped (+3.3), but the full objective did not (−1.7). **Clip-Higher** gave no gain, because under this setup few tokens reach the clip bound.
- **Length-cap lock-in:** we diagnosed a failure mode in which runs answer and then write until the cap. Masking the gradient after the answer, or applying DAPO's overlong penalty only within mixed-reward groups, prevented it on all three seeds; the latter also gained 3.9 points.

[Report (PDF)]({{ '/files/grpo-dapo-ablation-report.pdf' | relative_url }}) · [Code](https://github.com/YichiXiaoju/cs8803-grpo-ablation) · [Results and figures](https://github.com/YichiXiaoju/cs8803-grpo-ablation/tree/main/studies/ice_1b_ablation/results)

## Tencent Uni-Rec Challenge (TAAC 2026)

*KDD Cup 2026 · Spring 2026*

Post-click conversion-rate prediction from user, item and context features plus four domains of user behavior sequences. I designed parts of a hybrid Transformer that combines behavior sequences with feature interactions. Over about 20 single-change iterations, online AUC rose from 0.8130 to **0.8231**. The largest gains came from time-aware conditioning: FiLM modulation of static features and behavior events by request time, and a user-staleness signal.

[Code](https://github.com/YichiXiaoju/Tencent_AD_Competition) · [Competition](https://algo.qq.com/)

## Molecule Optimization with LLMs and Genetic Algorithms

*Course project · with Xiang Liu and Xingtong Zhou*

Asking a language model for drug-like molecules tends to produce ones that could never exist. We paired LLM-driven crossover and mutation with a genetic algorithm (building on MolLEO), so candidates stay chemically valid, checked with RDKit, while still being novel. We reproduced and extended the single-objective study across 12 TDC oracle tasks, comparing a large general model (Gemini 1.5 Pro) against a smaller chemistry-specialist (ChemDFM) on top-10 AUC. Gemini 1.5 Pro ranked best overall and beat the heuristics-based Graph-GA, while ChemDFM showed a domain-specific model can win on the hardest objectives at a fraction of the inference cost.

[Report (PDF)]({{ '/files/molleo-report.pdf' | relative_url }})
