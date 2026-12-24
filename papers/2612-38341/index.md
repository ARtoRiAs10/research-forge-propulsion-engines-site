# Bayesian MPC for Two-Qubit Bell-State Preparation under Decoherence and Exchange-Coupling Uncertainty

- Paper: [2612.38341](https://arxiv.org/abs/2612.38341v1)
- Authors: Thanana Nuchkrua, Sudchai Boonto, Xiaoqi Liu, Woraphrut Kornmaneesang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Preparing a two-qubit Bell state by a fixed deadline is hard when decoherence acts and the exchange coupling is known only through finite-shot data. We develop Bayesian model predictive control (BMPC) that learns the coupling while it prepares the state. Multinomial shot batches update a coupling posterior. Exact Lindblad propagation over each control interval then predicts how one bounded control sequence performs across the plausible couplings. A trace-distance sensitivity bound limits the regularized cost that a globally optimal Bayesian plan can lose. The comparison is with a globally optimal known-coupling plan at the same decision instant and state. Under local regularity assumptions, a second bound limits how far the sequence departs from a local known-coupling solution. This bound includes scenario compression and solver stationarity error. In simulations at a low and a high coupling mismatch, BMPC improves the mean terminal fidelity over nominal MPC at both. Comparisons with fixed-prior ensemble and certainty-equivalent MPC show that the gains come mainly from updating the posterior, not from averaging over scenarios. Robust non-learning designs gain more at the high mismatch but lose at the low one. Only the controllers that update their posterior beat nominal MPC at both.

## Summary (pipeline, original wording)

_No summary generated._
