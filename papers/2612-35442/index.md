# SIE-GSTC Formulation for Closed Bianisotropic Metasurfaces with Passive Lossless Synthesis

- Paper: [2612.35442](https://arxiv.org/abs/2612.35442v1)
- Authors: German Farinas Perez, Jordan Budhu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.2837
- Topics: ICE & Hybrid Powertrains

## Abstract

Modeling closed bianisotropic metasurfaces using surface integral equations (SIEs) requires coupling the interior and exterior fields through the electric, magnetic, and magnetoelectric surface tensors. We present an SIE formulation incorporating generalized sheet transition conditions (GSTCs) with normal surface polarizations omitted. The GSTCs express the boundary fields in terms of equivalent currents, and these relations are substituted into the interior and exterior SIEs. This preserves standard SIE operator assembly and confines the surface-parameter dependence to local coupling terms. The same GSTCs are recast as a least-squares problem for reciprocal surface parameters, with emphasis on passive lossless synthesis. These designs require local conservation of normal power. One or several prescribed transformations are fitted using a common tensor set. Spherical and circular-arc spindle examples demonstrate dipole impedance matching and polarization conversion for uniform and spatially varying sheets, with simulated fields agreeing with prescribed targets and independent reference solutions. In the polarization-conversion example, adding a complementary transformation uniquely determines the surface parameters within the reciprocal lossless model.

## Summary (pipeline, original wording)

- **Problem:** The same GSTCs are recast as a least-squares problem for reciprocal surface parameters, with emphasis on passive lossless synthesis.
- **Method:** We present an SIE formulation incorporating generalized sheet transition conditions (GSTCs) with normal surface polarizations omitted.
- **Key result:** In the polarization-conversion example, adding a complementary transformation uniquely determines the surface parameters within the reciprocal lossless model.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35442v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present an SIE formulation incorporating generalized sheet transition conditions (GSTCs) with normal surface polarizations omitted.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
