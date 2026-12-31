# An Eco-Driving Approach for Connected and Automated Vehicles at Signalized Intersections Under Queue Uncertainty

- Paper: [2612.48419](https://arxiv.org/abs/2612.48419v1)
- Authors: Jie Han, Hanghang Cui, Arash Khalatbarisoltani, Hai L. Vu, Jun Yang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Residual vehicle queues at signalized intersections introduce uncertain discharge delays, limiting the effectiveness of eco-driving strategies relying solely on signal phase and timing (SPaT) information. To address this challenge, this paper proposes an eco-driving approach, termed Eco-SQD, which incorporates stochastic queue discharge predictions into a risk-aware model predictive control (MPC) framework for connected and automated vehicles (CAVs) operating in mixed traffic with human-driven vehicles (HVs). Specifically, a data-driven stochastic queue discharge (SQD) model is developed to capture heterogeneous vehicle startup delays and stochastic acceleration behavior. A rolling probabilistic prediction method is then introduced to update the distribution of remaining queue discharge time using real-time vehicle observations. The predicted distribution defines a passage constraint at a prescribed risk level, which is incorporated into variable-horizon MPC to balance energy consumption, driving comfort, and travel progress. The SQD model is evaluated using naturalistic queue trajectories, and Eco-SQD is assessed in single- and multiple-intersection scenarios. At green onset, SQD reduces discharge-time mean absolute error (MAE) by 28.4% and 8.2% relative to two calibrated deterministic baselines. SQD with startup-distribution updating (SQD-w-SU) further reduces discharge-time MAE by 15.6%. Across 100 paired trials with random ego vehicle's departure times, Eco-SQD reduces energy consumption by an average of 17.96% relative to the intelligent driver model (IDM), with a small increase of 3.4 sec in average travel time. Furthermore, the average number of stops decreases from 5.04 to 0.66.

## Summary (pipeline, original wording)

_No summary generated._
