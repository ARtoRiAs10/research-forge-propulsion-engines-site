# Compressed coupled-cluster representation for antisymmetric functions

- Paper: [2612.35506](https://arxiv.org/abs/2612.35506v1)
- Authors: Fabian Faulsitch, Jifeng Luo, Yuehaw Khoo
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3093
- Topics: Turbomachinery

## Abstract

Constructing compact representations of high-dimensional functions is a central problem in applied mathematics. We study the approximation of antisymmetric functions arising in quantum many-body problems using the coupled-cluster exponential ansatz. Truncating this parametrization defines a nonlinear approximation class, within which cluster analysis selects parameters by interpolating low-order coefficients. We instead formulate parameter selection as a weighted nonlinear least-squares problem that incorporates higher-order coefficient information. Randomized sampling and low-rank tensor factorization reduce the number of residuals and the dimension of the parameter space for large systems, respectively. Numerical experiments demonstrate reductions in the weighted coefficient error relative to interpolation and quantify the dependence of the approximation accuracy on the sampling ratio and tensor rank. We further illustrate the method through repeated projection onto the compressed approximation class during imaginary-time evolution.

## Summary (pipeline, original wording)

- **Problem:** Constructing compact representations of high-dimensional functions is a central problem in applied mathematics.
- **Method:** We study the approximation of antisymmetric functions arising in quantum many-body problems using the coupled-cluster exponential ansatz.
- **Key result:** Randomized sampling and low-rank tensor factorization reduce the number of residuals and the dimension of the parameter space for large systems, respectively.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35506v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the approximation of antisymmetric functions arising in quantum many-body problems using the coupled-cluster exponential ansatz.; Truncating this parametrization defines a nonlinear approximation class, within which cluster analysis selects parameters by interpolating low-order coefficients.; We instead formulate parameter selection as a weighted nonlinear least-squares problem that incorporates higher-order coefficient information.; We further illustrate the method through repeated projection onto the compressed approximation class during imaginary-time evolution.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
