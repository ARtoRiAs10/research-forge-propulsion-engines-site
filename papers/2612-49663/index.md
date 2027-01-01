# Temperature-Based Predictive Workload Distribution in Data Centers

- Paper: [2612.49663](https://arxiv.org/abs/2612.49663v1)
- Authors: Suraj Datta, Zheng Liu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In data centers, graphics processing units (GPUs) operating at different temperatures can complete the same workload at different times. Higher temperatures can cause GPUs to reduce their clock frequency or pause computation, increasing the workload's overall completion time. This research proposes a predictive, temperature-based scheduling algorithm that distributes batches of independent, double-precision general matrix multiplication (GEMM) tasks among GPUs based on their initial temperatures and predicted performance. A two-node thermal model simulates temperature changes in the silicon die and cooling assembly. We evaluated two thermal control methods, the maximum junction temperature limit (hard limit) and thermal throttling. The hard limit pauses the computation once the GPU reaches 95 degree Celsius, while thermal throttling gradually reduces the clock frequency starting at 90 degree Celsius. Three optimization algorithms, greedy, genetic algorithm, and particle swarm optimization, were compared against uniform allocation and thermal headroom allocation. We performed simulations using 6, 10, 20, and 200 GPUs across ten different initial temperature configurations. We also measured the computational overhead of each algorithm. Compared with uniform allocation, the proposed greedy algorithm reduced average execution time by 3.41% - 3.59% under the hard limit and 2.38% - 2.56% under thermal throttling for workloads averaging 60 GEMM tasks per GPU. The results show that predictive workload distribution can reduce overall computation time while holding GPU temperatures within allowable limits.

## Summary (pipeline, original wording)

_No summary generated._
