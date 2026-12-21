# Inventory-Recovery-Aware Refueling Coordination of Fuel-Cell Heavy Goods Vehicles in Capacity-Constrained Hydrogen Corridors

- Paper: [2612.30491](https://arxiv.org/abs/2612.30491v1)
- Authors: Yiming Xu, Fulong Yao, Ruiyang He, Wentao Huang, Kecheng He, Maurizio Albano, Liana Cipcigan
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.2736
- Topics: Fuel Cells & Hydrogen, Engine Control & ML

## Abstract

Hydrogen corridors for fuel-cell electric heavy goods vehicles will be deployed in stages, yet freight services cannot wait for a dense, high-capacity refueling network. This study formulates early corridor operation as an event-driven multi-agent decision problem that couples vehicle routing, driver-hours compliance, finite station inventory, time-varying hydrogen replenishment, refueling capacity, and queueing. We propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which lets trucks respond to earlier bookings and assigns each truck credit for the change its decision makes to projected station pressure. Across three hydrogen-supply conditions and five paired seeds, HIRM-HAPPO completed all 15 fleet tasks. Relative to HAPPO, the strongest standard learning baseline, it reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5%, without increasing hydrogen refueling stops. Among the tested supply levels, HAPPO first matched the completion rate, fleet completion time, and queueing performance of HIRM-HAPPO at 250 kg per day per station when supplied with 1000 kg per day per station. These results establish coordinated control as an operational bridge between pilot deployment and mature hydrogen infrastructure, allowing long-haul fuel-cell freight services to begin before corridor capacity is fully expanded.

## Summary (pipeline, original wording)

- **Problem:** This study formulates early corridor operation as an event-driven multi-agent decision problem that couples vehicle routing, driver-hours compliance, finite station inventory, time-varying hydrogen replenishment, refueling capacity, and queueing.
- **Method:** We propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which lets trucks respond to earlier bookings and assigns each truck credit for the change its decision makes to projected station pressure.
- **Key result:** Across three hydrogen-supply conditions and five paired seeds, HIRM-HAPPO completed all 15 fleet tasks.
- **Claimed novelty:** Among the tested supply levels, HAPPO first matched the completion rate, fleet completion time, and queueing performance of HIRM-HAPPO at 250 kg per day per station when supplied with 1000 kg per day per station.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30491v1
- **Key numbers:**
  - 15 reported value — Across three hydrogen-supply conditions and five paired seeds, HIRM-HAPPO completed all 15 fleet tasks. (source: https://arxiv.org/abs/2612.30491v1)
  - 37.8 reported value (%) — Relative to HAPPO, the strongest standard learning baseline, it reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5%, without increasing hydrogen refueling stops. (source: https://arxiv.org/abs/2612.30491v1)
  - 69.5 reported value (%) — Relative to HAPPO, the strongest standard learning baseline, it reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5%, without increasing hydrogen refueling stops. (source: https://arxiv.org/abs/2612.30491v1)
  - 250 reported value — Among the tested supply levels, HAPPO first matched the completion rate, fleet completion time, and queueing performance of HIRM-HAPPO at 250 kg per day per station when supplied with 1000 kg per day  (source: https://arxiv.org/abs/2612.30491v1)
  - 1000 reported value — Among the tested supply levels, HAPPO first matched the completion rate, fleet completion time, and queueing performance of HIRM-HAPPO at 250 kg per day per station when supplied with 1000 kg per day  (source: https://arxiv.org/abs/2612.30491v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, optimization, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose Hydrogen Inventory-Recovery Marginal-credit Heterogeneous-Agent Proximal Policy Optimization (HIRM-HAPPO), which lets trucks respond to earlier bookings and assigns each truck credit for the change its decisio; Relative to HAPPO, the strongest standard learning baseline, it reduced mean fleet completion time by 37.8% and P95 cumulative queueing time by 69.5%, without increasing hydrogen refueling stops.; Among the tested supply levels, HAPPO first matched the completion rate, fleet completion time, and queueing performance of HIRM-HAPPO at 250 kg per day per station when supplied with 1000 kg per day per station.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
