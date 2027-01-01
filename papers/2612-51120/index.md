# Optimal Task Assignment and Robust Tube-Based Formation Control for Multi-Agent Spacecraft Proximity Operations & Docking

- Paper: [2612.51120](https://arxiv.org/abs/2612.51120v1)
- Authors: Michael Wozniak, Smriti Nandan Paul
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Formations of cooperating chaser spacecraft can support debris removal and on-orbit servicing, but using them requires deciding which chasers dock while the others hold formation. This paper compares three rules for selecting two docking chasers from a formation of eight. The first selects the two closest chasers. The second ranks chasers by a single-agent calculus of variations (COV) cost. The third scores pairs with a joint COV cost that includes docking ports and a collision penalty. A linearized Kalman filter estimates the relative states before assignment, and the closed-loop simulations start from the estimated state. One tube-based robust model predictive controller (TRMPC) guides the docking pair, and a second returns each remaining chaser to its station. Over 100 simulated formations, the closest-agent, single-agent, and joint rules dock in 81, 87, and 83 cases. The first two rules select different pairs in 30 formations. In the 14 of these where both pairs dock, single-agent COV lowers control effort by 11% and tracking cost by 17% at the median. When a minimum separation of 2 m between all chasers is also required, the three rules succeed in 42, 42, and 36 cases, and the fleet separation fell below 2 m in 131 of the 251 docked runs. The COV cost is therefore a useful criterion for assigning docking roles, and fleet-wide separation requires better prediction of neighboring spacecraft.

## Summary (pipeline, original wording)

_No summary generated._
