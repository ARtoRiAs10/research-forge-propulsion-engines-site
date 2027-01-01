# Discriminator-based inner-layer forcing model for wall turbulence

- Paper: [2612.49807](https://arxiv.org/abs/2612.49807v1)
- Authors: Ming Liu, Zhuchen Liu, Chisachi Kato, Yosuke Hasegawa
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

High-fidelity numerical simulations of wall-bounded turbulent flows are limited by the prohibitive computational cost of resolving fine-scale dynamics in the near-wall region. To overcome this limitation, we propose a novel discriminator-based inner-layer forcing model that accurately reproduces near-wall turbulence on coarse grids. A neural-network discriminator is first trained to distinguish instantaneous fluctuating velocity fields at a certain wall-parallel plane obtained from fine and coarse direct numerical simulations. The discriminator is used to construct a target fluctuation field, from which an artificial body forcing is determined and imposed in \textit{a posteriori} simulations on coarse grids. The model is applied to fully developed turbulent channel flows over $Re_b = 4600$--$40000$ ($Re_τ= 150$--$1000$). Although the forcing is applied only to the fluctuating velocity component at the single wall-parallel plane near each wall, it substantially improves the mean and fluctuating velocities throughout the channel. The optimal forcing location is found to be $y^+ = 20$, where the mean relative error in the skin-friction coefficient is reduced from 29.53\% to 7.19\% when averaged over cases with different Reynolds numbers and discrimination-region sizes. The model remains effective at higher Reynolds numbers, and a discriminator trained at low $Re_τ$ can also be transferred to high-$Re_τ$ flows. Furthermore, accurate predictions are successfully achieved even when utilizing a local discrimination region of $l_x^+\times l_z^+ = 300\times150$, opening up the possibility of developing a localized forcing model suitable for large-scale LES of wall-bounded flows.

## Summary (pipeline, original wording)

_No summary generated._
