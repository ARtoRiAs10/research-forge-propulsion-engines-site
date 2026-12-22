# A Thermodynamically Consistent Oscillation-Free Real Fluid Shock-Capturing Method for Transcritical and Phase-Change Multicomponent Viscous Flows

- Paper: [2612.34812](https://arxiv.org/abs/2612.34812v1)
- Authors: Haotong Bai, Ping Yi, Wenjia Xie, Yixin Yang, Mingbo Sun
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Simulating viscous flows that concurrently involve discontinuities, thermodynamic transcritical and phase changes remains a long-standing challenge in compressible multiphase flow. Addressing this challenge demands eliminating spurious pressure oscillations inherent in conservative schemes while maintaining thermodynamic consistency and conservation accuracy in viscous flows. Based on the real fluid quasi-conservative concept, this paper proposes a novel Real Fluid shock-capturing method with High-resolution re-Projection (RFHP) and its consistent formulation for the multicomponent Navier--Stokes (NS) equations. Within each time step, the RFHP method additionally evolves the local tangent slope $ξ$, intercept $E_0$, and tangent point $Π_0$ of the internal energy--pressure isentropic curve via advection equations, combining them with end-of-step trapezoidal integration for oscillation-free pressure recovery and thermodynamic re-projection. Theoretical analysis shows that the energy conservation error introduced by the RFHP method is a third-order temporal error in smooth regions and is controlled by numerical dissipation in discontinuous regions. Without requiring high-order thermodynamic derivatives, this method has accuracy consistent with high-resolution Godunov schemes. Furthermore, incorporating transport source terms into the $E_0$ and $Π_0$ equations ensures thermodynamic consistency between the dissipative processes of the multicomponent NS equations and the oscillation-free pressure recovery. Numerical tests demonstrate that the RFHP method achieves accurate shock capturing, pressure equilibrium, and energy conservation in phase-change flows, enabling robust simulations of transcritical mixing, shock--droplet interactions, and phase-change jets in supersonic crossflow.

## Summary (pipeline, original wording)

_No summary generated._
