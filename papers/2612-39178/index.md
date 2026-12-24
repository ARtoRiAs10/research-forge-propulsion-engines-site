# Geometry-Generalizable Generative Implicit Neural Representation for Multi-Field Reconstruction from Sparse Velocity Measurements

- Paper: [2612.39178](https://arxiv.org/abs/2612.39178v1)
- Authors: Jiawei Wu, Wang Han, Lijun Yang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce Geometry-Generalizable Generative Implicit Neural Representation (G3INR) for reconstructing multiple flow fields on geometries unseen during training. G3INR takes the known geometry, available case parameters, and sparse measurements of both velocity components at a single instant. Cross-attention relates the measurements to the geometry before the encoder pools a variable number of observations into a fixed set of latent vectors. A shared coordinate decoder reconstructs velocity and pressure at locations chosen independently of the sensors. Depending on the flow, it also predicts temperature or turbulent kinematic viscosity. Only velocity is measured. Conditional rectified flow in latent space generates repeated reconstructions whose spread helps locate large errors. We train separate models for four two-dimensional flow problems. With velocity sampled at 5% of the points, mean relative $L_2$ errors over 200 unseen airfoils (AirfRANS) are 5.04% for pressure and 4.43% for turbulent kinematic viscosity. In unsteady pipe flow (SURF) at the same sampling rate, mean pressure and temperature errors are 70.5% and 26.5% lower, respectively, than for a model retrained with standardized velocities set to zero at the same sensors. Among nodes without sensors, the 20% with the largest spread account for 64.2% of the squared velocity error in SURF and 57.0% of the squared pressure error in channel flow past obstacles (ObstacleFlow). In the wakes of paired obstacles, however, this channel-wide ranking captures only 21.9% of the squared pressure error, close to the 20% expected by chance.

## Summary (pipeline, original wording)

_No summary generated._
