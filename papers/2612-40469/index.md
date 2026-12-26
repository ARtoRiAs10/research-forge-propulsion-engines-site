# PALE: a monolithic phase-field ALE method for capillary breakup, steady flows and global linear stability

- Paper: [2612.40469](https://arxiv.org/abs/2612.40469v1)
- Authors: Alfonso Miguel Gañán-Calvo, José María López-Herrera, Miguel Ángel Herrada
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Capillary two-phase flows are computed either with interface-capturing methods, such as volume-of-fluid (VOF), or with interface-fitted arbitrary Lagrangian-Eulerian (ALE) methods, such as the Jacobian Analytical Method (JAM). Modern VOF methods conserve volume, keep spurious currents small and handle topology changes, but the explicit treatment of surface tension usually limits their time step. JAM is fully implicit and computes steady solutions and their linear stability directly, but its mapping becomes singular at pinch-off. We present PALE (phase-field ALE), a method that combines features of both. A conservative phase field carries the interface, and an elliptic mapping concentrates around it a structured mesh that stays regular through breakup. Capillary forces are added with a balanced continuum surface force. Flow, phase field and mesh form one Newton system, advanced implicitly with a step controlled by the local truncation error. PALE is compared with JAM and with the adaptive VOF code Basilisk. Static and oscillating drops show small spurious currents, and the viscous oscillation is reproduced within 1 percent in frequency and about 5 percent in damping rate. PALE follows the primary and the secondary pinch-off of a liquid bridge on one mesh, with pinch-off times within 1 percent of the references. In the bridge and in a pendant drop, the interface shapes match the references until the neck radius falls to about two interface thicknesses; the thinning speed departs from them earlier. For a globally unstable jet, PALE computes the steady state directly, and its leading eigenvalue agrees with that of JAM within 2 percent.

## Summary (pipeline, original wording)

_No summary generated._
