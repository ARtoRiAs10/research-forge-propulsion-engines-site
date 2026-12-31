# Analytic Gradients for Noncollinear Tensor TDA

- Paper: [2612.47673](https://arxiv.org/abs/2612.47673v1)
- Authors: Yu Jing, Yue Yu, Tai Wang, Yunlong Xiao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Open-shell TDDFT is widely used to study the excited states and photochemistry of open-shell molecules, yet both its spin-conserving and spin-flip variants suffer from spin contamination. We recently proposed the noncollinear tensor Tamm-Dancoff approximation (NT-TDA), which uses a tensor kernel and differs from conventional spin adaptation: rather than adapting the excited states, it imposes spin-consistency conditions directly on the TDA A matrix, so that its eigenstates are automatically spin-pure without explicit spin adaptation. Unlike conventional open-shell TDDFT approaches that employ spin-conserving and spin-flip kernels, the present work uses a single noncollinear tensor kernel combined with the Z-vector method to derive a unified set of analytic-gradient equations for an arbitrary reference spin S and the target spins S-1, S, and S+1, as allowed by spin coupling. The formulation applies to arbitrary exchange-correlation functionals, including LDA, GGA, meta-GGA, and hybrids, regardless of their specific forms. We validate the implementation by comparing analytic and finite-difference numerical gradients. We then use the analytic gradients to optimize the ground- and excited-state geometries of several molecules, including states with substantial double-excitation character relative to the closed-shell ground state, as well as states of different spin in odd-electron systems. Next, we use NT-TDA analytic gradients to locate minimum-energy conical intersections between states of the same spin, and show that the potential energy surfaces near the crossing have the correct topology, indicating the method's potential for nonadiabatic molecular dynamics simulations. Finally, we use analytic gradients to locate minimum-energy crossing points between surfaces of different spin multiplicities, which should facilitate theoretical studies of intersystem crossing and its rates.

## Summary (pipeline, original wording)

_No summary generated._
