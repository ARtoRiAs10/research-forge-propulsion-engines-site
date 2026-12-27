# Scaling up auxiliary field quantum Monte Carlo based on coupled cluster trial wave functions

- Paper: [2612.34822](https://arxiv.org/abs/2612.34822v1)
- Authors: Ankit Mahajan, Benjamin X. Shi, Sandeep Sharma, David R. Reichman, Shiwei Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3001
- Topics: Engine Control & ML

## Abstract

We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD). By compressing the doubles amplitudes, we reduce the computational cost scaling from $O(N^5)$ to $O(N^4)$ per sample, where $N$ is the system size. Sampling the local energy contributions further reduces the computational cost, particularly for larger basis sets. Together, compression and sampling yield speedups approaching an order of magnitude and substantially reduce memory requirements. We also mitigate size-extensivity errors by combining a configuration interaction singles and doubles guiding wave function with a recently proposed perturbative energy estimator, making the approach more suitable for large systems. We demonstrate the accuracy of this black-box approach on the W4-17 thermochemical benchmark set, obtaining a root mean square error of 0.48 kcal/mol in atomization energies. We also characterize the empirical computational scaling using polyene dimers. Finally, we calculate the energy difference between two $\mathrm{C}_{60}$ isomers in a triple-$ζ$ basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach.

## Summary (pipeline, original wording)

- **Problem:** We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD).
- **Method:** We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD).
- **Key result:** We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $O(N^5)$; $O(N^4)$; $\mathrm{C}_{60}$
- **Source:** https://arxiv.org/abs/2612.34822v1
- **Key numbers:**
  - 17 reported value — We demonstrate the accuracy of this black-box approach on the W4-17 thermochemical benchmark set, obtaining a root mean square error of 0.48 kcal/mol in atomization energies. (source: https://arxiv.org/abs/2612.34822v1)
  - 0.48 reported value — We demonstrate the accuracy of this black-box approach on the W4-17 thermochemical benchmark set, obtaining a root mean square error of 0.48 kcal/mol in atomization energies. (source: https://arxiv.org/abs/2612.34822v1)
  - 60 reported value — Finally, we calculate the energy difference between two $\mathrm{C}_{60}$ isomers in a triple-$ζ$ basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach. (source: https://arxiv.org/abs/2612.34822v1)
  - 240 reported value — Finally, we calculate the energy difference between two $\mathrm{C}_{60}$ isomers in a triple-$ζ$ basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach. (source: https://arxiv.org/abs/2612.34822v1)
  - 1740 reported value — Finally, we calculate the energy difference between two $\mathrm{C}_{60}$ isomers in a triple-$ζ$ basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach. (source: https://arxiv.org/abs/2612.34822v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a set of techniques to improve the performance of auxiliary field quantum Monte Carlo (AFQMC) for large molecular systems using trial states derived from coupled cluster singles and doubles (CCSD).; By compressing the doubles amplitudes, we reduce the computational cost scaling from $O(N^5)$ to $O(N^4)$ per sample, where $N$ is the system size.; We also mitigate size-extensivity errors by combining a configuration interaction singles and doubles guiding wave function with a recently proposed perturbative energy estimator, making the approach more suitable for la; We demonstrate the accuracy of this black-box approach on the W4-17 thermochemical benchmark set, obtaining a root mean square error of 0.48 kcal/mol in atomization energies.; We also characterize the empirical computational scaling using polyene dimers.; Finally, we calculate the energy difference between two $\mathrm{C}_{60}$ isomers in a triple-$ζ$ basis, correlating 240 electrons in 1740 orbitals, to demonstrate the scalability of our approach.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
