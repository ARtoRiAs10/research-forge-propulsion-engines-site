# Physics-Informed Neural Network for Temperature Estimation of Liquid Cooled Multi-Chip Packages

- Paper: [2612.49637](https://arxiv.org/abs/2612.49637v1)
- Authors: Hefei Xu, Zheng Liu
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The cost of high-fidelity computational fluid dynamics (CFD) simulations motivates temperature estimation with few training geometries. This study develops a quick temperature estimation method using physical priors and few training geometries for a 2,700 W multi-chip package with liquid cooling. A convolutional neural network (CNN) uses geometry encoding and coordinate queries, while a compact U-Net predicts complete fields. Each architecture is evaluated through a physics-informed neural network (PINN) and a data-driven model. Paired comparisons use nested subsets of different training geometries, with loss weights fixed after a common validation screen using 9 training geometries. The primary metric is mean absolute percentage error over the full field relative to CFD temperatures. With 3 training geometries, CNN-PINN and U-Net-PINN achieved mean test errors of 17.5% and 26.5%, compared with 18.7% and 40.8% for their data-driven counterparts. U-Net-PINN trained on 3 geometries also achieved lower error than U-Net-Data trained on 9 geometries, which attained 29.5%. U-Net-PINN retained lower test error at all 4 evaluated sizes, with relative error reductions of 35.2% and 17.9% compared with U-Net-Data at 3 and 9 geometries, respectively. With 9 training geometries, CNN-Data achieved the lowest mean test error at 10.9%. The results show that using physical priors can improve accuracy in temperature estimation for chips, especially with limited training data.

## Summary (pipeline, original wording)

_No summary generated._
