# Core and Virtual Natural Orbital Truncation of Dynamical Self-Energy in Self-Consistent GF2

- Paper: [2612.49683](https://arxiv.org/abs/2612.49683v1)
- Authors: Munkhorgil Wang, Antoine Marie, Dominika Zgid
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We investigate the accuracy and computational efficiency of orbital-space truncation in fully self-consistent second-order Green's function theory (GF2). We introduce a natural-orbital (NO) basis constructed from the correlated one-particle density matrix obtained in a single-shot $G_0W_0@HF$ calculation. Natural occupations are then used to identify orbitals that can be excluded from the dynamical self-energy, while retaining the complete orbital space in the static self-energy and Dyson equation throughout self-consistency. We examine frozen-core (FC), frozen-virtual (FV), and combined FC+FV approximations by calculating first ionization potentials for 17 closed-shell systems from the GW100 set. The results reveal distinct roles of core and virtual orbital truncation. Retaining 50\% of the virtual NOs reduces the computational time for dynamical self-energy evaluation by approximately 40\% per GF2 iteration, with a mean absolute ionization-potential error of 0.037 eV relative to full-space GF2. Combining FC and FV increases the fraction of excluded spatial orbitals to 42.8\% at a virtual occupation cutoff of $5\times10^{-4}$, while maintaining an ionization-potential error of 0.041 eV, below 1 kcal/mol. In contrast, core freezing alone provides comparatively modest computational savings and becomes the dominant source of error as the virtual space approaches completeness. Despite their coupling through self-consistency, the errors associated with FC and FV become nearly additive as the retained virtual space expands, although substantial error cancellation can occur in individual systems. These findings establish natural-occupation-based virtual truncation as an effective strategy for reducing the computational cost of self-consistent GF2 while preserving the accuracy of valence ionization potentials.

## Summary (pipeline, original wording)

_No summary generated._
