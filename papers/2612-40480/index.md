# A Quantum Algorithm for Non-Markovian Open-System Dynamics via Pseudomode Embedding

- Paper: [2612.40480](https://arxiv.org/abs/2612.40480v1)
- Authors: Wencheng Zhao, Jiajun Ren, Wei-Hai Fang
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate simulation of non-Markovian open quantum dynamics has long been computationally demanding for classical computers. Although quantum computing offers the potential to accelerate such simulations, efficiently representing environmental memory on quantum circuits remains a key challenge. In this work, we develop a quantum algorithm that combines pseudomode embedding with Stinespring dilation. We represent the environment by a set of coupled, damped oscillators whose parameters are optimized to reproduce the bath correlation functions. The resulting Lindblad dynamics of the enlarged system is then propagated without postselection. Benchmarks on the spin--boson model and nonadiabatic dynamics near a conical intersection in pyrazine show good agreement with analytical and time-dependent matrix product state results, respectively. We systematically assess the errors arising from environmental representation, quantum propagation, and finite sampling. For fixed system operators and a fixed number of environmental channels, both the qubit count and the number of Pauli strings in the dilation generator grow at most polynomially with the number of pseudomodes and the local Fock dimension. Importantly, the absence of postselection ensures that the number of samples sufficient to estimate a observable at a given time to a prescribed statistical precision is independent of the number of propagation steps. Our work provides a systematic framework for simulating non-Markovian dynamics on quantum computers.

## Summary (pipeline, original wording)

_No summary generated._
