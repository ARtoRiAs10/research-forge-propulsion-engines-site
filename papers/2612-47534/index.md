# G4PLASMA: A Modular Extension of Geant4 for Charged-Particle Transport in Plasmas

- Paper: [2612.47534](https://arxiv.org/abs/2612.47534v1)
- Authors: Giuseppe Antonio Pablo Cirrone Alì Hassan, Luciano Pandola, Alberto Sciuto, S. Ali, J. P. Hansen
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Geant4 is a widely used Monte Carlo toolkit for simulating particle transport and interactions in matter, but its standard stopping power models do not explicitly account for plasma state-dependent effects such as temperature, ionisation state and collective response. This work presents a roadmap for extending Geant4 to plasma-aware charged-particle transport while preserving its modular process--model architecture. As an implementation step, the modified Li--Petrasso (MLP) stopping power model is integrated as a continuous energy loss model within the Geant4 electromagnetic (EM) framework. The implementation separates the Geant4 electromagnetic-model interface from the numerical kernel responsible for evaluating the MLP stopping power under prescribed plasma conditions. Pointwise numerical verification is performed against an independent MATLAB implementation for alpha particles in deuterium--tritium (D--T) and proton-boron-11 ($p$--$^{11}$B) plasmas, and for protons in D--T plasma. An additional transport-level benchmark compares the energy loss of protons traversing a 1~mm fully ionised hydrogen plasma layer with an independent MATLAB calculation based on the continuous slowing down approximation. Both comparisons show close numerical agreement under the investigated conditions. The present work establishes a basis for incorporating additional plasma stopping-power models and for the future development of more general material- and region-based plasma-state descriptions.

## Summary (pipeline, original wording)

_No summary generated._
