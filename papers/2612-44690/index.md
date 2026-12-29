# PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems

- Paper: [2612.44690](https://arxiv.org/abs/2612.44690v1)
- Authors: Amit Joshi, Bastien Maubert, Aniello Murano
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3023
- Topics: Engine Control & ML

## Abstract

We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \emph{priority signal} reflecting the urgency of its resource needs, without requiring it to disclose its internal state variables. Based on the agents' priority signals, a coordinator computes a scalar \emph{stress signal}, which the agents use together with their own priority signals to determine their resource utilization decisions. This design enables decentralized policy execution with only one round of communication. We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism. Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity. We evaluate the approach through a case study of electric-vehicle charging. The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.

## Summary (pipeline, original wording)

- **Problem:** We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources.
- **Method:** To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC).
- **Key result:** The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44690v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources.; To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC).; We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism.; Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity.; We evaluate the approach through a case study of electric-vehicle charging.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
