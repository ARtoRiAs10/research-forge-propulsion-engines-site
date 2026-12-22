# A Nonlocal Dirac Solver for Scattering from Arbitrarily Shaped Graphene Nanostructures

- Paper: [2612.34749](https://arxiv.org/abs/2612.34749v1)
- Authors: Yuval Arad, Gregory Slepyan, Vitaliy Lomakin, Amir Boag
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Graphene nanostructures are promising building blocks for terahertz and infrared antennas and scatterers. At the nanometer scale, however, their electromagnetic response depends on spatial dispersion and on the atomic termination of their edges, neither of which is captured by local surface-conductivity models. Existing methods that include these effects rely either on atomistic tight-binding calculations, whose cost grows unfavorably with size, or on continuum Dirac models restricted to specific geometries such as disks. This paper presents an approach for solving the coupled Dirac--Maxwell equations for graphene nanostructures of arbitrary shape. The approach is based on an end-to-end continuum solver that is fully nonlocal and accounts for both edge termination and geometry. The Dirac eigenmodes of the terminated sheet are computed from a boundary integral equation using the method of moments (MoM), combined with a contour-integral eigenvalue search and a procedure for rejecting spurious modes. These modes define a nonlocal current response to an electric field, which is inserted into an electromagnetic integral equation for the scattered vector potential. This equation is also solved with a MoM discretization that regularizes the singular kernels. The discretization of both the Dirac and Maxwell components is decoupled from the atomic lattice, so that its resolution is a numerical parameter and is not tied to the atomic scale. The solver is validated against an existing Dirac formulation based on the random-phase approximation and is demonstrated on a bridged dimer, whose near field changes with the chemical potential in a way that a local conductivity model cannot capture.

## Summary (pipeline, original wording)

_No summary generated._
