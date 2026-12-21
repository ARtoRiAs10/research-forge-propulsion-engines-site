# Ensemble-based optimisation of wall actuation promoting transition in a flat-plate boundary layer

- Paper: [2612.30453](https://arxiv.org/abs/2612.30453v1)
- Authors: Konstantinos Sarras, Riccardo Maranelli, Peter J. Schmid, Taraneh Sayadi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.2707
- Topics: Turbomachinery

## Abstract

Among the classical transition scenarios in a forced flat-plate boundary layer, fundamental (K-type), subharmonic (H-type) or oblique, the chosen path usually depends on the details of an imposed disturbance environment. Here, this choice is left to the nonlinear flow through optimisation. Blowing and suction strategies at the wall superpose a planar Tollmien-Schlichting (TS) wave and two oblique-wave pairs, at the TS frequency and at half of it, each with a free amplitude and phase. An ensemble-variational method, which requires only forward simulations of the nonlinear governing equations, then seeks the combination that maximises the finite-time growth of downstream disturbance energy at a fixed amplitude budget. Starting from a TS-dominated seed, the optimiser shifts the budget away from the TS wave within three iterations and settles with 82% on the subharmonic oblique pair. The optimum yields 35 times the response of the seed with 23% less input energy, outperforms each individual disturbance family and, unlike the seed, drives the boundary layer to breakdown. Its largest gains arise in components that are never forced: streaks and mean-flow distortion. Reference simulations show that the oblique pair grows at its linear rate while its quadratic interaction generates the streaks, a signature of oblique transition. The initial seed, by contrast, excites H-type secondary instability through its strong TS wave. Although the free phases would allow it to tune this resonance, the optimiser suppresses the TS wave, indicating that oblique transition represents the more efficient route at finite amplitude.

## Summary (pipeline, original wording)

- **Problem:** Among the classical transition scenarios in a forced flat-plate boundary layer, fundamental (K-type), subharmonic (H-type) or oblique, the chosen path usually depends on the details of an imposed disturbance environment.
- **Method:** Here, this choice is left to the nonlinear flow through optimisation.
- **Key result:** Starting from a TS-dominated seed, the optimiser shifts the budget away from the TS wave within three iterations and settles with 82% on the subharmonic oblique pair.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30453v1
- **Key numbers:**
  - 82 reported value (%) — Starting from a TS-dominated seed, the optimiser shifts the budget away from the TS wave within three iterations and settles with 82% on the subharmonic oblique pair. (source: https://arxiv.org/abs/2612.30453v1)
  - 35 reported value — The optimum yields 35 times the response of the seed with 23% less input energy, outperforms each individual disturbance family and, unlike the seed, drives the boundary layer to breakdown. (source: https://arxiv.org/abs/2612.30453v1)
  - 23 reported value (%) — The optimum yields 35 times the response of the seed with 23% less input energy, outperforms each individual disturbance family and, unlike the seed, drives the boundary layer to breakdown. (source: https://arxiv.org/abs/2612.30453v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: An ensemble-variational method, which requires only forward simulations of the nonlinear governing equations, then seeks the combination that maximises the finite-time growth of downstream disturbance energy at a fixed a; The initial seed, by contrast, excites H-type secondary instability through its strong TS wave.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
