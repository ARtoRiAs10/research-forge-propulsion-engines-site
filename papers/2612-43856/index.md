# A multi-GPU computational framework for controlled comparisons of mutual-friction closures in superfluid turbulence

- Paper: [2612.43856](https://arxiv.org/abs/2612.43856v1)
- Authors: Satori Tsuzuki
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Different mutual-friction laws can predict nearly the same decay of kinetic energy in superfluid helium yet produce different vorticity fields. We present a multi-GPU Fourier pseudospectral solver that isolates the effect of the friction law on the motion of each fluid. For a single pair of initial velocity fields with nonzero slip, we match the frictional dissipation rate on a reference grid. We then evolve the fields independently under directional Hall--Vinen friction, local linear drag and cubic Gorter--Mellink friction. At dimensionless time $t=10$, cubic friction leaves $4.46\%$ more mixture kinetic energy than directional friction on both $512^3$ and $1024^3$ grids. Increased viscous dissipation offsets two thirds of the reduction in frictional loss. Yet normal-fluid enstrophy is $49.2\%$ higher. The normal fluid retains $21.8\%$ more energy and its energy-weighted mean squared wavenumber is $22.5\%$ higher. At $t=2.5$, normal-fluid enstrophy is already $18.9\%$ higher despite $0.60\%$ less normal-fluid energy. Halving the time step at $512^3$ reduces the final normal-fluid enstrophy contrast by 0.0134 percentage points on each of two GPU systems. An independent finite-difference solver checks short trajectories. In a forced benchmark, median absolute relative differences from six digitized reference curves are below $6\%$ on shells 4--16, but reach $25$--$27\%$ for friction work on shells 17--32. At $2048^3$, doubling the GPU count from 128 to 256 speeds up the solver loop for directional friction by a factor of 1.58. Readers can reproduce the numerical comparisons from the saved data without a GPU.

## Summary (pipeline, original wording)

_No summary generated._
