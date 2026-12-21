# Capabilities, Limitations and Validation of Physics-Informed Surrogate Models for Electric Vehicle Powertrains From Component to System Level

- Paper: [2612.30365](https://arxiv.org/abs/2612.30365v1)
- Authors: Eymen Ipek, Murat Yilmaz, Mario Hirz
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2665
- Topics: ICE & Hybrid Powertrains, Engine Control & ML

## Abstract

Simulation models of electric vehicle powertrains must be accurate enough for design and validation. They must also be fast enough for drive-cycle simulation, hardware-in-the-loop testing and digital twins. Surrogate models can meet both needs. Physical knowledge can enter a surrogate in three ways. It can enter as physical features or model structure. It can enter as residuals of the governing equations in the training loss. It can also enter as a gray-box model in which a learned term corrects a physical model. This paper is a critical review of 485 studies published from 2017 to 2026. The studies cover surrogates of traction motors, inverters and lithium-ion batteries, and their coupling at system level. The surrogates are sorted into four physics-integration levels. For each component, the review shows what each level can and cannot do. It also checks the evidence behind the results: reference data, validation against measurements, extrapolation tests, real-time use and coupling. Data-driven surrogates are the main tool for the design optimization of traction motors. However, they are mostly trained and tested on finite-element data, and these data are rarely compared with measurements. Physics-informed and hybrid models are common in thermal, loss and battery modeling. They are validated on measurements much more often. Of all studies, 52.6% are validated on simulation data only, 7.0% test extrapolation and 3.9% run on embedded or hardware-in-the-loop targets. Few studies compare sampling plans or ways to split the data. The inverter is the least studied component. No study measures how the errors of component surrogates spread through a coupled powertrain model. The review gives recommendations for reporting and lists open research challenges. It also outlines a procedure to select validated component surrogates for system-level digital twins with several objectives.

## Summary (pipeline, original wording)

- **Problem:** However, they are mostly trained and tested on finite-element data, and these data are rarely compared with measurements.
- **Method:** This paper is a critical review of 485 studies published from 2017 to 2026.
- **Key result:** This paper is a critical review of 485 studies published from 2017 to 2026.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, they are mostly trained and tested on finite-element data, and these data are rarely compared with measurements.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30365v1
- **Key numbers:**
  - 485 reported value — This paper is a critical review of 485 studies published from 2017 to 2026. (source: https://arxiv.org/abs/2612.30365v1)
  - 2017 reported value — This paper is a critical review of 485 studies published from 2017 to 2026. (source: https://arxiv.org/abs/2612.30365v1)
  - 2026 reported value — This paper is a critical review of 485 studies published from 2017 to 2026. (source: https://arxiv.org/abs/2612.30365v1)
  - 52.6 reported value (%) — Of all studies, 52.6% are validated on simulation data only, 7.0% test extrapolation and 3.9% run on embedded or hardware-in-the-loop targets. (source: https://arxiv.org/abs/2612.30365v1)
  - 7.0 reported value (%) — Of all studies, 52.6% are validated on simulation data only, 7.0% test extrapolation and 3.9% run on embedded or hardware-in-the-loop targets. (source: https://arxiv.org/abs/2612.30365v1)
  - 3.9 reported value (%) — Of all studies, 52.6% are validated on simulation data only, 7.0% test extrapolation and 3.9% run on embedded or hardware-in-the-loop targets. (source: https://arxiv.org/abs/2612.30365v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: real-time, design, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Simulation models of electric vehicle powertrains must be accurate enough for design and validation.; They must also be fast enough for drive-cycle simulation, hardware-in-the-loop testing and digital twins.; Surrogate models can meet both needs.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
