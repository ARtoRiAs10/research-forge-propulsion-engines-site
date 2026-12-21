# Application of mixing-controlled combustion models to gas turbine combustors

- Paper: [ntrs-19910012813](https://ntrs.nasa.gov/citations/19910012813)
- Authors: unknown
- Published: unknown · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.1004
- Topics: Combustion & Chemical Kinetics, ICE & Hybrid Powertrains, Engine Control & ML, Turbomachinery

## Abstract

Gas emissions were studied from a staged Rich Burn/Quick-Quench Mix/Lean Burn combustor were studied under test conditions encountered in High Speed Research engines. The combustor was modeled at conditions corresponding to different engine power settings, and the effect of primary dilution airflow split on emissions, flow field, flame size and shape, and combustion intensity, as well as mixing, was investigated. A mathematical model was developed from a two-equation model of turbulence, a quasi-global kinetics mechanism for the oxidation of propane, and the Zeldovich mechanism for nitric oxide formation. A mixing-controlled combustion model was used to account for turbulent mixing effects on the chemical reaction rate. This model assumes that the chemical reaction rate is much faster than the turbulent mixing rate.

## Summary (pipeline, original wording)

- **Problem:** Gas emissions were studied from a staged Rich Burn/Quick-Quench Mix/Lean Burn combustor were studied under test conditions encountered in High Speed Research engines.
- **Method:** The combustor was modeled at conditions corresponding to different engine power settings, and the effect of primary dilution airflow split on emissions, flow field, flame size and shape, and combustion intensity, as well as mixing, was investigated.
- **Key result:** This model assumes that the chemical reaction rate is much faster than the turbulent mixing rate.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** The combustor was modeled at conditions corresponding to different engine power settings, and the effect of primary dilution airflow split on emissions, flow field, flame size and shape, and combustion intensity, as well as mixing, was investigated.; This model assumes that the chemical reaction rate is much faster than the turbulent mixing rate.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://ntrs.nasa.gov/citations/19910012813

## Buildability

- Method family: mechanism_reduction
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (mechanism_reduction); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (mechanism_reduction); +1: practical cues: control, application, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Gas emissions were studied from a staged Rich Burn/Quick-Quench Mix/Lean Burn combustor were studied under test conditions encountered in High Speed Research engines.; The combustor was modeled at conditions corresponding to different engine power settings, and the effect of primary dilution airflow split on emissions, flow field, flame size and shape, and combustion intensity, as well; A mathematical model was developed from a two-equation model of turbulence, a quasi-global kinetics mechanism for the oxidation of propane, and the Zeldovich mechanism for nitric oxide formation.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template mechanism_reduction
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
