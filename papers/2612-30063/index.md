# Adaptive Vibration Suppression in a Soft-Supported Beam Model of Helicopter Airframe Dynamics

- Paper: [2612.30063](https://arxiv.org/abs/2612.30063v1)
- Authors: Christian Henry Paje, Juan Augusto Paredes Salazar, Ankit Goel
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3034
- Topics: Engine Control & ML, Turbomachinery, ICE & Hybrid Powertrains

## Abstract

Helicopter airframes are subjected to periodic rotor-induced loads that excite structural vibrations and can degrade performance, structural integrity, and passenger comfort. Suppressing these vibrations is challenging because structural dynamics can be complex and uncertain, limiting the effectiveness of controllers that rely on accurate mathematical models. Motivated by these challenges, this paper develops a soft-supported beam surrogate model for investigating adaptive vibration suppression in helicopter-like flexible structures. A lumped-parameter model is developed to capture the flexible structural dynamics of the beam, with localized spring-damper elements providing compliant boundary conditions. Dynamic Mode Adaptive Control (DMAC) is investigated to suppress harmonic vibrations by combining online system identification with feedback controller synthesis using measured displacement and velocity data, without requiring knowledge of the beam dynamics for controller synthesis. Numerical simulations demonstrate vibration attenuation under harmonic excitation, including cases in which the disturbance frequency differs from the frequency incorporated in the controller's internal model. Monte Carlo simulations further investigate the sensitivity of closed-loop performance to variations in structural parameters and damping coefficients. These results demonstrate the potential of DMAC for adaptive vibration suppression in flexible structures with uncertain dynamics.

## Summary (pipeline, original wording)

- **Problem:** Motivated by these challenges, this paper develops a soft-supported beam surrogate model for investigating adaptive vibration suppression in helicopter-like flexible structures.
- **Method:** Motivated by these challenges, this paper develops a soft-supported beam surrogate model for investigating adaptive vibration suppression in helicopter-like flexible structures.
- **Key result:** These results demonstrate the potential of DMAC for adaptive vibration suppression in flexible structures with uncertain dynamics.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30063v1

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: efficient, control, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Motivated by these challenges, this paper develops a soft-supported beam surrogate model for investigating adaptive vibration suppression in helicopter-like flexible structures.; Dynamic Mode Adaptive Control (DMAC) is investigated to suppress harmonic vibrations by combining online system identification with feedback controller synthesis using measured displacement and velocity data, without req
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
