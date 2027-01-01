# Grakone: A GPU-Native Differentiable Conic Solver for Decision-Focused Learning in Power Systems

- Paper: [2612.50094](https://arxiv.org/abs/2612.50094v1)
- Authors: Hongzhang Sheng, Tingwei Cao, Dunjian Xie, Yan Xu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Decision-focused learning has emerged as a new paradigm for power system decision-making, where prediction models are trained to improve downstream decision quality. Its training generally involves two steps: forward optimization under predicted parameters, and backward differentiation to obtain training gradients. However, this process is computationally expensive and may yield numerically unstable gradients at near-degenerate solutions. To address these challenges, this paper proposes and open-sources Grakone, a GPU-native differentiable conic solver. First, the forward optimization computes the optimal solution based on an interior-point method. Then, a perturbation is introduced into the Karush-Kuhn-Tucker (KKT) conditions to obtain a nearby interior point, where the backward differentiation is performed to provide smoothed gradients. A reduced KKT formulation is also derived, which enables the reuse of matrix factorizations between forward and backward computations, thereby accelerating the training process. Finally, the solver is implemented on the GPU to perform batched computations in parallel. Three power system benchmarks covering different problem classes and uncertainty structures are developed to evaluate solver performance. Case studies show that Grakone achieves substantial speedups over existing differentiable optimization solvers while reducing the decision loss.

## Summary (pipeline, original wording)

_No summary generated._
