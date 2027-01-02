# Physics-informed and safe reinforcement learning for power and energy systems: A critical review

- Paper: [2612.34338](https://arxiv.org/abs/2612.34338v1)
- Authors: Eduardo J. Salazar, Josh Eichman, Mario Martín, Mauro Jurado, Ali Agga, Dimitrios Lagos, Maite Etxandi-Santolaya, Khaled Laadjal
- Published: 2026-12-21 · Venue: Renewable and Sustainable Energy Reviews 247 (2027) 117787
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.3987
- Topics: ICE & Hybrid Powertrains, Engine Control & ML, Thermodynamic Cycles

## Abstract

Reinforcement learning (RL) is a machine-learning approach to sequential decision-making in which an agent improves its control policy through interaction with a dynamic environment. This capability is attractive for power and energy systems, where renewable integration, distributed energy resources, storage, electric vehicles, flexible demand, and sector coupling create high-dimensional, time-dependent decision problems that are difficult to prescribe in advance. Conventional RL, however, does not inherently encode governing physics or enforce stability, thermal, device, comfort, and degradation constraints. Physics-informed RL and safe RL address this limitation by incorporating domain knowledge through structured observations, reward and cost terms, model-based rollouts, graph-based representations, structured policy architectures, constrained optimization, safety layers, and formal certificates. This critical review examines 142 core studies and eight contextual comparators across power-system operation, optimal power flow and dispatch, microgrids and multi-energy systems, electric mobility and storage, buildings, and demand-side flexibility. Hybrid architectures provide the most transparent allocation of functions: physical models and priors support representation, sample efficiency, and structured generalization within their stated validity regions, while a separate constraint-handling mechanism restricts the actions applied to the system. The principal unresolved issues are model-validity specification, transfer across networks and operating regimes, comparability of safety claims, reproducibility, lifecycle effects, and the lack of hardware and field validation. The review derives design criteria for architecture selection and a sequence of validation steps for deployment.

## Summary (pipeline, original wording)

- **Problem:** This capability is attractive for power and energy systems, where renewable integration, distributed energy resources, storage, electric vehicles, flexible demand, and sector coupling create high-dimensional, time-dependent decision problems that are difficult to prescribe in advance.
- **Method:** This capability is attractive for power and energy systems, where renewable integration, distributed energy resources, storage, electric vehicles, flexible demand, and sector coupling create high-dimensional, time-dependent decision problems that are difficult to prescribe in advance.
- **Key result:** Reinforcement learning (RL) is a machine-learning approach to sequential decision-making in which an agent improves its control policy through interaction with a dynamic environment.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Conventional RL, however, does not inherently encode governing physics or enforce stability, thermal, device, comfort, and degradation constraints.; Physics-informed RL and safe RL address this limitation by incorporating domain knowledge through structured observations, reward and cost terms, model-based rollouts, graph-based representations, structured policy architectures, constrained optimization, safety layers, and formal certificates.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34338v1
- **Key numbers:**
  - 142 reported value — This critical review examines 142 core studies and eight contextual comparators across power-system operation, optimal power flow and dispatch, microgrids and multi-energy systems, electric mobility a (source: https://arxiv.org/abs/2612.34338v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Physics-informed RL and safe RL address this limitation by incorporating domain knowledge through structured observations, reward and cost terms, model-based rollouts, graph-based representations, structured policy archi; The review derives design criteria for architecture selection and a sequence of validation steps for deployment.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
