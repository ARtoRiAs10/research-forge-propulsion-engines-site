# Efficient Generalized Kohn-Sham Density Functional Theory within an Orthogonalized Projector Augmented Wave Framework

- Paper: [2612.46955](https://arxiv.org/abs/2612.46955v1)
- Authors: Dimitri Bazile, Barry Y. Li, Yuji Kon, Tucker Allen, Minh Nguyen, Daniel Neuhauser
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2965
- Topics: ICE & Hybrid Powertrains

## Abstract

We combine the orthogonalized projector augmented-wave (OPAW) method with an efficient approach to generalized Kohn-Sham density functional theory (GKS-DFT) that enables hybrid-functional calculations on coarse real-space grids. High-momentum components of the exchange kernel are sampled using a sparse-stochastic basis, while the low-momentum components are treated deterministically. In addition, the GKS-DFT states are projected onto a subspace of local or semilocal DFT states near the Fermi level. Molecular benchmarks on hydrocarbon and flavylium polymethine dye systems demonstrate close agreement with norm-conserving pseudopotential (NCPP) and all-electron atom-centered localized-orbital (AO) basis-set implementations. By enabling coarser grids and reducing the cost of exact exchange through a hybrid deterministic-stochastic representation of the Coulomb operator, OPAW GKS-DFT leads to a reduction of the computational cost by a factor of five relative to NCPP-based calculations on finer grids.

## Summary (pipeline, original wording)

- **Problem:** We combine the orthogonalized projector augmented-wave (OPAW) method with an efficient approach to generalized Kohn-Sham density functional theory (GKS-DFT) that enables hybrid-functional calculations on coarse real-space grids.
- **Method:** High-momentum components of the exchange kernel are sampled using a sparse-stochastic basis, while the low-momentum components are treated deterministically.
- **Key result:** By enabling coarser grids and reducing the cost of exact exchange through a hybrid deterministic-stochastic representation of the Coulomb operator, OPAW GKS-DFT leads to a reduction of the computational cost by a factor of five relative to NCPP-based calculations on finer grids.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46955v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We combine the orthogonalized projector augmented-wave (OPAW) method with an efficient approach to generalized Kohn-Sham density functional theory (GKS-DFT) that enables hybrid-functional calculations on coarse real-spac; By enabling coarser grids and reducing the cost of exact exchange through a hybrid deterministic-stochastic representation of the Coulomb operator, OPAW GKS-DFT leads to a reduction of the computational cost by a factor 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
