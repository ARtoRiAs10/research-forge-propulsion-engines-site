# A Memory-Efficiency Evaluation Framework for GPU-Based CFD Solvers: Theoretical Lower Bounds, Cost Modeling, and Guided Optimization

- Paper: [2612.49712](https://arxiv.org/abs/2612.49712v1)
- Authors: Hanbing Zou, Haotian Chen, Haocheng Wen, Bing Wang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In GPU-based 3D computational fluid dynamics (CFD) simulations, memory capacity often limits per-GPU cell count before computational speed becomes the bottleneck, forcing simulations onto more GPUs. However, existing evaluations lack a clear reference metric for how efficiently a solver translates available memory into usable grid capacity. Inspired by the Roofline model, we propose a framework that establishes an algorithm's minimum inherent memory requirement as the theoretical memory lower bound, defines memory efficiency accordingly, and combines it with speed to estimate the required GPU count and total GPU-hour cost. We applied this framework to JANC, a JAX-based 3D reacting flow solver. Module-level and full-step evaluations pinpointed low efficiency in the point-implicit chemical integration and MUSCL reconstruction modules, yielding a baseline full-step efficiency of 7.4% and revealing substantial memory overhead. Analysis traced this overhead mainly to implementation-level redundancy within these modules and numerous intermediate fields retained in global memory across module boundaries. Eliminating internal redundancy and fusing consecutive modules to avoid storing temporary variables raised full-step memory efficiency to 62.8%, enabling a single 16 GB Tesla V100 GPU to accommodate 94.8 million grid cells. Furthermore, Roofline analysis showed a transition from memory-bandwidth-bound to compute-bound execution, achieving more than a sixfold speedup. Cost evaluation for a 3D reacting flow simulation with 100 million grid cells over 10,000 time steps showed that these improvements reduced required GPUs by a factor of 8.5 and lowered total cost from 35.9 to 5.54 GPU-hours, demonstrating the framework's utility in guiding memory optimization for GPU-based CFD solvers.

## Summary (pipeline, original wording)

_No summary generated._
