# Symplectic Kernel Polynomial Method for Large Polaritonic Systems

- Paper: [2612.39368](https://arxiv.org/abs/2612.39368v1)
- Authors: Tuan H. Nguyen, Kaihong Sun, Enes Suyabatmaz, Raphael F. Ribeiro
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.3003
- Topics: Engine Control & ML

## Abstract

Simulating molecular disorder and multimode light-matter coupling often requires large polaritonic models for which direct symplectic diagonalization is computationally prohibitive. In this work, we introduce the Symplectic Kernel Polynomial Method (Symp-KPM) to efficiently compute spectral observables, such as projected local densities of states (LDOSs) and generalized participation ratios (GPRs), for large quadratic bosonic systems. By combining Symp-KPM with the nonuniform fast Fourier transform, we achieve quasi-linear computational cost and linear memory scaling at fixed spectral resolution. We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. Applied to an equimolar mixture of $\mathrm{W(CO)}_6$ and $\mathrm{W}({}^{13}\mathrm{CO})_6$ in a multimode Fabry--Pérot cavity, Symp-KPM resolves the lower-, middle-, and upper-polariton bands and reveals how microcavity tuning controls their spectral extent while energetic disorder drives localization near the bare vibrational resonances. These developments enable efficient spectral and delocalization analyses of mesoscopic light-matter systems and provide a foundation for broader applications to general quadratic bosonic Hamiltonians.

## Summary (pipeline, original wording)

- **Problem:** Simulating molecular disorder and multimode light-matter coupling often requires large polaritonic models for which direct symplectic diagonalization is computationally prohibitive.
- **Method:** In this work, we introduce the Symplectic Kernel Polynomial Method (Symp-KPM) to efficiently compute spectral observables, such as projected local densities of states (LDOSs) and generalized participation ratios (GPRs), for large quadratic bosonic systems.
- **Key result:** By combining Symp-KPM with the nonuniform fast Fourier transform, we achieve quasi-linear computational cost and linear memory scaling at fixed spectral resolution.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{W(CO)}_6$; $\mathrm{W}({}^{13}\mathrm{CO})_6$
- **Source:** https://arxiv.org/abs/2612.39368v1
- **Key numbers:**
  - 600 reported value — We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. (source: https://arxiv.org/abs/2612.39368v1)
  - 000 reported value — We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. (source: https://arxiv.org/abs/2612.39368v1)
  - 600 reported value — We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. (source: https://arxiv.org/abs/2612.39368v1)
  - 000 reported value — We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. (source: https://arxiv.org/abs/2612.39368v1)
  - 35 reported value — We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs. (source: https://arxiv.org/abs/2612.39368v1)
  - 13 reported value — Applied to an equimolar mixture of $\mathrm{W(CO)}_6$ and $\mathrm{W}({}^{13}\mathrm{CO})_6$ in a multimode Fabry--Pérot cavity, Symp-KPM resolves the lower-, middle-, and upper-polariton bands and re (source: https://arxiv.org/abs/2612.39368v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, control, application
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: In this work, we introduce the Symplectic Kernel Polynomial Method (Symp-KPM) to efficiently compute spectral observables, such as projected local densities of states (LDOSs) and generalized participation ratios (GPRs), ; By combining Symp-KPM with the nonuniform fast Fourier transform, we achieve quasi-linear computational cost and linear memory scaling at fixed spectral resolution.; We demonstrate this scalability by computing LDOSs and GPRs for 600,000 vibrational modes coupled to approximately 600,000 photonic modes in 35 minutes on two NVIDIA A100 GPUs.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
