# Finite-Time Distributed Circumnavigation with Bearing-Based Control under Limited Target Information

- Paper: [2612.30055](https://arxiv.org/abs/2612.30055v1)
- Authors: Kushal P. Singh, Twinkle Tripathy
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2701
- Topics: Engine Control & ML

## Abstract

In this paper, we study the circumnavigation of a stationary target by a heterogeneous group of $n$ unicycle agents that move at constant, possibly different, linear speeds and are steered only through their angular speeds. Only some agents, the leaders, can measure the range and bearing of the target; the followers can measure only the bearing and relative heading of one neighbour and receive a one-bit flag from it. We propose a continuous range-and-bearing guidance law for the leaders so that they reach the desired circle in finite time, remain outside a prescribed safety disc around the target, and have explicitly bounded angular speed. Convergence holds from all initial conditions outside a closed set of zero measure. For the followers, we show that the target location can be reconstructed exactly from the bearings of a settled neighbour collected over an arbitrarily short window, without range measurements or a common reference frame. Together, these results yield a sequential scheme in which every agent, and hence the group, settles in finite time, with an explicit bound on the settling time. Simulation studies illustrate the results.

## Summary (pipeline, original wording)

- **Problem:** In this paper, we study the circumnavigation of a stationary target by a heterogeneous group of $n$ unicycle agents that move at constant, possibly different, linear speeds and are steered only through their angular speeds.
- **Method:** In this paper, we study the circumnavigation of a stationary target by a heterogeneous group of $n$ unicycle agents that move at constant, possibly different, linear speeds and are steered only through their angular speeds.
- **Key result:** Simulation studies illustrate the results.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** We propose a continuous range-and-bearing guidance law for the leaders so that they reach the desired circle in finite time, remain outside a prescribed safety disc around the target, and have explicitly bounded angular speed.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30055v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this paper, we study the circumnavigation of a stationary target by a heterogeneous group of $n$ unicycle agents that move at constant, possibly different, linear speeds and are steered only through their angular spee; We propose a continuous range-and-bearing guidance law for the leaders so that they reach the desired circle in finite time, remain outside a prescribed safety disc around the target, and have explicitly bounded angular ; For the followers, we show that the target location can be reconstructed exactly from the bearings of a settled neighbour collected over an arbitrarily short window, without range measurements or a common reference frame
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
