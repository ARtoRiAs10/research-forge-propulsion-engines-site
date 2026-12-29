# A Fourier neural operator for molecular electron density prediction on variable domains

- Paper: [2612.43777](https://arxiv.org/abs/2612.43777v1)
- Authors: Xiao Chen, Yingdi Jin, Jie Liu, Zhenyu Li, Jinlong Yang
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

A major challenge in predicting molecular electron densities with Fourier neural operators (FNOs) is to resolve localized charge redistribution associated with chemical bonding while capturing nonlocal electronic responses. Variations in simulation cell dimensions further complicate this task because the same Fourier index can correspond to different physical wavelengths. Here we develop a variable domain FNO that learns charge redistribution directly from the local ionic potential without relying on atomistic graphs or learned orbital expansions. By adapting the computational grid to each simulation cell and parameterizing spectral filters in terms of physical wavenumber, the model resolves a common range of spatial scales across variable domains. The ionic potential modulates these filters for individual molecules. Multiscale reconstruction yields a charge-conserving correction to a superposition of atomic densities. Across 10,000 QM9 test molecules, the model achieves mean relative errors of 0.15% for molecular electron density and 0.96% for charge redistribution. Direct evaluation of the ionic potential on coarser grids requires only 4.76% of the original sampling points. Without retraining, density prediction errors remain within 1% of their respective fine-grid values for 9,985 molecules.

## Summary (pipeline, original wording)

_No summary generated._
