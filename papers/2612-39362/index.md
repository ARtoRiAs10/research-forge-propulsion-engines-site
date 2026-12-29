# Massively Parallel Low-Scaling Random Phase Approximation for Large Finite Systems: Application to Covalent Organic Frameworks

- Paper: [2612.39362](https://arxiv.org/abs/2612.39362v1)
- Authors: Francisco A. Delesma, Moritz Leucke, Patrick Rinke, Dorothea Golze
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3030
- Topics: Fuel Cells & Hydrogen

## Abstract

Canonical implementations of the random phase approximation (RPA) in electronic structure theory scale as $\mathcal{O}(N^4)$ with system size $N$, limiting practical calculations to a few hundred atoms. In this work, we present a low-scaling RPA implementation for finite systems within the numeric atom-centered orbital framework based on the space-time method and the real-space resolution of the identity (RI-RS). To generate the real-space grids required by the RI-RS approximation, we introduce a new automated framework based on active-learning that produces compact and transferable grids for any localized basis set. The accuracy of the implementation is assessed using the Thiel test set, comprising 28 small organic molecules, as well as large finite clusters up to a few hundred atoms in size. The low-scaling RPA energies agree with the canonical reference with mean absolute errors below 0.025~meV per electron for total energies and below 1.30~meV for atomization energies. The computational performance is evaluated on one-, two-, and three-dimensional finite model systems of more than 1000 atoms using triple-$ζ$ quality basis sets, confirming the expected $\mathcal{O}(N^3)$ scaling in all cases. Strong scaling is demonstrated up to $\sim$50,000 CPU cores, and GPU acceleration is assessed on a state-of-the-art exascale supercomputer. Using non-periodic bilayer models of the covalent organic framework COF-1, we provide low-scaling RPA reference energies for interlayer interactions and stacking energetics against which dispersion-corrected density functional theory methods are assessed.

## Summary (pipeline, original wording)

- **Problem:** Canonical implementations of the random phase approximation (RPA) in electronic structure theory scale as $\mathcal{O}(N^4)$ with system size $N$, limiting practical calculations to a few hundred atoms.
- **Method:** In this work, we present a low-scaling RPA implementation for finite systems within the numeric atom-centered orbital framework based on the space-time method and the real-space resolution of the identity (RI-RS).
- **Key result:** Canonical implementations of the random phase approximation (RPA) in electronic structure theory scale as $\mathcal{O}(N^4)$ with system size $N$, limiting practical calculations to a few hundred atoms.
- **Claimed novelty:** To generate the real-space grids required by the RI-RS approximation, we introduce a new automated framework based on active-learning that produces compact and transferable grids for any localized basis set.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathcal{O}(N^4)$; $quality basis sets, confirming the expected$; $scaling in all cases. Strong scaling is demonstrated up to$
- **Source:** https://arxiv.org/abs/2612.39362v1
- **Key numbers:**
  - 28 reported value — The accuracy of the implementation is assessed using the Thiel test set, comprising 28 small organic molecules, as well as large finite clusters up to a few hundred atoms in size. (source: https://arxiv.org/abs/2612.39362v1)
  - 0.025 reported value — The low-scaling RPA energies agree with the canonical reference with mean absolute errors below 0.025~meV per electron for total energies and below 1.30~meV for atomization energies. (source: https://arxiv.org/abs/2612.39362v1)
  - 1.3 reported value — The low-scaling RPA energies agree with the canonical reference with mean absolute errors below 0.025~meV per electron for total energies and below 1.30~meV for atomization energies. (source: https://arxiv.org/abs/2612.39362v1)
  - 1000 reported value — The computational performance is evaluated on one-, two-, and three-dimensional finite model systems of more than 1000 atoms using triple-$ζ$ quality basis sets, confirming the expected $\mathcal{O}(N (source: https://arxiv.org/abs/2612.39362v1)
  - 50 reported value — Strong scaling is demonstrated up to $\sim$50,000 CPU cores, and GPU acceleration is assessed on a state-of-the-art exascale supercomputer. (source: https://arxiv.org/abs/2612.39362v1)
  - 000 reported value — Strong scaling is demonstrated up to $\sim$50,000 CPU cores, and GPU acceleration is assessed on a state-of-the-art exascale supercomputer. (source: https://arxiv.org/abs/2612.39362v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: application, practical
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: In this work, we present a low-scaling RPA implementation for finite systems within the numeric atom-centered orbital framework based on the space-time method and the real-space resolution of the identity (RI-RS).; To generate the real-space grids required by the RI-RS approximation, we introduce a new automated framework based on active-learning that produces compact and transferable grids for any localized basis set.; Using non-periodic bilayer models of the covalent organic framework COF-1, we provide low-scaling RPA reference energies for interlayer interactions and stacking energetics against which dispersion-corrected density func
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
