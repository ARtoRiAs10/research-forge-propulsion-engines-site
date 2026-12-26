# A Unified Framework for Efficient Simulation of Linear and Nonlinear Vibronic Spectra

- Paper: [2612.41360](https://arxiv.org/abs/2612.41360v1)
- Authors: Andrea Bianchi, Julien Bloino
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Computational spectroscopy generally relies on theoretical models and computational protocols developed for specific experimental techniques. Extending simulations to new experimental setups may therefore require dedicated theoretical derivations and implementations, even when the underlying physical processes are similar. Here, we present a unified time-dependent framework for the simulation of linear and nonlinear vibronic spectra within the harmonic approximation. Optical responses, transition amplitudes, and multi-time correlations are described using a common representation of molecular operators and their time evolution. By separating the molecular contributions from the experimental conditions, different spectroscopies can be simulated without deriving and implementing dedicated response expressions. Nuclear contributions are evaluated analytically using Gaussian generating functions and moments, accounting for vibrational frequency changes, equilibrium displacements, Duschinsky mixing, and Herzberg--Teller effects without explicit summation over intermediate vibronic states. The framework is implemented in an open-source package, ARIES, where calculations are defined by providing electronic-structure data, specifying the sequence of light--matter interactions, the experimental conditions, and the desired spectroscopic quantity. The formulation is validated against independent numerical calculations and applied to rhodamine 6G, retaining all 186 vibrational modes and simulating one-photon absorption (OPA), resonance Raman (RR), coherent anti-Stokes Raman scattering (CARS), stimulated Raman scattering (SRS), and two-dimensional electronic spectroscopy (2DES) from the same molecular description. These results demonstrate how different spectroscopic experiments can be investigated within a single theoretical and computational framework.

## Summary (pipeline, original wording)

_No summary generated._
