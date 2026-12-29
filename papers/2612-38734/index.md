# Hermite-Density Mesh Ewald I. Fast and Linear-Scaling Electrostatics for Gaussian-Basis Molecular Electronic Structure

- Paper: [2612.38734](https://arxiv.org/abs/2612.38734v1)
- Authors: Lukas Wittmann
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3525
- Topics: ICE & Hybrid Powertrains, Engine Control & ML, Electric Propulsion

## Abstract

The construction of the Coulomb matrix is a major cost of quantum chemical computations of large molecules. Its exact four-center integral evaluation quickly becomes prohibitively expensive for large systems, making approximate schemes such as density fitting, multipole expansions, or grid-based approximations necessary. Inspired by classical Particle-Mesh Ewald, I present Hermite-Density Mesh Ewald (HDME), an all-electron approach for molecular electrostatics in Gaussian basis sets. The approach splits the Gaussian product densities into short-range parts, evaluated analytically, and smooth parts, evaluated in reciprocal space. Using this splitting, I derive and implement the Coulomb matrix from four-center integrals (HDME-J), its density-fitted variant (RI-HDME-J), and the nuclear attraction matrix (HDME-V), including their analytic nuclear gradients. All approaches are available in an open-source library. The accuracy is controlled by a single tolerance. In tests on 180 structures with up to 15 136 atoms, the errors of all matrix elements relative to the respective reference integrals are below this tolerance. Geometry optimizations of 70 molecules yield the same results as with the respective reference. HDME-J makes the Coulomb matrix from four-center integrals feasible for large systems, matching or surpassing the fastest approximate methods tested. RI-HDME-J is faster than all tested methods above 24 atoms, reaching one to two orders of magnitude speedups over density-fitting and multipole approaches at 10000 basis functions. Wall time and memory scale linearly up to 504000 atoms and four million basis functions, for which one HDME-J build takes ten minutes on a single compute node. With this approach, the Coulomb matrix formation is no longer the bottleneck of non-hybrid Density Functional Theory; instead, Exchange-Correlation integration and diagonalization become time-limiting.

## Summary (pipeline, original wording)

- **Problem:** The construction of the Coulomb matrix is a major cost of quantum chemical computations of large molecules.
- **Method:** Its exact four-center integral evaluation quickly becomes prohibitively expensive for large systems, making approximate schemes such as density fitting, multipole expansions, or grid-based approximations necessary.
- **Key result:** In tests on 180 structures with up to 15 136 atoms, the errors of all matrix elements relative to the respective reference integrals are below this tolerance.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.38734v1
- **Key numbers:**
  - 180 reported value — In tests on 180 structures with up to 15 136 atoms, the errors of all matrix elements relative to the respective reference integrals are below this tolerance. (source: https://arxiv.org/abs/2612.38734v1)
  - 15 reported value — In tests on 180 structures with up to 15 136 atoms, the errors of all matrix elements relative to the respective reference integrals are below this tolerance. (source: https://arxiv.org/abs/2612.38734v1)
  - 136 reported value — In tests on 180 structures with up to 15 136 atoms, the errors of all matrix elements relative to the respective reference integrals are below this tolerance. (source: https://arxiv.org/abs/2612.38734v1)
  - 70 reported value — Geometry optimizations of 70 molecules yield the same results as with the respective reference. (source: https://arxiv.org/abs/2612.38734v1)
  - 24 reported value — RI-HDME-J is faster than all tested methods above 24 atoms, reaching one to two orders of magnitude speedups over density-fitting and multipole approaches at 10000 basis functions. (source: https://arxiv.org/abs/2612.38734v1)
  - 10000 reported value — RI-HDME-J is faster than all tested methods above 24 atoms, reaching one to two orders of magnitude speedups over density-fitting and multipole approaches at 10000 basis functions. (source: https://arxiv.org/abs/2612.38734v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, optimization, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Inspired by classical Particle-Mesh Ewald, I present Hermite-Density Mesh Ewald (HDME), an all-electron approach for molecular electrostatics in Gaussian basis sets.; The accuracy is controlled by a single tolerance.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
