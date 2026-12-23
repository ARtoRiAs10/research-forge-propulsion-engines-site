# Design and training of error-robust large-scale AI models for zero-touch deployment on photonic tensor train accelerators

- Paper: [2612.36956](https://arxiv.org/abs/2612.36956v1)
- Authors: Anferney Walther, Matěj Hejda, Thomas Van Vaerenbergh, Fabian Böhm
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3142
- Topics: Engine Control & ML

## Abstract

Photonic tensor train AI accelerators promise to reduce the energy demand and computation cost of inference for AI models. However, hardware non-idealities introduce errors that significantly deteriorate model accuracy when deployed on photonic accelerators, especially for large models. While errors can be partly mitigated by characterizing all non-idealities, this requires time- and cost-intensive calibration for each individual accelerator chip. We demonstrate a digital twin framework for training error-robust AI models in a hardware-aware way for zero-touch deployment, i.e., without individual chip calibration. For machine vision tasks assuming typical non-idealities, we demonstrate in simulation tensor train models corresponding to multilayer perceptrons with up to 1.3 million parameters deployed on photonic accelerators without any calibration. For Fashion-MNIST, 90% of simulated photonic chips achieve an accuracy within 2 percentage points of the corresponding model running on a digital computer.

## Summary (pipeline, original wording)

- **Problem:** However, hardware non-idealities introduce errors that significantly deteriorate model accuracy when deployed on photonic accelerators, especially for large models.
- **Method:** However, hardware non-idealities introduce errors that significantly deteriorate model accuracy when deployed on photonic accelerators, especially for large models.
- **Key result:** Photonic tensor train AI accelerators promise to reduce the energy demand and computation cost of inference for AI models.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, hardware non-idealities introduce errors that significantly deteriorate model accuracy when deployed on photonic accelerators, especially for large models.
- **Datasets:** MNIST
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.36956v1
- **Key numbers:**
  - 1.3 reported value — For machine vision tasks assuming typical non-idealities, we demonstrate in simulation tensor train models corresponding to multilayer perceptrons with up to 1.3 million parameters deployed on photoni (source: https://arxiv.org/abs/2612.36956v1)
  - 90 reported value (%) — For Fashion-MNIST, 90% of simulated photonic chips achieve an accuracy within 2 percentage points of the corresponding model running on a digital computer. (source: https://arxiv.org/abs/2612.36956v1)
  - 2 reported value (percent) — For Fashion-MNIST, 90% of simulated photonic chips achieve an accuracy within 2 percentage points of the corresponding model running on a digital computer. (source: https://arxiv.org/abs/2612.36956v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: While errors can be partly mitigated by characterizing all non-idealities, this requires time- and cost-intensive calibration for each individual accelerator chip.; We demonstrate a digital twin framework for training error-robust AI models in a hardware-aware way for zero-touch deployment, i.e., without individual chip calibration.; For machine vision tasks assuming typical non-idealities, we demonstrate in simulation tensor train models corresponding to multilayer perceptrons with up to 1.3 million parameters deployed on photonic accelerators witho
- Inputs: paper abstract and metadata; dataset: MNIST
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
