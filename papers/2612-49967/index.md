# A Generalized Finite-Element Formulation of Steady-State Power Flow Across Devices, Power Plants, and Recursive Subnetworks

- Paper: [2612.49967](https://arxiv.org/abs/2612.49967v1)
- Authors: Tianshi Cheng, Venkata Dinavahi
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.3293
- Topics: Engine Control & ML, Heat Transfer

## Abstract

Steady-state AC power flow traditionally models controls and operating limits through bus classifications (PQ, PV, Slack) and auxiliary buses. This paper presents a generalized finite-element power-flow (GFEM-PF) formulation that restores the primary modeling unit to physical devices and substructures across both smooth Newton iterations and nonsmooth continuation. Every busbar acts as a passive Kirchhoff Current Law (KCL) junction carrying polar voltage coordinates $x_i = [θ_i, |V_i|]^\top$, while each element---transformers, generating stations, grid-forming (GFM) voltage-source converters (VSCs), battery storage, and recursive subnetworks---encapsulates its internal states, control laws, and inequality limits inside a local semismooth complementarity system. Static condensation exports a consistent terminal tangent to the host network through zero-fill-in diagonal stamps and on-demand coordination borders. For GFM converters sharing island-wide active power, consistent condensation yields the constraint-dependent effective participation sensitivity $w_i^{\mathrm{eff}} = \partial P_i / \partial ρ$ and active--reactive cross-coupling $\partial Q_i / \partial ρ$ directly in the global Jacobian without altering sparsity. Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEEE 39/118/300 and 1,750-bus SimBench 2034 networks up to the 70,000-bus ACTIVSg70k grid (11 iterations, 1.65 s cold start, 3,542 simultaneous reactive limits, zero KKT violations), achieving $<10^{-12}$ global/Kron parity and zero symbolic rebuilds across switching.

## Summary (pipeline, original wording)

- **Problem:** Steady-state AC power flow traditionally models controls and operating limits through bus classifications (PQ, PV, Slack) and auxiliary buses.
- **Method:** This paper presents a generalized finite-element power-flow (GFEM-PF) formulation that restores the primary modeling unit to physical devices and substructures across both smooth Newton iterations and nonsmooth continuation.
- **Key result:** Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEEE 39/118/300 and 1,750-bus SimBench 2034 networks up to the 70,000-bus ACTIVSg70k grid (11 iterations, 1.65 s cold start, 3,542 simultaneous reactive limits, zero KKT violations), achieving $<10^{-12}$ global/Kron parity and zero symbolic rebuilds across switching.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $x_i = [θ_i, |V_i|]^\top$; $w_i^{\mathrm{eff}} = \partial P_i / \partial ρ$; $\partial Q_i / \partial ρ$
- **Source:** https://arxiv.org/abs/2612.49967v1
- **Key numbers:**
  - 39 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)
  - 118 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)
  - 300 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)
  - 750 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)
  - 2034 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)
  - 70 reported value — Combined with adjacent-face box-complementarity transitions, event-bordered recursive continuation, pure-matrix DC cold-start, and second-order local subgrid equivalents, GFEM-PF is validated from IEE (source: https://arxiv.org/abs/2612.49967v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Steady-state AC power flow traditionally models controls and operating limits through bus classifications (PQ, PV, Slack) and auxiliary buses.; This paper presents a generalized finite-element power-flow (GFEM-PF) formulation that restores the primary modeling unit to physical devices and substructures across both smooth Newton iterations and nonsmooth continuat; Every busbar acts as a passive Kirchhoff Current Law (KCL) junction carrying polar voltage coordinates $x_i = [θ_i, |V_i|]^\top$, while each element---transformers, generating stations, grid-forming (GFM) voltage-source 
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
