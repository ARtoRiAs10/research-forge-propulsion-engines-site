# Safe Policy Improvement Across Projection-Induced Switches

- Paper: [2612.46989](https://arxiv.org/abs/2612.46989v1)
- Authors: Roya Khalili-Amirabadi, Mohsen Jalaeian-Farimani
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2937
- Topics: Engine Control & ML

## Abstract

Projection-based safety filters can prevent continuous feasible policies from realizing a frozen policy-improvement target, even when their class contains an optimal controller. We establish separation and perturbation certificates and derive exact uniform defect floors in scalar and coupled linear--quadratic examples with moving safety constraints. Under switch-band, density and branch-extension assumptions, the minimum weighted defect has order $L^{-1}$ for $L$-Lipschitz policies despite a positive uniform floor. For convex constrained linear systems, feasible nodal improvement and interpolation yield a value-error recursion that tracks both old and updated continuations. A minimax extension quantifies the cost of additional stabilizing restrictions. A separate cone-compatible nodal contraction condition guarantees recursive feasibility and input-to-state stability under bounded model uncertainty, disturbances and actuation error. Exact rational certificates and numerical comparisons illustrate the structural obstruction, value transfer and deployment guarantees.

## Summary (pipeline, original wording)

- **Problem:** Projection-based safety filters can prevent continuous feasible policies from realizing a frozen policy-improvement target, even when their class contains an optimal controller.
- **Method:** We establish separation and perturbation certificates and derive exact uniform defect floors in scalar and coupled linear--quadratic examples with moving safety constraints.
- **Key result:** Projection-based safety filters can prevent continuous feasible policies from realizing a frozen policy-improvement target, even when their class contains an optimal controller.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Under switch-band, density and branch-extension assumptions, the minimum weighted defect has order $L^{-1}$ for $L$-Lipschitz policies despite a positive uniform floor.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $L^{-1}$
- **Source:** https://arxiv.org/abs/2612.46989v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We establish separation and perturbation certificates and derive exact uniform defect floors in scalar and coupled linear--quadratic examples with moving safety constraints.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
