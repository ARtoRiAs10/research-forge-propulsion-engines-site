# A Reconfigurable Adaptive-Threshold Analog Winner-Take-All Architecture for Generalized Potts Optimization

- Paper: [2612.45233](https://arxiv.org/abs/2612.45233v1)
- Authors: Zhi Huang, Tianchen Wang, Hui Wu, Michael Huang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Physical optimizers specialize hardware around an energy model, yet the dominant Ising substrates expose only binary spins. In a one-hot encoding, each categorical variable must be rebuilt from several spins and held together by penalty couplings. The machine must repair violations of the encoding while it searches. We propose a CMOS-compatible analog Potts dynamical system whose physical state is natively categorical. A reconfigurable array of winner-take-all (WTA) channels implements the categorical dynamics. Programmable switches set the number of competing channels in each node, and signed resistive couplers carry weighted interactions between nodes. We propose an adaptive threshold that regulates the total output of each node as its inputs change. In addition, a reinforcement path with programmable strength in each branch to suppress noise-induced oscillation between channels with nearly equal inputs. Transistor-level simulations demonstrate stable, adaptive winner selection. In behavioral simulations, we compared WTA Potts with categorical-native simulated annealing and competing Ising and Potts machines. With 1 microsecond of evolution, WTA Potts produced the most valid colorings across all benchmark graphs and averaged at least 43% fewer conflicts than the baselines. In protein side-chain packing, WTA Potts achieved the lowest optimality gap on 29 of 30 benchmark instances, reaching the global optimum on 14. Matching node widths to the available choices frees hardware channel requirements by 82.5% relative to fixed-width nodes. These results demonstrate a practical, resource-efficient approach to combinatorial optimization that makes categorical choice a native operation of the hardware.

## Summary (pipeline, original wording)

_No summary generated._
