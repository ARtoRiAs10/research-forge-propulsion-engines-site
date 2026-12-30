# High-Resolution Estimation of Optical Spectra from Short-Time RT-TDDFT Data Using SVD-ESPRIT

- Paper: [2612.46742](https://arxiv.org/abs/2612.46742v1)
- Authors: Yasunari Zempo, Satoru S. Kano
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In real-time time-dependent density functional theory (RT-TDDFT), the resolution of optical spectra obtained by the Fourier transform (FT) is limited by the finite propagation time. We apply ESPRIT, which exploits the rotational invariance of the signal subspace obtained by singular value decomposition (SVD), to short-time dipole responses. The excitation energies and damping rates are obtained from the one-step time shift of the subspace by total least squares, and the amplitudes by least-squares fitting. Since the lines are well separated, each can be given the width of its own damping rate. The retained rank must be chosen appropriately: if too small, lines disappear or merge; if too large, noise is taken up as spurious lines. The rank needed depends on the energy range of interest, and the choice is checked by the reproduction of the original dipole moment, which is limited by the data length. ESPRIT and the FT are applied to the same data. For ethylene and the acenes from benzene to tetracene, ESPRIT with 5000 steps reproduced the lowest bright lines of a 20000-step FT reference within 0.01 eV. In the $y$ component of ethylene, two lines 0.62 eV apart were separated by ESPRIT (rank 256) with 4000 and 5000 steps, whereas the FT required 6000. The resolution has a lower limit set by noise, which hardly depends on the rank. When two lines with a known spacing were added to the actual response, ESPRIT with 5000 steps separated lines 0.11 eV apart, which is close to this limit, whereas the FT required 0.68 eV. With 1000 steps, the lowest bright line was found within 0.09 eV, but not reliably at all ranks, and close lines were not separated.

## Summary (pipeline, original wording)

_No summary generated._
