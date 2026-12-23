# Interleaved Dynamic Games: Symmetric Feedback Policies for Asynchronous Multi-Agent Sequential Decision-Making

- Paper: [2612.36368](https://arxiv.org/abs/2612.36368v1)
- Authors: Namwook Lee, Jingqi Li, Jason J. Choi, Claire J. Tomlin
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Feedback Nash and Stackelberg equilibria are two classical models of noncooperative dynamic games, but both assume synchronous action updates, and the Stackelberg model further imposes an asymmetric feedback structure in which the follower must observe the leader's current action. In this work, we propose the Interleaved Dynamic Game, in which agents update their actions one at a time, hold them between updates, and observe the intermediate (interleaved) state after each update. The model retains the sequential decision structure of Stackelberg games, yet its feedback structure is symmetric: all agents use policies of the same form, each depending only on actions already reflected in the measured state. With a known model and exact state measurements, these policies can be implemented from state observations alone. We develop a delayed dynamic programming solution for the feedback equilibrium in linear-quadratic (LQ) games, where each sub-step reduces to a single-agent minimization, and extend it to nonlinear games through iterative LQ approximations. We compare the proposed equilibrium with feedback Nash and Stackelberg solutions in an LQ lane-merge game and evaluate its robustness to decision-time mismatch in a nonlinear pursuit--evasion game, where it achieves lower exploitability than the Stackelberg baseline for most phase offsets.

## Summary (pipeline, original wording)

_No summary generated._
