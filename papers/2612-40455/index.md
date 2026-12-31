# Duo-Branch Fuzzy System via DDPG with Shared Rewards for Batch and Neighbor Decisions in Motion Planning

- Paper: [2612.40455](https://arxiv.org/abs/2612.40455v1)
- Authors: Liding Zhang, Jiawen Hu, Teng Sun, Fan Wu, Zhenshan Bing, Jian Huang, Zhonghua Miao, Alois Knoll
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3055
- Topics: Electric Propulsion

## Abstract

Robot motion planning often involves searching high-dimensional, continuous configuration spaces. Popular informed planners such as Batch Informed Trees (BIT*) build graphs from batches of sampled states to prioritize candidate connections. However, valid states are hard to sample in narrow passages, and standard rules for batch size and neighbor count ignore where samples lie in obstacles, even though those samples provide problem-specific information about obstacles. This article introduces Fuzzy Learning Informed Trees (FLIT*), which uses a duo-branch Takagi--Sugeno--Kang fuzzy system to adapt the batch size and neighbor count from global and local invalid-sample ratios and a clipped proxy for the informed set's Lebesgue measure. Moreover, FLIT* trains both actors with deep deterministic policy gradient (DDPG), using separate critics and shared path-cost rewards discounted from each actor's decision time. This design helps the search find feasible paths sooner and refine them within the planning budget while maintaining high success rates in confined environments. Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in dimensions ranging from $\mathbb{R}^4$ to $\mathbb{R}^{16}$. We also validate FLIT* on two real-world robot manipulation tasks. A website showcasing our method and experimental results is available at: https://robotzld-lab.github.io/FLIT-DuoFuzzy/

## Summary (pipeline, original wording)

- **Problem:** However, valid states are hard to sample in narrow passages, and standard rules for batch size and neighbor count ignore where samples lie in obstacles, even though those samples provide problem-specific information about obstacles.
- **Method:** Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in dimensions ranging from $\mathbb{R}^4$ to $\mathbb{R}^{16}$.
- **Key result:** Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in dimensions ranging from $\mathbb{R}^4$ to $\mathbb{R}^{16}$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, valid states are hard to sample in narrow passages, and standard rules for batch size and neighbor count ignore where samples lie in obstacles, even though those samples provide problem-specific information about obstacles.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb{R}^4$; $\mathbb{R}^{16}$
- **Source:** https://arxiv.org/abs/2612.40455v1
- **Key numbers:**
  - 12 reported value — Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in di (source: https://arxiv.org/abs/2612.40455v1)
  - 16 reported value — Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in di (source: https://arxiv.org/abs/2612.40455v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Through simulations and real-world experiments, we show that FLIT* achieves the lowest median time to the initial path and the lowest median final path cost among the tested planners on 12 tasks in dimensions ranging fro; We also validate FLIT* on two real-world robot manipulation tasks.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
