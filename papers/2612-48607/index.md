# Parallel, information-efficient characterization of qubit coherence, frequency offset and gate error with calibrated uncertainties and drift detection

- Paper: [2612.48607](https://arxiv.org/abs/2612.48607v1)
- Authors: Kanishka Singh
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quantum computer performance is strongly dependent on the properties of individual qubits. Providers typically publish calibration data describing such properties at a set point in time, but qubits have been observed to drift over minutes or hours, meaning published values may no longer reflect the device's current state. Quantifying and verifying these changes is important for characterization and for experiments that rely on a stable noise model, but many characterization methods remain resource intensive. We introduce Quantum Canary, an open-source framework that uses 74 circuits and 8,640 shots per qubit to estimate $T_1$, $T_2$, $T_2^*$, frequency offset $Δω$, and single-qubit gate error $\varepsilon$. It reports an uncertainty for each estimate and a health status per qubit, while executing in one job on an IBM QPU. In simulations with realistic noise, its $2σ$ intervals contained the true values for 91.6-97.8% of qubits across nearly all tested parameters. Canary matched or outperformed IBM's Qiskit Experiments (QE) for seven of eight parameter-platform comparisons, with QE as configured in IBM's tutorial and QE's documentation using 92,000 shots per qubit. Across all 154 operational qubits of an IBM Heron r2 processor, Canary's $T_1$ agreed with QE's estimate once QE's decay floor was fixed, and on average Canary's $T_2$ and $Δω$ estimates agreed with QE's. However, Canary's and fixed-floor QE's $\varepsilon$ differed by 10-14%. With its default randomized benchmarking analysis, QE's estimated gate error was 3.9 times IBM's calibrated value; with the decay floor fixed it was 1.1 times, and Canary's estimate was 0.96 times. Canary used 15 s of QPU time compared with QE's 63 s. On IonQ Forte-1, Canary's median gate-error estimate was consistent with IonQ's published value, and per-ion estimates revealed a fourfold difference between ions.

## Summary (pipeline, original wording)

_No summary generated._
