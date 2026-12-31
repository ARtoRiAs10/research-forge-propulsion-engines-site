# Existence and Computation of Optimal Packet Action Probability Policies for Multihop Networks

- Paper: [2612.47536](https://arxiv.org/abs/2612.47536v1)
- Authors: Brandon Van Over, Edwin K. P. Chong, Ali Pezeshki
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study a packet scheduling problem for multihop wireless networks with unreliable links, where we impose the condition that packets have an environment state and flow-dependent time-till-deadline by which they need to reach their destination before being dropped from the network. The problem is formulated as a constrained Markov decision process that maximizes the long-run weighted average reward from delivered packets subject to average energy constraints at each node. We generalize an earlier model by letting the link success probabilities, the available transmission-energy levels, the delivery rewards, the time-till-deadline of each arriving packet, and the arrival distributions be functions of a finite-state Markov chain with a single positive recurrent class. We first show that an optimal stationary randomized policy exists whenever a feasible policy exists. Rather than working with the Lagrangian as in previous work, we use a rate-matching argument: For each stationary randomized policy, there exists a decentralized policy, choosing each packet's action using only the packet's remaining time-till-deadline, its location, and the current environment state, that matches the long-run average rate of every action in every environment state, obtains the same objective function value, and is feasible whenever the original policy is, so an optimal decentralized policy exists. Finally, we derive a linear program whose solution yields this policy.

## Summary (pipeline, original wording)

_No summary generated._
