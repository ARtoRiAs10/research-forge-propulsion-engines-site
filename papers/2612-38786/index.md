# Structure-Preserving Graph Neural Operators for Dynamic State Estimation and Rare-Event Stability Assessment Under Heavy-Tailed Disturbances

- Paper: [2612.38786](https://arxiv.org/abs/2612.38786v1)
- Authors: Huy Hoang Le, Guang Lin, Kim-Anh Nguyen
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.3641
- Topics: Engine Control & ML

## Abstract

Heavy-tailed disturbances and sparse synchrophasor measurements complicate dynamic state estimation and short-horizon stability assessment. This paper proposes a structure-preserving probabilistic graph neural operator that reconstructs unmetered generator trajectories and quantifies stability-boundary crossing risk without hidden-state training labels. Parameterizing trajectories in reduced center-of-inertia coordinates enforces discrete kinematic consistency and yields a tractable trajectory density. A two-scale characteristic cross-ratio regularizes jump-index inference under Gaussian noise, while algebraic recalibration accommodates dispatch mismatch. Directional energy probes guide a bounded-weight importance sampler with a cross-fitted control variate whose nominal expectation admits exact evaluation in linear time. Cross-grid experiments show transferable reconstruction, although predictive coverage remains sensitive to network mismatch and finite-window jump-index recovery remains limited. Directional sampling improves crossing-probability estimation under matched computational budgets and improves first-passage-time estimation at matched rollout counts. Propagating posterior uncertainty substantially alters crossing estimates even when reconstructed and oracle states yield similar conditional risks, and state-space coverage calibration does not establish downstream risk calibration. Independent dynamic simulations reveal that the discrimination and operational lead time of contingency screening depend on the operating regime.

## Summary (pipeline, original wording)

- **Problem:** Heavy-tailed disturbances and sparse synchrophasor measurements complicate dynamic state estimation and short-horizon stability assessment.
- **Method:** This paper proposes a structure-preserving probabilistic graph neural operator that reconstructs unmetered generator trajectories and quantifies stability-boundary crossing risk without hidden-state training labels.
- **Key result:** Parameterizing trajectories in reduced center-of-inertia coordinates enforces discrete kinematic consistency and yields a tractable trajectory density.
- **Claimed novelty:** Directional sampling improves crossing-probability estimation under matched computational budgets and improves first-passage-time estimation at matched rollout counts.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Cross-grid experiments show transferable reconstruction, although predictive coverage remains sensitive to network mismatch and finite-window jump-index recovery remains limited.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.38786v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Directional sampling improves crossing-probability estimation under matched computational budgets and improves first-passage-time estimation at matched rollout counts.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
