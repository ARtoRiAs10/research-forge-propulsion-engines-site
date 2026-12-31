# Stability Assessment Fidelity of EMT Simulations under Critical Damping Adjustment

- Paper: [2612.48484](https://arxiv.org/abs/2612.48484v1)
- Authors: Xiaoyu Peng, Xi Ru, Zhongze Li, Feng Liu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Electromagnetic transient (EMT) simulation plays an increasingly important role in power-system stability assessment. Since switching events in converter-interfaced resources can cause numerical oscillations, practical EMT solvers usually use critical damping adjustment (CDA) to suppress them. However, CDA also introduces artificial numerical damping that can mask physical instabilities. Specifically, CDA is implemented by replacing a trapezoidal-rule (TR) step around a switching discontinuity with two backward-Euler (BE) half-steps. Repeated activations can, therefore, accumulate damping and reverse the simulated stability classification. In this regard, this paper quantifies the cumulative modal damping induced by CDA and derives the corresponding hyperstability boundary. It further reveals how CDA affects system-level stability assessment through two hidden pathways: global CDA across all regions modifying boundary-information exchange, and converter-mediated power redistribution changing the response of coupled devices and triggering nonlinear operating-mode transitions. For closed-source EMT solvers, we develop an assessment workflow for black-box solvers that combines damping-ratio screening, targeted time-step refinement, and modal-growth-rate extrapolation. The proposed method estimates physical modal stability using a small number of large-step simulations. It requires neither fine-step reference simulations nor access to internal solver information, making it suitable for system operators using commercial solvers.

## Summary (pipeline, original wording)

_No summary generated._
