# Distributed Pursuit for Encirclement and Capture via Robust Control Barrier Functions

- Paper: [2612.49520](https://arxiv.org/abs/2612.49520v1)
- Authors: Dinesh Patra, Deepak G, Ashish R. Hota
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider a pursuit-evasion scenario in which a team of pursuers must capture an evader with an unknown strategy while keeping it inside the convex hull of their positions and avoiding collisions with one another and with static obstacles. Existing encirclement strategies rely on kinematic or linear models, are mostly limited to the plane, and do not account for collision and obstacle avoidance. In this paper, we show that signed areas in two dimensions and signed volumes in three dimensions are necessary and sufficient certificates of encirclement and encode them as robust CBF constraints for pursuers with general control-affine dynamics. These constraints are affine in the pursuers' inputs and account for the worst-case evader input. Furthermore, we enforce these constraints, together with input, collision, and obstacle avoidance constraints, through a distributed safety filter that minimally modifies a nominal controller that is designed to provide capture guarantees. Numerical case studies with a single-integrator evader and either single-integrator pursuers in two and three dimensions or planar unicycle pursuers illustrate the effectiveness of the proposed framework. A software-in-the-loop case study with quadrotors in Gazebo further validates the controller in a high-fidelity simulation.

## Summary (pipeline, original wording)

_No summary generated._
