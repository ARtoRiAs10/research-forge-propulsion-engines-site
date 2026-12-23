# Explicit Long-Range Electrostatics in GRACE via Learned Born Effective Charges

- Paper: [2612.36891](https://arxiv.org/abs/2612.36891v1)
- Authors: Angela Rittsteuer, Anton Bochkarev, Tobias Hilpert, Bernhard Schmiedmayer, Ralf Drautz, Georg Kresse
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurately capturing long-range electrostatic interactions remains a persistent challenge for machine-learned interatomic potentials (MLIPs). We address this by augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit long-range electrostatic contribution motivated by the connection between Born effective charges, dielectric screening, and the dipolar response of polar materials. The model represents the polarization through learned atom-centered contributions, from which Born effective charges are obtained by automatic differentiation and used as explicit training targets. The same learned quantities enter a reciprocal-space Ewald expression for the long-range energy. We evaluate the approach for solid and liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$. The explicit long-range model shows improved transferability to supercells substantially larger than those used for training, while short-range models exhibit a stronger degradation in accuracy. Including ab initio Born effective charges in the training data yields substantially more accurate Born effective charges than training the same long-range model on energies and forces alone. Finally, phonon calculations show that the increased effective range of a 2-layer GRACE model is insufficient to reproduce the nonanalytic longitudinal-optical and transverse-optical (LO-TO) splitting characteristic of polar materials near the Brillouin-zone center, whereas the explicit long-range model recovers this behavior. Phonons in polar materials, therefore, form an excellent test for long-range force fields.

## Summary (pipeline, original wording)

_No summary generated._
