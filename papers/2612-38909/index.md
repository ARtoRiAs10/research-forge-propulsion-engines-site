# Quantum Chemical Diagnostics for Reactive Atmospheric Intermediates

- Paper: [2612.38909](https://arxiv.org/abs/2612.38909v1)
- Authors: Mitradip Das, Cangtao Yin, Markus Meuwly
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.3107
- Topics: Engine Control & ML

## Abstract

Diagnostics to assess the single- or multi-reference character along entire reaction pathways are analyzed for four different Criegee Intermediates (CIs). The $T_1$, $D_1$, and $D_2$ amplitudes are found to change gradually across intermediates and transition states, indicating a continuous transition between single-reference (SR) and MR character. Comparisons of CCSD(T) and CASPT2 reaction energetics show generally good agreement, although deviations occur for specific pathways and CASPT2 results depend on the choice of active space. These findings highlight the challenges of generating consistent high-level reference data across entire reaction pathways. For machine-learned PESs, the computational demands of MR methods and the difficulties of training neural networks directly on MR data motivate an alternative strategy: starting from an SR-based PES and incorporating MR effects through transfer learning. Overall, combining electronic-structure diagnostics with targeted MR calculations offers a practical approach to describing reactive PESs, employing SR methods wherever adequate and MR treatments where necessary.

## Summary (pipeline, original wording)

- **Problem:** These findings highlight the challenges of generating consistent high-level reference data across entire reaction pathways.
- **Method:** The $T_1$, $D_1$, and $D_2$ amplitudes are found to change gradually across intermediates and transition states, indicating a continuous transition between single-reference (SR) and MR character.
- **Key result:** The $T_1$, $D_1$, and $D_2$ amplitudes are found to change gradually across intermediates and transition states, indicating a continuous transition between single-reference (SR) and MR character.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $T_1$; $D_1$; $D_2$
- **Source:** https://arxiv.org/abs/2612.38909v1

## Buildability

- Method family: engine_map
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: practical, diagnostic
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Diagnostics to assess the single- or multi-reference character along entire reaction pathways are analyzed for four different Criegee Intermediates (CIs).; The $T_1$, $D_1$, and $D_2$ amplitudes are found to change gradually across intermediates and transition states, indicating a continuous transition between single-reference (SR) and MR character.; Comparisons of CCSD(T) and CASPT2 reaction energetics show generally good agreement, although deviations occur for specific pathways and CASPT2 results depend on the choice of active space.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
