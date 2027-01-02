# Surface participation of superconducting circuits from two capacitance calculations

- Paper: [2612.38566](https://arxiv.org/abs/2612.38566v1)
- Authors: Joseph Yaker, Nicolas Dirnegger
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3450
- Topics: ICE & Hybrid Powertrains

## Abstract

The contribution of a thin dielectric layer to loss in a superconducting circuit is proportional to its surface participation, the fraction of electric energy stored in the layer. Direct evaluation typically requires resolving nanometer-scale features in millimeter-scale circuits. We instead infer surface participation from the sensitivity of capacitance to small displacements of the metal edges. This sensitivity and the electric energy stored near the edges depend on the same integral of the squared edge-field amplitude. We obtain the sensitivity from two capacitance calculations by expanding and contracting the metal pattern by about 1 micrometer. The one remaining length, an inner cutoff set by the edge profile, is calibrated once for each interface and fabrication process. For six complete qubit layouts, the predicted metal-substrate participations agree with boundary-element calculations to within 4%. Together, the two finite-element calculations take about a minute. A learned capacitance model reduces this time to about a second, with participation estimates within 10% of boundary-element values for six rectangular-pad layouts. The same sensitivity predicts frequency shifts due to over-etching, allowing layouts of equal capacitance to be compared in terms of surface participation and etch tolerance.

## Summary (pipeline, original wording)

- **Problem:** The contribution of a thin dielectric layer to loss in a superconducting circuit is proportional to its surface participation, the fraction of electric energy stored in the layer.
- **Method:** Direct evaluation typically requires resolving nanometer-scale features in millimeter-scale circuits.
- **Key result:** We obtain the sensitivity from two capacitance calculations by expanding and contracting the metal pattern by about 1 micrometer.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** The one remaining length, an inner cutoff set by the edge profile, is calibrated once for each interface and fabrication process.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.38566v1
- **Key numbers:**
  - 4 reported value (%) — For six complete qubit layouts, the predicted metal-substrate participations agree with boundary-element calculations to within 4%. (source: https://arxiv.org/abs/2612.38566v1)
  - 10 reported value (%) — A learned capacitance model reduces this time to about a second, with participation estimates within 10% of boundary-element values for six rectangular-pad layouts. (source: https://arxiv.org/abs/2612.38566v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We instead infer surface participation from the sensitivity of capacitance to small displacements of the metal edges.; We obtain the sensitivity from two capacitance calculations by expanding and contracting the metal pattern by about 1 micrometer.; The one remaining length, an inner cutoff set by the edge profile, is calibrated once for each interface and fabrication process.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
