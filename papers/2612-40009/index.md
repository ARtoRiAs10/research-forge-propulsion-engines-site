# Optimization of artificial viscosity using automatic differentiation in Lagrangian hydrodynamics

- Paper: [2612.40009](https://arxiv.org/abs/2612.40009v1)
- Authors: Roxana Bujack, Mikhail Shashkov
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

When a shock passes through a gas, the density rises abruptly. A simulation can produce oscillations behind this sharp front. Adding pressure where the gas compresses suppresses these oscillations, but too much of this artificial viscosity spreads the front over many cells. How much artificial viscosity should we use to reproduce the shock? For two flows with known solutions, we use automatic differentiation to calculate how changing the viscosity affects the accuracy of the predicted density. We compare five ways to calculate these derivatives. The first uses finite differences directly to the original, piecewise differentiable simulation. The second applies automatic differentiation to it. The third uses smooth approximations for selected operations that lack a derivative at some inputs. The fourth holds selected quantities fixed only when working backward through the original simulation to calculate derivatives. The fifth uses a smooth viscosity law adapted from related work. We then test each choice of viscosity in the original simulation. From the same starting values, differentiating the original simulation gives the smallest density error on both flows. Compared with published defaults, the error falls by 89\% for an isolated shock and 31\% for a shock tube.

## Summary (pipeline, original wording)

_No summary generated._
