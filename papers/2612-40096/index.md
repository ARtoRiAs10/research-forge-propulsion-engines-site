# Monotonicity in Sensor Scheduling for Remote State Estimation over Hidden Markov Channels

- Paper: [2612.40096](https://arxiv.org/abs/2612.40096v1)
- Authors: Koei Mitsuhashi, Hampei Sasahara
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2871
- Topics: Combustion & Chemical Kinetics

## Abstract

This study considers sensor scheduling for remote state estimation over an unreliable channel with a hidden Markovian mode. A scheduler selects actions based on the time elapsed since the last successful transmission (holding time), observed through acknowledgment feedback from a remote estimator, to balance estimation performance and action cost. While structural monotonicity has been established in various settings with observable channel modes, standard monotonicity arguments fail under partial observability because the holding-time transition kernel violates total positivity of order two. In this paper, we restore the order-preserving property of the transition kernel by introducing a novel technique called state-space folding. This enables us to prove that the value function is increasing in the holding time and in the belief with respect to the monotone likelihood ratio (MLR) order. Furthermore, in an optimal stopping formulation, we prove that the stopping region is an MLR upper set that expands with the holding time. Leveraging this structure, we develop a computationally efficient policy design algorithm that optimizes a low-dimensional family of structured policies via simultaneous perturbation stochastic approximation. Numerical examples demonstrate near-optimal performance with nearly constant training time as the number of channel modes increases and greater robustness to hyperparameters than unstructured policies.

## Summary (pipeline, original wording)

- **Problem:** This study considers sensor scheduling for remote state estimation over an unreliable channel with a hidden Markovian mode.
- **Method:** In this paper, we restore the order-preserving property of the transition kernel by introducing a novel technique called state-space folding.
- **Key result:** Numerical examples demonstrate near-optimal performance with nearly constant training time as the number of channel modes increases and greater robustness to hyperparameters than unstructured policies.
- **Claimed novelty:** In this paper, we restore the order-preserving property of the transition kernel by introducing a novel technique called state-space folding.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** While structural monotonicity has been established in various settings with observable channel modes, standard monotonicity arguments fail under partial observability because the holding-time transition kernel violates total positivity of order two.
- **Limitations:** While structural monotonicity has been established in various settings with observable channel modes, standard monotonicity arguments fail under partial observability because the holding-time transition kernel violates total positivity of order two.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40096v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we restore the order-preserving property of the transition kernel by introducing a novel technique called state-space folding.; Furthermore, in an optimal stopping formulation, we prove that the stopping region is an MLR upper set that expands with the holding time.; Leveraging this structure, we develop a computationally efficient policy design algorithm that optimizes a low-dimensional family of structured policies via simultaneous perturbation stochastic approximation.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
