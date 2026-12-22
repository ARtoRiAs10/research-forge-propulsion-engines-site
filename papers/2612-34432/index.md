# Speed caps and damping against stop-and-go waves on a ring road: a min-plus algebra approach

- Paper: [2612.34432](https://arxiv.org/abs/2612.34432v1)
- Authors: Nadir Farhi
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.2871
- Topics: Engine Control & ML

## Abstract

Speed regulation, by variable speed limits or by the cruise control of equipped vehicles, is a main tool proposed to damp stop-and-go waves. We study it in cumulative-flow models of a ring road. Starting from the kinematic-wave model (KW), we introduce a damped model (DKW), a cruise-control model (CC) and their combination (DCC). CC caps every car at the asymptotic mean speed of the uncontrolled traffic. Writing the four models as one monotone recursion, we derive their limit flows in closed form with min-plus algebra and nonexpansive maps. The speed cap keeps the limit flow of KW and shortens the period of its asymptotic regime, while damping costs an explicit amount of flow. Simulations show that the cap alone cannot equalise the density, that damping equalises it at a flow cost, and that the combination equalises fastest. Calibrated on the Arizona ring experiments, KW reproduces the mean flow and the level of the oscillations. Damping is rejected, and the growth of the waves is out of reach of all models. An interactive simulator of the four models is available at https://nadir-farhi.github.io/HighwayEnv-Ring-Cruise-Control/macroscopic.html.

## Summary (pipeline, original wording)

- **Problem:** We study it in cumulative-flow models of a ring road.
- **Method:** Starting from the kinematic-wave model (KW), we introduce a damped model (DKW), a cruise-control model (CC) and their combination (DCC).
- **Key result:** An interactive simulator of the four models is available at https://nadir-farhi.github.io/HighwayEnv-Ring-Cruise-Control/macroscopic.html.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34432v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Speed regulation, by variable speed limits or by the cruise control of equipped vehicles, is a main tool proposed to damp stop-and-go waves.; We study it in cumulative-flow models of a ring road.; Starting from the kinematic-wave model (KW), we introduce a damped model (DKW), a cruise-control model (CC) and their combination (DCC).; Writing the four models as one monotone recursion, we derive their limit flows in closed form with min-plus algebra and nonexpansive maps.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
