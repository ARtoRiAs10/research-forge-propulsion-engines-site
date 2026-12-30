# Economised open path integrals for nuclear momentum distributions

- Paper: [2612.37703](https://arxiv.org/abs/2612.37703v1)
- Authors: Hengtai Zheng, David Manolopoulos, Michele Ceriotti
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3064
- Topics: ICE & Hybrid Powertrains, Fuel Cells & Hydrogen

## Abstract

We extend the economised path integral approach to the calculation of quantum momentum distributions using open paths. The internal normal-mode frequencies of the open path are determined by jointly fitting its harmonic mean-square radius of gyration and end-to-end variance over the range of physical frequencies of the system of interest. The construction retains the open-chain normal-mode transformation and the standard estimators of the Trotter open path integral, preserving the symmetry of the open chain polymer spring matrix exactly. The resulting harmonic fitting errors decrease substantially faster with bead number than those obtained using Trotter frequencies over the range examined. We test the method on a one-dimensional quartic oscillator and on proton momentum distributions in hexagonal ice at $271\,\mathrm{K}$. For the quartic oscillator, 8 Eco beads give agreement with a diagonalisation benchmark comparable to that obtained with 32 Trotter beads. For hexagonal ice, the 16-bead Eco distribution closely follows the converged 64-bead Trotter momentum distribution. Using a machine-learned interatomic potential, we apply the method to water confined in MOF-801 and to the ferroelectric material potassium dihydrogen phosphate (KDP). These applications find little impact of water crowding on the radial proton momentum distribution in MOF-801 and no evidence of a secondary maximum in the momentum profile along the hydrogen bond in KDP.

## Summary (pipeline, original wording)

- **Problem:** We extend the economised path integral approach to the calculation of quantum momentum distributions using open paths.
- **Method:** The internal normal-mode frequencies of the open path are determined by jointly fitting its harmonic mean-square radius of gyration and end-to-end variance over the range of physical frequencies of the system of interest.
- **Key result:** We test the method on a one-dimensional quartic oscillator and on proton momentum distributions in hexagonal ice at $271\,\mathrm{K}$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $271\,\mathrm{K}$
- **Source:** https://arxiv.org/abs/2612.37703v1
- **Key numbers:**
  - 271 reported value — We test the method on a one-dimensional quartic oscillator and on proton momentum distributions in hexagonal ice at $271\,\mathrm{K}$. (source: https://arxiv.org/abs/2612.37703v1)
  - 32 reported value — For the quartic oscillator, 8 Eco beads give agreement with a diagonalisation benchmark comparable to that obtained with 32 Trotter beads. (source: https://arxiv.org/abs/2612.37703v1)
  - 16 reported value — For hexagonal ice, the 16-bead Eco distribution closely follows the converged 64-bead Trotter momentum distribution. (source: https://arxiv.org/abs/2612.37703v1)
  - 64 reported value — For hexagonal ice, the 16-bead Eco distribution closely follows the converged 64-bead Trotter momentum distribution. (source: https://arxiv.org/abs/2612.37703v1)
  - 801 reported value — Using a machine-learned interatomic potential, we apply the method to water confined in MOF-801 and to the ferroelectric material potassium dihydrogen phosphate (KDP). (source: https://arxiv.org/abs/2612.37703v1)
  - 801 reported value — These applications find little impact of water crowding on the radial proton momentum distribution in MOF-801 and no evidence of a secondary maximum in the momentum profile along the hydrogen bond in  (source: https://arxiv.org/abs/2612.37703v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: benchmark, application, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We extend the economised path integral approach to the calculation of quantum momentum distributions using open paths.; The internal normal-mode frequencies of the open path are determined by jointly fitting its harmonic mean-square radius of gyration and end-to-end variance over the range of physical frequencies of the system of interest; We test the method on a one-dimensional quartic oscillator and on proton momentum distributions in hexagonal ice at $271\,\mathrm{K}$.; Using a machine-learned interatomic potential, we apply the method to water confined in MOF-801 and to the ferroelectric material potassium dihydrogen phosphate (KDP).
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
