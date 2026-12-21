# A family of transcritical exact solutions for the 2D nonlinear shallow water equations: draining vortex inspired by a black hole

- Paper: [2612.29918](https://arxiv.org/abs/2612.29918v1)
- Authors: Behzad Nazari
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.2699
- Topics: Electric Propulsion

## Abstract

The 2D shallow water equations are the most widely used governing equations for flood modelling. Exact solutions are essential for verifying their solvers, as such solutions are free of scale effects and uncertainties inherent in measured data. To our knowledge, no exact solution has smooth 2D transcritical flow on a flat bed, where the emergence of flow regimes can be decoupled from topographic forcing. We adopt the draining vortex, a rotating black-hole analogue whose convergence causes a transcritical transition on a flat bed. Under the constant-discharge assumption of standard vortex models, no smooth steady transcritical solution exists. To remedy this, we include a distributed sink in both the continuity and momentum equations, assuming the sink removes the flow with its local velocity. The equations then reduce to conservation of total head and circulation, giving exact solutions with a smooth transcritical transition and a dry core reached at finite speed. As the solutions are exact, any difference from numerical results is purely the scheme's error. We also present exact solutions for incremental variants that test conditions reported as challenging for flood models to treat: a reversed sink for a white hole analogue, with a rotating hydraulic jump under certain far-field boundary conditions; a bed step for abrupt topography; uniform translation for an unsteady moving wet/dry front; and friction, including a spatially varied Manning roughness, for which the circulation is prescribed instead of the sink. A further unsteady 2D benchmark is obtained for wave propagation over the proposed transcritical vortex solution.

## Summary (pipeline, original wording)

- **Problem:** The 2D shallow water equations are the most widely used governing equations for flood modelling.
- **Method:** Exact solutions are essential for verifying their solvers, as such solutions are free of scale effects and uncertainties inherent in measured data.
- **Key result:** The 2D shallow water equations are the most widely used governing equations for flood modelling.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Under the constant-discharge assumption of standard vortex models, no smooth steady transcritical solution exists.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29918v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We adopt the draining vortex, a rotating black-hole analogue whose convergence causes a transcritical transition on a flat bed.; To remedy this, we include a distributed sink in both the continuity and momentum equations, assuming the sink removes the flow with its local velocity.; The equations then reduce to conservation of total head and circulation, giving exact solutions with a smooth transcritical transition and a dry core reached at finite speed.; We also present exact solutions for incremental variants that test conditions reported as challenging for flood models to treat: a reversed sink for a white hole analogue, with a rotating hydraulic jump under certain far
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
