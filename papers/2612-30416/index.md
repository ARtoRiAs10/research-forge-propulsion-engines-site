# Achieving picometric accuracy with the S-Dirac reconstruction method

- Paper: [2612.30416](https://arxiv.org/abs/2612.30416v1)
- Authors: Cyril Guedj
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2952
- Topics: Engine Control & ML

## Abstract

The best accuracy is required to analyze the structure of critical interfaces, hence advanced computational methods are required to analyze high-resolution TEM images. To denoise and super-resolve the positions of atoms from a noisy datacube, the sparse-Dirac method involves extracting the Dirac delta functions at the positions corresponding to the most probable locations of the atomic potentials, while effectively removing noise and distortions. Fully relativistic image simulations for gold demonstrate that the ideal TEM image mainly consists of sparse atomic quasi Diracs, which agrees with the S-Dirac modeling approach. Advantageously, the atomic decomposition of datacubes using the S-Dirac method strongly improves the distribution of metrological accuracies, even for extreme levels of noise, in the case of a theoretical fractal distribution of atoms or for an experimental dislocation core in silicon. A picoscopic accuracy is obtained if the noise level is below a computable threshold.

## Summary (pipeline, original wording)

- **Problem:** The best accuracy is required to analyze the structure of critical interfaces, hence advanced computational methods are required to analyze high-resolution TEM images.
- **Method:** To denoise and super-resolve the positions of atoms from a noisy datacube, the sparse-Dirac method involves extracting the Dirac delta functions at the positions corresponding to the most probable locations of the atomic potentials, while effectively removing noise and distortions.
- **Key result:** Advantageously, the atomic decomposition of datacubes using the S-Dirac method strongly improves the distribution of metrological accuracies, even for extreme levels of noise, in the case of a theoretical fractal distribution of atoms or for an experimental dislocation core in silicon.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30416v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The best accuracy is required to analyze the structure of critical interfaces, hence advanced computational methods are required to analyze high-resolution TEM images.; To denoise and super-resolve the positions of atoms from a noisy datacube, the sparse-Dirac method involves extracting the Dirac delta functions at the positions corresponding to the most probable locations of the atomic; Fully relativistic image simulations for gold demonstrate that the ideal TEM image mainly consists of sparse atomic quasi Diracs, which agrees with the S-Dirac modeling approach.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
