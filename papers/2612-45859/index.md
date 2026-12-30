# Optimal Threshold Policy for Deadline Scheduling on Tandem Servers

- Paper: [2612.45859](https://arxiv.org/abs/2612.45859v1)
- Authors: Liangliang Hao, Yunjian Xu, Lang Tong
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study deadline scheduling on a tandem processing system with tandem servers and multiple exit points (e.g., departing locations), where each job can be processed by a subset of servers sequentially before departure at individual exits. Our focus is on the expected system cost minimization based on jobs' workloads, departing exits, and random servers' capacities. As a constrained Markov decision process with large action space, this problem presents exponentially growing complexity for standard dynamic programming and stochastic optimization approaches. This complexity is further compounded by the spatial dependencies among tandem servers, and the difficulty of accurately modeling uncertainties in jobs' workloads and servers' capacities. We propose an optimal threshold policy that leverages jobs' spatial exit information, significantly reducing the action space dimensionality while preserving optimality. To address modeling uncertainty in large-scale tandem processing systems, we develop a scalable, threshold-structured Proximal Policy Optimization (TS-PPO) algorithm for learning optimal service thresholds. Numerical results demonstrate that the proposed scheduling algorithm outperforms multiple benchmarks by 4.7-52.4% cost reduction under various load scenarios.

## Summary (pipeline, original wording)

_No summary generated._
