# Wave--particle turbulence simulation (WPTS):a conservative kinetic paradigm for near-wall turbulence on under-resolved meshes

- Paper: [2612.46060](https://arxiv.org/abs/2612.46060v1)
- Authors: Gaocheng Liu, Xiaojian Yang, Kun Xu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Wall turbulence is difficult to predict on meshes that resolve the viscous sublayer but are coarse in the spanwise direction: implicit large-eddy simulation (iLES) and eddy-viscosity models under-predict the crossstream momentum transport, while grid-scale streaks retain excessive tangential energy. To address this, we extend wave--particle turbulence simulation (WPTS) to such flows without a wall model, with discrete fluid particles representing unresolved transport and a continuous wave component describing grid-resolved motion through a gas-kinetic scheme (GKS). Near a wall, particle velocities are sampled from an anisotropic distribution set by the spanwise resolution deficit, wall distance and mean shear. In the under-resolved near-wall layer, the grid-scale spanwise motion of the wave component is damped at a rate proportional to the mean shear, and the covariance of the sampled velocities is adjusted to account for the reduction in resolved stress and kinetic energy. The method conserves mass, momentum and energy and reduces to GKS when the spanwise mesh resolves the near-wall structures. Channel flow at $Re_τ\approx 180$ and plane Couette flow at $Re_w = 1500$ are computed with one set of model constants, calibrated for these flows, on meshes whose spanwise spacing is about half the near-wall streak spacing. WPTS gives wall tractions within 2% of direct numerical simulation and Reynolds-stress errors of 6--11%, against 10--39% for iLES on the same solver and wall tractions about 20% low for a WALE model. In the buffer layer the particles represent about two-thirds of the wall-normal variance and half of the Reynolds shear stress.

## Summary (pipeline, original wording)

_No summary generated._
