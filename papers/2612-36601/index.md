# Model Predictive Online Trajectory Planning for Transient-Aware Energy Management of Fuel Cell Plug-in Hybrid Electric Vehicles

- Paper: [2612.36601](https://arxiv.org/abs/2612.36601v1)
- Authors: Hikaru Hoshino, Katsuki Iwai, Katsuya Shigematsu, Eiko Furutani
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2890
- Topics: Fuel Cells & Hydrogen, Engine Control & ML, ICE & Hybrid Powertrains, Thermodynamic Cycles

## Abstract

Energy management of Fuel Cell (FC) plug-in hybrid electric vehicles involves long-term planning of battery utilization over a trip as well as short-term power allocation between the FC and the battery. At both time scales, existing approaches generally overlook the effects of fast FC air-supply dynamics on energy efficiency. Studies on dynamic FC control address these dynamics but typically treat the FC power demand as exogenous. To bridge this gap, this paper proposes a Nonlinear Model Predictive Control (NMPC)-based online trajectory planner that jointly optimizes short-term power allocation and FC air-supply operation while coordinating with long-term State-of-Charge (SOC) planning. To enable this coordination, a new scheme, termed Interval Discharge Coordination (IDC), is introduced, which allows the higher-level SOC planner to specify interval-level battery discharge budgets and obtain the corresponding transient-aware efficiency information. At the shorter time scale, the proposed joint optimization reduces hydrogen consumption at comparable battery utilization levels. For real-time execution of the proposed NMPC, a differential dynamic programming-based algorithm is developed by incorporating a non-uniformly spaced prediction horizon through variational-equation-based discretization, improving the trade-off between hydrogen consumption and power tracking accuracy while maintaining real-time computational feasibility.

## Summary (pipeline, original wording)

- **Problem:** Energy management of Fuel Cell (FC) plug-in hybrid electric vehicles involves long-term planning of battery utilization over a trip as well as short-term power allocation between the FC and the battery.
- **Method:** To bridge this gap, this paper proposes a Nonlinear Model Predictive Control (NMPC)-based online trajectory planner that jointly optimizes short-term power allocation and FC air-supply operation while coordinating with long-term State-of-Charge (SOC) planning.
- **Key result:** At the shorter time scale, the proposed joint optimization reduces hydrogen consumption at comparable battery utilization levels.
- **Claimed novelty:** To enable this coordination, a new scheme, termed Interval Discharge Coordination (IDC), is introduced, which allows the higher-level SOC planner to specify interval-level battery discharge budgets and obtain the corresponding transient-aware efficiency information.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.36601v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: real-time, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: For real-time execution of the proposed NMPC, a differential dynamic programming-based algorithm is developed by incorporating a non-uniformly spaced prediction horizon through variational-equation-based discretization, 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
