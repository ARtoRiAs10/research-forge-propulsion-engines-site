# Numerical simulation of Jet-A combustion approximated by improved propane chemical kinetics

- Paper: [ntrs-19910061154](https://ntrs.nasa.gov/citations/19910061154)
- Authors: unknown
- Published: unknown · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.0671
- Topics: Combustion & Chemical Kinetics, Rocket & Jet Propulsion

## Abstract

Through the effort devoted to the chemical kinetics for propane air combustion, three mechanisms are developed. The full mechanism consists of 131 reactions. This mechanism is used as a guide for the evaluation of other mechanisms, but because of the long expected cpu time, it is not to be incorporated into the computer code KIVA-II for actual simulation. Through the sensitivity analysis, a reduced mechanism of 45 reactions is produced. But the calculated results from the 45 reaction mechanism are always low in temperature. Some efforts are devoted to correct this situation and details are included in this report. A simplified mechanism of reactions is successfully improved and computed results are compared with experimental data. Contour plots of physical parameters and species concentrations and results for emission indices of CO and NOx are presented.

## Summary (pipeline, original wording)

- **Problem:** Through the effort devoted to the chemical kinetics for propane air combustion, three mechanisms are developed.
- **Method:** The full mechanism consists of 131 reactions.
- **Key result:** The full mechanism consists of 131 reactions.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://ntrs.nasa.gov/citations/19910061154
- **Key numbers:**
  - 131 reported value — The full mechanism consists of 131 reactions. (source: https://ntrs.nasa.gov/citations/19910061154)
  - 45 reported value — Through the sensitivity analysis, a reduced mechanism of 45 reactions is produced. (source: https://ntrs.nasa.gov/citations/19910061154)
  - 45 reported value — But the calculated results from the 45 reaction mechanism are always low in temperature. (source: https://ntrs.nasa.gov/citations/19910061154)

## Buildability

- Method family: mechanism_reduction
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (mechanism_reduction)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (mechanism_reduction)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Through the effort devoted to the chemical kinetics for propane air combustion, three mechanisms are developed.; The full mechanism consists of 131 reactions.; This mechanism is used as a guide for the evaluation of other mechanisms, but because of the long expected cpu time, it is not to be incorporated into the computer code KIVA-II for actual simulation.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template mechanism_reduction
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
