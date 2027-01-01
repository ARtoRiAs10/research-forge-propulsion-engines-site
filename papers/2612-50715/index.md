# No Training Required: Multiple Time Stepping with Field-blind Universal MLIPs for ab initio Molecular Dynamics of Electrified Interfaces

- Paper: [2612.50715](https://arxiv.org/abs/2612.50715v1)
- Authors: Davide Tisi, Renata Sechi, Adem R. N. Aouichaoui, Klaus B. Møller, Heine A. Hansen, Arghya Bhowmik, Ivano E. Castelli
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Ab initio molecular dynamics (AIMD) simulations at constant electrode potential describe electrified solid-liquid interfaces from first principles; however, their computational demand limits trajectory lengths to tens of picoseconds. In this work, we accelerate AIMD simulations of charged interfaces with reversible multiple time stepping. The electrode charge in the AIMD simulations fluctuates around an average value following the fluctuation-dissipation theorem (FDT), and it is screened by the solvated jellium (SJ) method (FDT-SJM). A universal machine-learned interatomic potential (PET-MAD), used without any fine-tuning and unaware of the electrode charge and potential, provides the fast force evaluation at a 0.5 fs inner step. The FDT-SJM first-principles calculation is performed only every outer step $Δ$, it performs the slow force correction and the electrode potential, and the excess charge is propagated with the FDT equation. The Au(111)/water interface was studied at -0.84 and 0.76 V versus the standard hydrogen electrode (SHE) with AIMD; the MTS simulations with PET-MAD with the same setup, spacing the same range of potentials, with outer steps of 3 fs speed up the calculations up to 5x over AIMD. The PET-MAD mean charge and the water density, orientation and O--O pair correlation agree within the spread of independent runs, and the double-layer capacitance agrees with published AIMD literature for Au(111). We also derive an energy-balance diagnostic appropriate for constant-charge SJM forces with stochastic charge updates and use it, together with fixed-charge microcanonical tests, to define an acceptance criterion for $Δ$.

## Summary (pipeline, original wording)

_No summary generated._
