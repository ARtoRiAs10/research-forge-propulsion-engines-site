# Critical cycle periods for work extraction from a Brownian gyrator under entropy constraints

- Paper: [2612.36089](https://arxiv.org/abs/2612.36089v1)
- Authors: Pengfei Zhao, Guanyun Xu
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2852
- Topics: Thermodynamic Cycles

## Abstract

The period required for a Brownian gyrator to deliver positive work has been estimated from infinitesimal thermodynamic cycles. Whether a finite cycle can operate at a shorter period has remained an open question. We resolve this question for an overdamped Brownian particle confined in a time-dependent harmonic trap and coupled simultaneously to two reservoirs at temperatures $T_1>T_2$. We allow the initial axis ratio and orientation of the covariance ellipse to vary between protocols and impose no upper bound on stiffness across protocols. For a Gaussian distribution of constant entropy, let $πd$ be the prescribed area of its covariance ellipse, $γ$ the drag coefficient, and $q=k_B(T_1-T_2)$. We prove the isoperimetric conjecture of Movilla Miangolarra et al. [Phys. Rev. E 104, 044101 (2021)] and establish that positive mean work is possible if and only if the period exceeds $P_{\rm f}=8πγd/q$. We further derive the sharp inequality $L^2/d\geq8π|F|+3\sqrt{2}F^2$, where $L$ is the thermodynamic length and $qF/2$ is the quasistatic work. The quadratic term determines the leading contribution to the supremum $W_*$ of the mean work per cycle near the threshold, $W_*/q\simπ(P/P_{\rm f}-1)^2/(3\sqrt{2})$ as $P\downarrow P_{\rm f}$. When the entropy can vary above a prescribed lower bound corresponding to an ellipse of area $πd$, the critical period decreases to $4πγd/q$. Prescribing only the initial entropy admits cycles that deliver positive work at arbitrarily short periods.

## Summary (pipeline, original wording)

- **Problem:** The period required for a Brownian gyrator to deliver positive work has been estimated from infinitesimal thermodynamic cycles.
- **Method:** Whether a finite cycle can operate at a shorter period has remained an open question.
- **Key result:** We resolve this question for an overdamped Brownian particle confined in a time-dependent harmonic trap and coupled simultaneously to two reservoirs at temperatures $T_1>T_2$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Whether a finite cycle can operate at a shorter period has remained an open question.
- **Datasets:** none
- **Equations (LaTeX):** $T_1>T_2$; $πd$; $the drag coefficient, and$
- **Source:** https://arxiv.org/abs/2612.36089v1
- **Key numbers:**
  - 104 reported value — E 104, 044101 (2021)] and establish that positive mean work is possible if and only if the period exceeds $P_{\rm f}=8πγd/q$. (source: https://arxiv.org/abs/2612.36089v1)
  - 044101 reported value — E 104, 044101 (2021)] and establish that positive mean work is possible if and only if the period exceeds $P_{\rm f}=8πγd/q$. (source: https://arxiv.org/abs/2612.36089v1)
  - 2021 reported value — E 104, 044101 (2021)] and establish that positive mean work is possible if and only if the period exceeds $P_{\rm f}=8πγd/q$. (source: https://arxiv.org/abs/2612.36089v1)

## Buildability

- Method family: cycle_calculator
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (cycle_calculator)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (cycle_calculator); +1: practical cues: efficient
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We resolve this question for an overdamped Brownian particle confined in a time-dependent harmonic trap and coupled simultaneously to two reservoirs at temperatures $T_1>T_2$.; We allow the initial axis ratio and orientation of the covariance ellipse to vary between protocols and impose no upper bound on stiffness across protocols.; We prove the isoperimetric conjecture of Movilla Miangolarra et al.; We further derive the sharp inequality $L^2/d\geq8π|F|+3\sqrt{2}F^2$, where $L$ is the thermodynamic length and $qF/2$ is the quasistatic work.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template cycle_calculator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
