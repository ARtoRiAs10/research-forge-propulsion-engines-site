# A reduced-cost relativistic EA-EOM-CCSD(T)(a)* method based on projected state-specific frozen natural spinors

- Paper: [2612.34928](https://arxiv.org/abs/2612.34928v1)
- Authors: Mrinal Thapa, Sujan Mandal, Achintya Kumar Dutta
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2779
- Topics: Engine Control & ML

## Abstract

We present an efficient implementation of a perturbative triples correction for relativistic equation-of-motion coupled-cluster (EOM-CC) calculations of electron-attached states, based on the exact two-component atomic mean-field (X2CAMF) Hamiltonian and Cholesky decomposition (CD). The virtual space is truncated using projected state-specific frozen natural spinors, which reduces the computational cost without a significant loss of accuracy. The method is tested on the electron affinities (EAs) of the coinage-metal and halogen atoms and the silver halides (AgX, X = Cl, Br, and I), and on the low-lying excitation energies (EEs) of the alkali-metal atoms (K, Rb, and Cs) and the group 12 metal hydrides (MH, M = Zn, Cd, and Hg). The resulting EA-EOM-CCSD(T)(a)* method gives a mean absolute error (MAE) of about 0.01 eV with respect to EA-EOM-CCSDT for the halogen atoms and an MAE of about 0.05 eV with respect to experiment for the halogen and coinage-metal atoms. For the diatomic molecules, the adiabatic EAs and EEs from EA-EOM-CCSD(T)(a)* are, in general, closer to experiment than those from EA-EOM-CCSD. The CD-based X2CAMF results agree with the four-component values to within 0.01 eV, and the projected natural-spinor scheme reproduces the canonical EAs closely at the chosen truncation thresholds.

## Summary (pipeline, original wording)

- **Problem:** We present an efficient implementation of a perturbative triples correction for relativistic equation-of-motion coupled-cluster (EOM-CC) calculations of electron-attached states, based on the exact two-component atomic mean-field (X2CAMF) Hamiltonian and Cholesky decomposition (CD).
- **Method:** We present an efficient implementation of a perturbative triples correction for relativistic equation-of-motion coupled-cluster (EOM-CC) calculations of electron-attached states, based on the exact two-component atomic mean-field (X2CAMF) Hamiltonian and Cholesky decomposition (CD).
- **Key result:** We present an efficient implementation of a perturbative triples correction for relativistic equation-of-motion coupled-cluster (EOM-CC) calculations of electron-attached states, based on the exact two-component atomic mean-field (X2CAMF) Hamiltonian and Cholesky decomposition (CD).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34928v1
- **Key numbers:**
  - 12 reported value — The method is tested on the electron affinities (EAs) of the coinage-metal and halogen atoms and the silver halides (AgX, X = Cl, Br, and I), and on the low-lying excitation energies (EEs) of the alka (source: https://arxiv.org/abs/2612.34928v1)
  - 0.01 reported value — The resulting EA-EOM-CCSD(T)(a)* method gives a mean absolute error (MAE) of about 0.01 eV with respect to EA-EOM-CCSDT for the halogen atoms and an MAE of about 0.05 eV with respect to experiment for (source: https://arxiv.org/abs/2612.34928v1)
  - 0.05 reported value — The resulting EA-EOM-CCSD(T)(a)* method gives a mean absolute error (MAE) of about 0.01 eV with respect to EA-EOM-CCSDT for the halogen atoms and an MAE of about 0.05 eV with respect to experiment for (source: https://arxiv.org/abs/2612.34928v1)
  - 0.01 reported value — The CD-based X2CAMF results agree with the four-component values to within 0.01 eV, and the projected natural-spinor scheme reproduces the canonical EAs closely at the chosen truncation thresholds. (source: https://arxiv.org/abs/2612.34928v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present an efficient implementation of a perturbative triples correction for relativistic equation-of-motion coupled-cluster (EOM-CC) calculations of electron-attached states, based on the exact two-component atomic m
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
