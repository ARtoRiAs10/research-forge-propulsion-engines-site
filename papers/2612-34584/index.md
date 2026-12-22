# Analytic Nuclear Gradients for RI-Doubles Connected Moments: Backward Differentiation, an Orbital Z-Vector, and Lanczos Projection

- Paper: [2612.34584](https://arxiv.org/abs/2612.34584v1)
- Authors: Yufei Bu, Chongxiao Zhao, Tianzong Mao, Wenjie Dou
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2767
- Topics: ICE & Hybrid Powertrains

## Abstract

Analytic nuclear gradients provide the forces needed to optimize molecular geometries. We derive and implement analytic nuclear gradients of the resolution-of-the-identity doubles connected moments (RI-DCM) energy for molecular geometry optimization. The gradient includes the response of the auxiliary Coulomb metric and of the Hartree--Fock orbitals. For a fixed geometry and DCM order, backward differentiation yields the integral and orbital-energy adjoints required by all Cartesian components in one reverse pass through the doubles recursion, and a single orbital Z-vector solve accounts for the occupied--virtual orbital response. To reduce ill-conditioning of the moment system built from nearly linearly dependent power vectors at high orders, we project the doubles operator onto a fully reorthogonalized Lanczos basis of the same Krylov subspace. The gradient includes the nuclear-coordinate dependence of this basis, evaluated on smooth branches of fixed Krylov rank with a nonsingular projected operator. For one selected Cartesian component in each of eight molecules, the backward Lanczos gradient agrees with the independently differentiated forward gradient to the reported precision. The eight components with available central energy differences agree with the backward gradients within $4\times10^{-7}$ hartree/bohr in magnitude.

## Summary (pipeline, original wording)

- **Problem:** Analytic nuclear gradients provide the forces needed to optimize molecular geometries.
- **Method:** We derive and implement analytic nuclear gradients of the resolution-of-the-identity doubles connected moments (RI-DCM) energy for molecular geometry optimization.
- **Key result:** To reduce ill-conditioning of the moment system built from nearly linearly dependent power vectors at high orders, we project the doubles operator onto a fully reorthogonalized Lanczos basis of the same Krylov subspace.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $4\times10^{-7}$
- **Source:** https://arxiv.org/abs/2612.34584v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We derive and implement analytic nuclear gradients of the resolution-of-the-identity doubles connected moments (RI-DCM) energy for molecular geometry optimization.; For a fixed geometry and DCM order, backward differentiation yields the integral and orbital-energy adjoints required by all Cartesian components in one reverse pass through the doubles recursion, and a single orbital Z-; To reduce ill-conditioning of the moment system built from nearly linearly dependent power vectors at high orders, we project the doubles operator onto a fully reorthogonalized Lanczos basis of the same Krylov subspace.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
