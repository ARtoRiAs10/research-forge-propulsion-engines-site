# Globally Convergent Federated LQR for Heterogeneous Dynamics

- Paper: [2612.31165](https://arxiv.org/abs/2612.31165v1)
- Authors: Jongmin Lee, Nikolai Matni
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2662
- Topics: Thermodynamic Cycles, Engine Control & ML

## Abstract

We study the client drift issue in the federated LQR problem with heterogeneous dynamical systems. In federated learning, agents perform multiple updates on their local servers and periodically communicate with the central server for privacy and communication efficiency. However, these local updates induce client drift under heterogeneous dynamics, causing local iterates to move toward locally optimal solutions and potentially leading to unstable convergence. In this work, we propose federated LQR methods that converge to a globally optimal controller under a sufficiently small heterogeneity bound. To our knowledge, these are the first global convergence results that address client drift in federated LQR.

## Summary (pipeline, original wording)

- **Problem:** We study the client drift issue in the federated LQR problem with heterogeneous dynamical systems.
- **Method:** In this work, we propose federated LQR methods that converge to a globally optimal controller under a sufficiently small heterogeneity bound.
- **Key result:** To our knowledge, these are the first global convergence results that address client drift in federated LQR.
- **Claimed novelty:** To our knowledge, these are the first global convergence results that address client drift in federated LQR.
- **Confidence:** 0.728
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, these local updates induce client drift under heterogeneous dynamics, causing local iterates to move toward locally optimal solutions and potentially leading to unstable convergence.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31165v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the client drift issue in the federated LQR problem with heterogeneous dynamical systems.; In this work, we propose federated LQR methods that converge to a globally optimal controller under a sufficiently small heterogeneity bound.; To our knowledge, these are the first global convergence results that address client drift in federated LQR.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
