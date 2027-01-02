# PiP-X revisited: Online global feedback motion planning in dynamic workspaces using forward reachable funnels

- Paper: [2612.40079](https://arxiv.org/abs/2612.40079v1)
- Authors: Mohamed Khalid M Jaffar, Yi-Hsuan Chen, Michael Otte
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #11 · Score: 0.3476
- Topics: Engine Control & ML, Turbomachinery

## Abstract

Computing kinodynamically feasible motion plans and repairing them on-the-fly as the environment changes is a challenging, yet relevant problem in robot navigation. We propose an online sampling-based motion replanning algorithm using finite-time invariant sets, commonly referred to as `funnels'. We combine concepts from dynamical systems analysis, sampling-based planning, and graph-search methods to create a single framework that enables long-horizon feedback motion planning with online replanning for robots with nonlinear dynamics in dynamic workspaces. A volumetric roadmap of funnel-edges is built in the configuration space using sampling-based methods and the optimal sequencing of funnel-edges (funnel-path) from robot configuration to a desired goal region is determined by computing the shortest-path subgraph (tree) in the constructed funnel roadmap. Formally certifying the stability of closed-loop trajectories using invariant set theory and Lyapunov sublevel sets ensures invariance of the set-based funnel-paths, hence providing collision-free safety guarantees. Though not required, our method uses a pre-computed library of motion primitives to speedup online computation of feedback motion plans that are volumetric in nature. We introduce a novel directed-graph data structure to represent the funnel roadmap and its inter-sequenceability, helping us leverage graph-based incremental search to quickly rewire kinodynamically feasible and controllable motion plans on-the-fly in response to changes in the environment. We validate our approach in simulation on a unicycle, cart-pole, and a quadrotor system in a variety of scenarios within a maze, road, and a random forest environment. Using Monte Carlo trials, we evaluate the performance in terms of algorithm success, traversed trajectory length, and runtime.

## Summary (pipeline, original wording)

- **Problem:** Computing kinodynamically feasible motion plans and repairing them on-the-fly as the environment changes is a challenging, yet relevant problem in robot navigation.
- **Method:** We propose an online sampling-based motion replanning algorithm using finite-time invariant sets, commonly referred to as `funnels'.
- **Key result:** Using Monte Carlo trials, we evaluate the performance in terms of algorithm success, traversed trajectory length, and runtime.
- **Claimed novelty:** We introduce a novel directed-graph data structure to represent the funnel roadmap and its inter-sequenceability, helping us leverage graph-based incremental search to quickly rewire kinodynamically feasible and controllable motion plans on-the-fly in response to changes in the environment.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40079v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose an online sampling-based motion replanning algorithm using finite-time invariant sets, commonly referred to as `funnels'.; We combine concepts from dynamical systems analysis, sampling-based planning, and graph-search methods to create a single framework that enables long-horizon feedback motion planning with online replanning for robots wit; A volumetric roadmap of funnel-edges is built in the configuration space using sampling-based methods and the optimal sequencing of funnel-edges (funnel-path) from robot configuration to a desired goal region is determin; We introduce a novel directed-graph data structure to represent the funnel roadmap and its inter-sequenceability, helping us leverage graph-based incremental search to quickly rewire kinodynamically feasible and controll; We validate our approach in simulation on a unicycle, cart-pole, and a quadrotor system in a variety of scenarios within a maze, road, and a random forest environment.; Using Monte Carlo trials, we evaluate the performance in terms of algorithm success, traversed trajectory length, and runtime.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
