# Multi-advisor Learning-based Control for Event-driven Home Energy Management Toward Cost Efficiency and Energy Resilience

- Paper: [2612.34310](https://arxiv.org/abs/2612.34310v1)
- Authors: Haoxuan Dong, Liangcai Xu, Hussain Kazmi, Maomao Hu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.2827
- Topics: Engine Control & ML, ICE & Hybrid Powertrains, Thermodynamic Cycles

## Abstract

Residential buildings increasingly integrate photovoltaic generation, energy storage systems, battery electric vehicles, heat pumps, and flexible household appliances. Maximizing the utilization of variable and uncertain onsite photovoltaic generation while maintaining thermal comfort and minimizing operating costs becomes increasingly complex, given limited battery storage capacity and demand-side flexibility. The need to ensure vehicle mobility readiness and household energy resilience during extreme-weather-induced power outages makes this coordination even more challenging. To address these challenges, this study proposes an event-driven home energy management (HEM) strategy using multi-advisor learning-based control (MALC) to reduce operating costs and enhance energy resilience. Six operating events are defined to characterize major supply-side disturbances and demand-side service requirements, providing the basis for the HEM problem formulation. Function-oriented advisors translate the current operating context into structured control intents, which are assembled into candidate actions and screened for physical feasibility and resilience-related service risks. A multi-head multilayer perceptron network predicts the mobility, service, thermal, cost, grid import, and photovoltaic curtailment outcomes of candidate actions to support resilience-prioritized online ranking. The proposed MALC is evaluated using a representative residential study in Singapore under randomized operating scenarios. Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by 24.12%, 24.73%, and 9.33%, respectively. Furthermore, MALC reduces the mean single-step computation time by 80.70% relative to model predictive control.

## Summary (pipeline, original wording)

- **Problem:** To address these challenges, this study proposes an event-driven home energy management (HEM) strategy using multi-advisor learning-based control (MALC) to reduce operating costs and enhance energy resilience.
- **Method:** Maximizing the utilization of variable and uncertain onsite photovoltaic generation while maintaining thermal comfort and minimizing operating costs becomes increasingly complex, given limited battery storage capacity and demand-side flexibility.
- **Key result:** To address these challenges, this study proposes an event-driven home energy management (HEM) strategy using multi-advisor learning-based control (MALC) to reduce operating costs and enhance energy resilience.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34310v1
- **Key numbers:**
  - 000 reported value — Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by  (source: https://arxiv.org/abs/2612.34310v1)
  - 24.12 reported value (%) — Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by  (source: https://arxiv.org/abs/2612.34310v1)
  - 24.73 reported value (%) — Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by  (source: https://arxiv.org/abs/2612.34310v1)
  - 9.33 reported value (%) — Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by  (source: https://arxiv.org/abs/2612.34310v1)
  - 80.7 reported value (%) — Furthermore, MALC reduces the mean single-step computation time by 80.70% relative to model predictive control. (source: https://arxiv.org/abs/2612.34310v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Compared with rule-based control, schedule-aware rule-based control, and model predictive control, MALC achieves zero missed departures across 8,000 cases and reduces the mean net electricity cost by 24.12%, 24.73%, and ; Furthermore, MALC reduces the mean single-step computation time by 80.70% relative to model predictive control.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
