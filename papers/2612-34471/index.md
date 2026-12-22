# Uncertainty-Aware and Risk-Controlled Identification of Abnormal Parametric Changes in Space Launcher Electrical Valve Actuators

- Paper: [2612.34471](https://arxiv.org/abs/2612.34471v1)
- Authors: Luis Basora, Julien Demange-Chryst, Sebastien Priotto, Mohammad Ghousein, Serge Le Gonidec
- Published: 2026-12-21 · Venue: Proceedings of the European Conference of the PHM Society, Vol. 9, No. 1, pp. 1-13 (2026)
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2799
- Topics: Engine Control & ML, ICE & Hybrid Powertrains

## Abstract

In the context of health monitoring for the next generation of reusable space launchers, this work presents an uncertainty-aware method for detecting and diagnosing off-nominal parameter variations in the electrical system that drives engine valves. The study relies on data generated from a physics-based model, where deviations of nine key parameters simulate realistic faults and degradations. The proposed pipeline combines domain-driven segmentation to isolate valve-motion intervals, automated statistical feature extraction, and multiclass gradient-boosting-based classification, together with out-of-distribution detection using an isolation forest. To enable uncertainty-aware decisions with user-defined confidence levels, all predictive stages are calibrated through a learn-then-test risk-control framework, providing finite-sample guarantees for out-of-distribution rejection, fault detection, and diagnosis via prediction sets. Numerical results on the available data demonstrate the effectiveness of the pipeline and an improvement over our previously published approach. However, a class-separability analysis reveals intrinsic limitations of the available signals for near-nominal fault classes, underscoring the need for improved observability or alternative modeling assumptions in future real-data deployments.

## Summary (pipeline, original wording)

- **Problem:** However, a class-separability analysis reveals intrinsic limitations of the available signals for near-nominal fault classes, underscoring the need for improved observability or alternative modeling assumptions in future real-data deployments.
- **Method:** The study relies on data generated from a physics-based model, where deviations of nine key parameters simulate realistic faults and degradations.
- **Key result:** Numerical results on the available data demonstrate the effectiveness of the pipeline and an improvement over our previously published approach.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** However, a class-separability analysis reveals intrinsic limitations of the available signals for near-nominal fault classes, underscoring the need for improved observability or alternative modeling assumptions in future real-data deployments.
- **Limitations:** However, a class-separability analysis reveals intrinsic limitations of the available signals for near-nominal fault classes, underscoring the need for improved observability or alternative modeling assumptions in future real-data deployments.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34471v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, deploy, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In the context of health monitoring for the next generation of reusable space launchers, this work presents an uncertainty-aware method for detecting and diagnosing off-nominal parameter variations in the electrical syst; To enable uncertainty-aware decisions with user-defined confidence levels, all predictive stages are calibrated through a learn-then-test risk-control framework, providing finite-sample guarantees for out-of-distribution
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
