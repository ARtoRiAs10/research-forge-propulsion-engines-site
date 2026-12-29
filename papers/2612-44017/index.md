# Whole-Body Safety in Multiagent Manipulation via Reciprocal Barrier Allocation and Graph Neural Networks

- Paper: [2612.44017](https://arxiv.org/abs/2612.44017v1)
- Authors: Phuc Truong Hung Nguyen, Minh Duc Pham, Phuc Truong Loc Nguyen, Truong Thanh Hung Nguyen, Hoang-Loc Cao, Khang Vo Thanh Nguyen, Truong Thinh Nguyen, Long Tran-Thanh, Hung Cao
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multiple robotic manipulators, each treated as an agent, operating in a confined and non-convex workspace typically face the following coupled safety problem: Maintaining separation depends on how neighboring agents move, while whole-body containment depends on the full geometry of each arm. Centralized coordination can handle these interactions but requires global information and shared computation, whereas our method avoids a central arbiter and online negotiation. In particular, we propose a distributed safety framework that uses reciprocal barrier allocation to assign complementary shares of each pairwise separation constraint to participating agents. Each agent enforces its share using locally available relative kinematics, while a physics-structured relational Graph Neural Network (GNN) captures interagent dynamics and provides a disturbance prior for robust safety filtering. We further introduce a differentiable whole-body containment metric that characterizes articulated-link geometry without requiring conservative bounds or computationally expensive distance-field queries over sampled workspace points. We use an online leakage-regularized correction and momentum observer to bound the remaining estimation error, which is incorporated into a high-order Control Barrier Function (CBF) quadratic program to enforce both inter-agent separation and whole-body containment. We prove forward invariance of the containment and pairwise separation sets under bilateral compliance and establish boundedness of the online estimator. Experiments with up to four manipulators demonstrate collision-free and contained operation across multiple disturbance conditions, including a cyclic hand-off scenario or when there is a non-complying agent.

## Summary (pipeline, original wording)

_No summary generated._
