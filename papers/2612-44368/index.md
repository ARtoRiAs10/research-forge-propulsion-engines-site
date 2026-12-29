# Doubles Connected Moments: Linearized Coupled-Cluster Doubles Limit and Stable Krylov Evaluation

- Paper: [2612.44368](https://arxiv.org/abs/2612.44368v1)
- Authors: Tianzong Mao, Wenjie Dou
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The doubles connected-moments (DCM) expansion provides a tractable route to molecular correlation energies, yet its high-order limit has been masked by numerical instabilities. Here, we first show that the DCM Hankel equations are algebraically equivalent to the linearized coupled-cluster doubles (LCCD) equations projected onto a Krylov subspace, so the DCM sequence recovers the fixed-reference LCCD energy once the subspace closes. We then show that evaluating this sequence with raw power moments suffers from severe Hankel ill-conditioning, causing high-order convergence to stall, and that this instability is largely reduced by switching to Chebyshev moments. Next, a fully reorthogonalized Lanczos formulation implicitly matches all DCM moments while avoiding the Hankel matrix, eliminating the remaining moment ill-conditioning; combining it with diagonal preconditioning strongly accelerates convergence toward LCCD. Numerical tests across 55 closed- and open-shell species confirm that stable DCM sequences consistently converge to the fixed-reference LCCD energy, with converged LCCD giving smaller overall errors than finite-order DCM on the same orbitals and orbital-denominator preconditioning halving the median Lanczos operator count for closed-shell systems.

## Summary (pipeline, original wording)

_No summary generated._
