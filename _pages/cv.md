---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

## Education

**Georgia Institute of Technology** · Atlanta, GA<br>
M.S. in Computational Science and Engineering · Aug 2026 – May 2028 (expected)

**Stony Brook University** · Stony Brook, NY<br>
B.S. in Applied Mathematics and Statistics · Aug 2024 – May 2026<br>
GPA: 3.95/4.00 · Summa Cum Laude

**Anhui University** · Hefei, China<br>
B.S. in Applied Statistics · Sep 2022 – Jun 2024<br>
Weighted GPA: 4.03/5.00

## Research Experience

### Machine Learning Research Intern

**Academy of Mathematics and Systems Science, Chinese Academy of Sciences** · Jun – Aug 2025<br>
Advisor: Prof. Qingpei Hu

- Built a shared NumPy and PyTorch framework to benchmark four robust regression algorithms: TORRENT, TRIP, BRHT, and CRR.
- Developed adaptive trimming to estimate the corruption ratio during training. The improved CRR variant converged in 6 iterations versus 9 for the original method under 40–50% adversarial corruption.

### Undergraduate Research Assistant

**AI Research for Science Lab, Stony Brook University** · Oct 2024 – May 2025<br>
Advisor: Prof. Yi Liu

- **RL-Guider:** Reproduced baselines across 16 evaluation tasks and contributed data preprocessing, visualization, and performance-curve analysis to the Findings of ACL 2025 paper.
- **MolLEO:** Extended the evaluation to Gemini 1.5 Pro and ChemDFM across 12 molecular optimization benchmarks. The LLM-guided approach outperformed Graph-GA on 9 of 12 tasks by Top-10 AUC.

## Engineering Experience

### AI Agent Intern (Part-time)

**Spacetime Tunnel Information Technology Co., Ltd.** · Jun – Aug 2025

- Shipped multi-stage LLM workflows that turn product requirements into internal reports and marketing decks.
- Built a pipeline for themed video production using LLM-based content filtering and synthesis with image and video generation APIs.

## Selected Projects

### Large-Scale Ads Ranking · TAAC 2026

*Mar – May 2026*

- Designed a hybrid Transformer with gated cross-attention and target-aware sequence aggregation for CTR and pCVR ranking. Architecture and feature iterations raised validation AUC from 0.8146 to above 0.823.
- Set up BF16 training for a 368M-parameter model, using Adagrad for sparse embeddings and AdamW for dense layers.

### Generative Modeling Framework

*Sep – Oct 2025*

- Implemented DDPM, DDIM, Flow Matching, and Rectified Flow in PyTorch with shared training, sampling, and evaluation interfaces.
- Ran controlled experiments on CIFAR-10 to compare sample fidelity, training stability, and sampling behavior. [Code](https://github.com/YichiXiaoju/Generative_Model_CIFAR-10)

## Publications

{% include publication-list.html %}

## Technical Skills

- **Languages:** Python, Java, R, MATLAB
- **Machine learning:** PyTorch, Transformers, LLMs, recommender systems, reinforcement learning, diffusion models, flow matching
- **Scientific computing:** NumPy, Pandas, SciPy, scikit-learn, RDKit
- **Tools and infrastructure:** Git, GitHub Actions, Linux, CUDA, Conda, pytest, BF16 mixed-precision training

## Selected Honors

- Full Merit Scholarship, Stony Brook University, 2024
- Honorable Mention, Interdisciplinary Contest in Modeling (ICM), 2024
