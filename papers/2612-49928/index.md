# Graph Neural Modeling for a Class of Networked Lorenz Attractors with Multi-Regime Dynamics

- Paper: [2612.49928](https://arxiv.org/abs/2612.49928v1)
- Authors: Sayak Mukherjee
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Interaction between chaotic attractors in a networked dynamic system (NDS) remains an intriguing problem in complex networks. Dynamical coupling between such attractors can give rise to emergent complex behaviors. This work considers a class of networked chaotic attractors with individual node-level Lorenz attractors coupled through a cross-state interaction over a random graph, and first analyzes the interconnected chaotic properties based on trajectory data. We first show that the coupled network exhibits two dynamical regimes - a strongly chaotic initial transient, followed by a much less chaotic, intermittent regime near a coupling-displaced equilibrium. We subsequently formalize the coupled Lorenz attractor learning problem as approximated by a residual GNN operator with different message passing architectures. We consider a set of dynamical properties such as valid prediction time and Lyapunov exponent of the learned map, and phase-space distribution-based statistics computed separately in each regime. We consider a detailed analysis with Erdos-Renyi graph, and subsequently extend the analysis to Watts-Strogatz and Barabasi-Albert based interaction topologies. Across different graph-based message passing architectures and interaction topologies, we find that all learned operators produce bounded autoregressive rollouts over the evaluated prediction horizon, and reproduce the coupling-induced geometry of the attractor. The graph transformer is the most accurate in short-term prediction, in the rate of error growth, and in the state statistics of the chaotic transient on all three graphs, whereas the fidelity of the post-transient statistics, which the models reach only by extrapolating beyond the training data, depends on both the architecture and the interaction topology.

## Summary (pipeline, original wording)

_No summary generated._
