# Asymmetric Exponential Turnpike Behavior in Nonlinear Optimal Control through Localized Boundary Sensitivity

- Paper: [2612.36531](https://arxiv.org/abs/2612.36531v1)
- Authors: Mainak Pal, Chih-Yuan Chiu, Vijay Gupta
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2864
- Topics: Engine Control & ML

## Abstract

Long-horizon optimal trajectories often remain near an optimal steady state except near initial and terminal times, a phenomenon known as the turnpike property. For nonlinear problems, dissipativity- and sensitivity-based analyses rely on storage functions and auxiliary value function bounds or uniform conditioning along the solution, which are not verifiable a priori. Linearization-based analyses require local convexity and controllability, often violated in economic MPC. We prove a discrete-time exponential turnpike theorem using steady-state and boundary data without these requirements. We certify uniform well-conditioning across all horizon lengths via a matrix inequality allowing an indefinite Lagrangian Hessian, stabilizability, and initial and terminal block conditions. For sufficiently small boundary residuals, we establish a locally unique KKT point whose primal part is a strict local minimizer. Its steady-state deviation is bounded by two exponential terms with a common decay rate and amplitudes proportional to the initial and terminal residuals, separately quantifying asymmetric approach and departure durations. Numerical examples illustrate our results.

## Summary (pipeline, original wording)

- **Problem:** For nonlinear problems, dissipativity- and sensitivity-based analyses rely on storage functions and auxiliary value function bounds or uniform conditioning along the solution, which are not verifiable a priori.
- **Method:** For nonlinear problems, dissipativity- and sensitivity-based analyses rely on storage functions and auxiliary value function bounds or uniform conditioning along the solution, which are not verifiable a priori.
- **Key result:** Numerical examples illustrate our results.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Long-horizon optimal trajectories often remain near an optimal steady state except near initial and terminal times, a phenomenon known as the turnpike property.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.36531v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We prove a discrete-time exponential turnpike theorem using steady-state and boundary data without these requirements.; We certify uniform well-conditioning across all horizon lengths via a matrix inequality allowing an indefinite Lagrangian Hessian, stabilizability, and initial and terminal block conditions.; For sufficiently small boundary residuals, we establish a locally unique KKT point whose primal part is a strict local minimizer.; Its steady-state deviation is bounded by two exponential terms with a common decay rate and amplitudes proportional to the initial and terminal residuals, separately quantifying asymmetric approach and departure duration
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
