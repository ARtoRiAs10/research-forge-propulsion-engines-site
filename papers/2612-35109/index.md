# Mixed Quantum-Classical Approach to Anharmonic Vibrational Frequencies

- Paper: [2612.35109](https://arxiv.org/abs/2612.35109v1)
- Authors: Hannes Hoppe, Jeremy O. Richardson
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2777
- Topics: Fuel Cells & Hydrogen, ICE & Hybrid Powertrains

## Abstract

We present a method for computing anharmonic vibrational frequencies of molecules by partitioning the degrees of freedom such that one set (typically those corresponding to a hydrogen atom) is treated as a quantum subsystem, while the remaining coordinates form a classical environment. Written in the adiabatic basis of the quantum subsystem, the molecular Hamiltonian takes the form of a nonadiabatic problem with first- and second-order derivative couplings between the localized vibrational states. The solution of the coupled problem is facilitated by mapping these states using bosonic ladder operators, which yields a new Hamiltonian that can be solved with systematically improvable accuracy. At the lowest level, the harmonic approximation to the mapped Hamiltonian can be solved analytically and provides a reformulation of the vibrational extension of the nuclear-electronic orbital (NEO) approach. However, in our framework, anharmonicities and rovibrational couplings can be treated perturbatively, similarly to second-order vibrational perturbation theory (VPT2). For HCN, $\text{FHF}^{-}$, $\text{CHF}_3$ and $\text{CHD}_3$, the perturbative extension reproduces the exact fundamentals with mean absolute errors of 1 to 5 $\text{cm}^{-1}$. It also captures the strongly anharmonic proton stretch of $\text{FHF}^{-}$, for which conventional VPT2 fails dramatically, and gives reasonable results for the more difficult problem of $\text{(HF)}_2$ with a significant improvement over the harmonic approximation. In this work, numerically exact quantum mechanics on an ab initio potential energy surface is used to solve the eigenproblem of the quantum subsystem. However, in principle, the approach could be implemented using NEO for the underlying description of the quantum subsystem.

## Summary (pipeline, original wording)

- **Problem:** Written in the adiabatic basis of the quantum subsystem, the molecular Hamiltonian takes the form of a nonadiabatic problem with first- and second-order derivative couplings between the localized vibrational states.
- **Method:** We present a method for computing anharmonic vibrational frequencies of molecules by partitioning the degrees of freedom such that one set (typically those corresponding to a hydrogen atom) is treated as a quantum subsystem, while the remaining coordinates form a classical environment.
- **Key result:** However, in our framework, anharmonicities and rovibrational couplings can be treated perturbatively, similarly to second-order vibrational perturbation theory (VPT2).
- **Claimed novelty:** Written in the adiabatic basis of the quantum subsystem, the molecular Hamiltonian takes the form of a nonadiabatic problem with first- and second-order derivative couplings between the localized vibrational states.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We present a method for computing anharmonic vibrational frequencies of molecules by partitioning the degrees of freedom such that one set (typically those corresponding to a hydrogen atom) is treated as a quantum subsystem, while the remaining coordinates form a classical environment.; However, in our framework, anharmonicities and rovibrational couplings can be treated perturbatively, similarly to second-order vibrational perturbation theory (VPT2).; It also captures the strongly anharmonic proton stretch of $\text{FHF}^{-}$, for which conventional VPT2 fails dramatically, and gives reasonable results for the more difficult problem of $\text{(HF)}_2$ with a significant improvement over the harmonic approximation.
- **Datasets:** none
- **Equations (LaTeX):** $\text{FHF}^{-}$; $\text{CHF}_3$; $\text{CHD}_3$
- **Source:** https://arxiv.org/abs/2612.35109v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a method for computing anharmonic vibrational frequencies of molecules by partitioning the degrees of freedom such that one set (typically those corresponding to a hydrogen atom) is treated as a quantum subsys; Written in the adiabatic basis of the quantum subsystem, the molecular Hamiltonian takes the form of a nonadiabatic problem with first- and second-order derivative couplings between the localized vibrational states.; The solution of the coupled problem is facilitated by mapping these states using bosonic ladder operators, which yields a new Hamiltonian that can be solved with systematically improvable accuracy.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
