# GOAL: Enabling Geometry Optimization for Methods Lacking Analytical Gradients via Active Delta-Learning

- Paper: [2612.46287](https://arxiv.org/abs/2612.46287v1)
- Authors: Yi-Fan Hou, Jinming Hu, Pavlo O. Dral
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Geometry optimization is a prerequisite for studying molecular properties, yet many quantum mechanical (QM) methods lack analytical energy gradients, and numerical gradients are expensive. We introduce GOAL---Geometry Optimization via Active Delta-Learning---which enables efficient geometry optimization for electronic-structure methods lacking analytical gradients. GOAL trains a machine learning (ML) correction to a low-cost baseline method to approximate an expensive QM target method, while physics-informed active learning minimizes the required number of target single-point calculations. In our benchmarks, GOAL closely reproduces analytical-gradient reference geometries while greatly reducing the number of single-point energy calculations at the target level compared with numerical differentiation. Stochastic sampling also lets GOAL explore nearby minima, e.g., finding lower-energy minima where the reference QM calculations with analytical gradients from the same starting geometries stop at saddle points. We demonstrate on systems with 29--58 atoms that GOAL enables DLPNO-CCSD(T)-level optimizations for applications of practical interest, e.g., pericyclic reaction energies, the Rolipram conformer energy gap, and hydrogen bonding and stacking in guanine--cytosine complexes. For the hydrogen-bonded protons, the calculated changes in $^1$H NMR chemical shifts upon pair formation differ by up to 0.60~ppm between GOAL and DFT geometries, highlighting the importance of the optimization level for properties sensitive to minute changes in the local environment.

## Summary (pipeline, original wording)

_No summary generated._
