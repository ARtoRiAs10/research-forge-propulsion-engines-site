# Global Virtual Node-Enhanced Graph Neural Networks for AC Power Flow Prediction

- Paper: [2612.45963](https://arxiv.org/abs/2612.45963v1)
- Authors: Jen-Hao Teng, Kuan-Yu Lin
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The inverse AC power flow (PF) Jacobian is generally dense, indicating that power injections can influence voltage states beyond the finite receptive field of local graph neural networks (GNNs). For operating scenarios with identical local inputs but different reference voltages, a conditional lower bound on the mean absolute prediction error is derived. This paper proposes a global virtual node (GVN)-enhanced GNN framework that integrates edge-aware local message passing with system-wide information exchange. A single GVN establishes two-hop communication paths among all physical buses while preserving electrical branch characteristics. Simulation results on the IEEE 14- and 39-bus systems demonstrate that GVN augmentation substantially reduces prediction errors and the sensitivity of these errors to message-passing depth. For each voltage-state prediction target on both systems, the highest mean absolute error (MAE) among the evaluated GVN models is lower than the lowest baseline MAE. The five-layer GVN models, selected based on validation loss, reduce PQ-bus voltage-angle MAE by 30.08% and 70.19% relative to the seven- and nine-layer baselines, respectively. The selected GVN models also reduce the mean absolute mismatches in active and reactive power injection, indicating improved physical consistency with fewer message-passing layers.

## Summary (pipeline, original wording)

_No summary generated._
