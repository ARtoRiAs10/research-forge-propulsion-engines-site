# Rotational symmetry and optimal shear dispersion in multiple-relaxation-time regularized lattice Boltzmann models on D3Q27

- Paper: [2612.37147](https://arxiv.org/abs/2612.37147v1)
- Authors: Xuhui Li, Xiaowen Shan
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.3060
- Topics: ICE & Hybrid Powertrains

## Abstract

We investigate the extent to which relaxation rates can reduce directional errors in shear diffusion for two classes of multiple-relaxation-time regularized lattice Boltzmann (MRT-RLB) models on D3Q27, \Amodel{} and \Bmodel{}. Trapezoidal integration followed by the discrete lattice restriction maps seven relaxation rates of a rotationally invariant collision operator in continuous velocity space to six effective rates, and we characterize the region corresponding to positive continuous relaxation times. With zero fourth-order targets, \Amodel{} attains a sharp minimax bound on the quartic shear error and minimizes a constrained spherical average of the sixth-degree error. In \Bmodel{}, a rotation-equivariant lift of the stress deviator renders the quartic coefficient isotropic and reduces its magnitude below the zero-target bound at low viscosity. Nevertheless, no choice of fourth-order rates extends this isotropy to sixth degree when ranks five and six relax at unit rate. A transverse phase matrix predicts polarization coupling under translation and identifies the orientations admitting fourth-order phase accuracy. For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in the energy decay rate. On coarser grids, however, \Bmodel{} remains stable, whereas \Amodel{} loses stability even when its fourth-order rates admit positive continuous relaxation times.

## Summary (pipeline, original wording)

- **Problem:** On coarser grids, however, \Bmodel{} remains stable, whereas \Amodel{} loses stability even when its fourth-order rates admit positive continuous relaxation times.
- **Method:** Trapezoidal integration followed by the discrete lattice restriction maps seven relaxation rates of a rotationally invariant collision operator in continuous velocity space to six effective rates, and we characterize the region corresponding to positive continuous relaxation times.
- **Key result:** We investigate the extent to which relaxation rates can reduce directional errors in shear diffusion for two classes of multiple-relaxation-time regularized lattice Boltzmann (MRT-RLB) models on D3Q27, \Amodel{} and \Bmodel{}.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** On coarser grids, however, \Bmodel{} remains stable, whereas \Amodel{} loses stability even when its fourth-order rates admit positive continuous relaxation times.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{Re} = 1600$; $\mathrm{Ma} = 0.05$; $256^3$
- **Source:** https://arxiv.org/abs/2612.37147v1
- **Key numbers:**
  - 1600 reported value — For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in t (source: https://arxiv.org/abs/2612.37147v1)
  - 0.05 reported value — For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in t (source: https://arxiv.org/abs/2612.37147v1)
  - 256 reported value — For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in t (source: https://arxiv.org/abs/2612.37147v1)
  - 0.627 reported value — For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in t (source: https://arxiv.org/abs/2612.37147v1)
  - 0.751 reported value — For the Taylor--Green vortex at $\mathrm{Re} = 1600$ and $\mathrm{Ma} = 0.05$ on a $256^3$ grid, \Amodel{} and \Bmodel{} yield comparable relative errors of $0.627\%$ and $0.751\%$, respectively, in t (source: https://arxiv.org/abs/2612.37147v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigate the extent to which relaxation rates can reduce directional errors in shear diffusion for two classes of multiple-relaxation-time regularized lattice Boltzmann (MRT-RLB) models on D3Q27, \Amodel{} and \Bmo; Trapezoidal integration followed by the discrete lattice restriction maps seven relaxation rates of a rotationally invariant collision operator in continuous velocity space to six effective rates, and we characterize the
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
