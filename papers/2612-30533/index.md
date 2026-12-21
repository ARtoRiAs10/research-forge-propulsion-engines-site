# A New Approach of State Parametrization for Data-Driven Output Feedback LQR

- Paper: [2612.30533](https://arxiv.org/abs/2612.30533v1)
- Authors: Qihua Chen, Mingxiang Liu, Lili Wang, Zhiyun Lin, Minyue Fu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.2742
- Topics: Engine Control & ML

## Abstract

This paper develops a new state parametrization approach for data-driven output feedback linear quadratic regulator (LQR) design for unknown continuous-time multi-input multioutput systems. Unlike previous state parametrization methods based on Luenberger observers, the proposed Sylvester equation construction asymptotically represents the unavailable state using a directly generated filtered-state vector. For a n-dimensional system with m inputs and p outputs, the construction uses m input-driven n-dimensional filters and one output-driven n-dimensional filter, and its state parametrization matrix is full row rank by construction. The resulting learning equations reduce the computational burden and relax the solvability conditions of the conventional full p output-driven filters based value iteration (VI) formulation, without requiring column-pivoted QR decomposition for component selection before learning. The approach applies to stabilizable and observable plants. Convergence is established for the ideal error-free parametrization through an auxiliary LQR system. The performance analysis explicitly accounts for the state parametrization transient and establishes exponential decay of the gap between the implemented cost and the optimal cost of the original LQR problem. A numerical example illustrates the state parametrization and control performance.

## Summary (pipeline, original wording)

- **Problem:** The performance analysis explicitly accounts for the state parametrization transient and establishes exponential decay of the gap between the implemented cost and the optimal cost of the original LQR problem.
- **Method:** This paper develops a new state parametrization approach for data-driven output feedback linear quadratic regulator (LQR) design for unknown continuous-time multi-input multioutput systems.
- **Key result:** The resulting learning equations reduce the computational burden and relax the solvability conditions of the conventional full p output-driven filters based value iteration (VI) formulation, without requiring column-pivoted QR decomposition for component selection before learning.
- **Claimed novelty:** This paper develops a new state parametrization approach for data-driven output feedback linear quadratic regulator (LQR) design for unknown continuous-time multi-input multioutput systems.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30533v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: For a n-dimensional system with m inputs and p outputs, the construction uses m input-driven n-dimensional filters and one output-driven n-dimensional filter, and its state parametrization matrix is full row rank by cons
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
