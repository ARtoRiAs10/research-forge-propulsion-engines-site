# Guaranteed Transfer of Tabular Q-Learning Policies to Continuous Spaces under Incremental Stability

- Paper: [2612.44647](https://arxiv.org/abs/2612.44647v1)
- Authors: P Sangeerth, Pushpak Jagtap
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3081
- Topics: Engine Control & ML, ICE & Hybrid Powertrains

## Abstract

Tabular Q-learning offers convergence guarantees for optimal policy synthesis, but applying it to continuous-space systems requires learning on a discretized model. Due to quantization errors, a policy synthesized on the discrete-space model may not satisfy the specification on the continuous-space system. This paper presents a framework that transfers policies synthesized on a discrete-space model to a continuous-space system for a class of incrementally stabilizable systems, with formal guarantees of specification satisfaction. A low-level feedback controller renders the continuous-space system incrementally input-to-state stable ($δ$-ISS) with respect to an external input, and a high-level tabular Q-learning agent, trained on the discrete-space model of this incrementally stabilized system, generates a sequence of external inputs that is applied open-loop to the continuous closed-loop system. We derive a sufficient condition on the grid resolution under which the continuous trajectory remains within a bound $ε$ of the discrete trajectory. Using this bound, we show that the continuous-space system satisfies the original reach-avoid-stay or stability specification, and that its discounted return differs from the value predicted by the discrete model by $\mathcal{O}(ε)$. The framework is illustrated in simulation on an omnidirectional robot, a two-degree-of-freedom helicopter, and an inverted pendulum. Videos are available at https://youtu.be/hBAsAopkTe8

## Summary (pipeline, original wording)

- **Problem:** Tabular Q-learning offers convergence guarantees for optimal policy synthesis, but applying it to continuous-space systems requires learning on a discretized model.
- **Method:** This paper presents a framework that transfers policies synthesized on a discrete-space model to a continuous-space system for a class of incrementally stabilizable systems, with formal guarantees of specification satisfaction.
- **Key result:** Videos are available at https://youtu.be/hBAsAopkTe8
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We derive a sufficient condition on the grid resolution under which the continuous trajectory remains within a bound $ε$ of the discrete trajectory.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathcal{O}(ε)$
- **Source:** https://arxiv.org/abs/2612.44647v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We derive a sufficient condition on the grid resolution under which the continuous trajectory remains within a bound $ε$ of the discrete trajectory.; Using this bound, we show that the continuous-space system satisfies the original reach-avoid-stay or stability specification, and that its discounted return differs from the value predicted by the discrete model by $\ma
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
