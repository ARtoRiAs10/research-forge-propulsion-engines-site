# Learning-Guided Formal Abstractions for Policy Synthesis in Stochastic Systems

- Paper: [2612.29810](https://arxiv.org/abs/2612.29810v1)
- Authors: Mahdi Nazeri, Thom Badings, Joost-Pieter Katoen, Sebastian Trimpe, Sadegh Soudjani, Anne-Kathrin Schmuck, Alessandro Abate
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2628
- Topics: Engine Control & ML

## Abstract

We study nonlinear stochastic control problems with reach-avoid objectives, modeled as Markov decision processes (MDPs) over continuous state-action spaces. Our goal is to compute a policy with a certified lower bound on its probability of satisfying a given reach-avoid objective. Formal abstraction methods provide such guarantees but often scale poorly, as discretizing the state-action space leads to prohibitively large abstract models. By contrast, reinforcement learning (RL) scales better but provides no such guarantees. We introduce learning-guided abstractions, which combine the learning abilities of RL with the guarantees of formal abstractions. Specifically, we use an RL policy to identify a small region of promising state-action pairs and construct a sound abstraction only over this region. This abstraction is represented as a set-valued MDP, on which we synthesize an optimal policy that can be refined to the continuous MDP with a certified lower bound on its reach-avoid probability. Crucially, RL guides where abstraction effort is spent, while formal abstraction guarantees correctness of the synthesized policy. Across benchmarks with up to 8-dimensional states, learning-guided abstractions reduce the number of abstract state-action pairs by up to three orders of magnitude while retaining tight probabilistic guarantees, enabling policy synthesis at resolutions and problem sizes for which standard exhaustive abstractions are prohibitive.

## Summary (pipeline, original wording)

- **Problem:** We study nonlinear stochastic control problems with reach-avoid objectives, modeled as Markov decision processes (MDPs) over continuous state-action spaces.
- **Method:** We introduce learning-guided abstractions, which combine the learning abilities of RL with the guarantees of formal abstractions.
- **Key result:** Across benchmarks with up to 8-dimensional states, learning-guided abstractions reduce the number of abstract state-action pairs by up to three orders of magnitude while retaining tight probabilistic guarantees, enabling policy synthesis at resolutions and problem sizes for which standard exhaustive abstractions are prohibitive.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29810v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study nonlinear stochastic control problems with reach-avoid objectives, modeled as Markov decision processes (MDPs) over continuous state-action spaces.; By contrast, reinforcement learning (RL) scales better but provides no such guarantees.; We introduce learning-guided abstractions, which combine the learning abilities of RL with the guarantees of formal abstractions.; Specifically, we use an RL policy to identify a small region of promising state-action pairs and construct a sound abstraction only over this region.; This abstraction is represented as a set-valued MDP, on which we synthesize an optimal policy that can be refined to the continuous MDP with a certified lower bound on its reach-avoid probability.; Across benchmarks with up to 8-dimensional states, learning-guided abstractions reduce the number of abstract state-action pairs by up to three orders of magnitude while retaining tight probabilistic guarantees, enabling
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
