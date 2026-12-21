# Quantum Brayton cycle with coupled systems as working substance

- Paper: [1209.1684](https://arxiv.org/abs/1209.1684v2)
- Authors: X. L. Huang, L. C. Wang, X. X. Yi
- Published: 2012-09-08 · Venue: Physical Review E 87, 012144 (2013)
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.0309
- Topics: Thermodynamic Cycles, ICE & Hybrid Powertrains

## Abstract

We explore the quantum version of Brayton cycle with a composite system as the working substance. The actual Brayton cycle consists of two adiabatic and two isobaric processes. Two pressures can be defined in our isobaric process, one corresponds to the external magnetic field (characterized by $F_x$) exerted on the system, while the other corresponds to the coupling constant between the subsystems (characterized by $F_y$). As a consequence, we can define two types of quantum Brayton cycle for the composite system. We find that the subsystem experiences a quantum Brayton cycle in one quantum Brayton cycle (characterized by $F_x$), whereas the subsystem's cycle is of quantum Otto in another Brayton cycle (characterized by $F_y$). The efficiency for the composite system equals to that for the subsystem in both cases, but the work done by the total system are usually larger than the sum of work done by the two subsystems. The other interesting finding is that for the cycle characterized by $F_y$, the subsystem can be a refrigerator while the total system is a heat engine. The result in the paper can be generalized to a quantum Brayton cycle with a general coupled system as the working substance.

## Summary (pipeline, original wording)

- **Problem:** We explore the quantum version of Brayton cycle with a composite system as the working substance.
- **Method:** The actual Brayton cycle consists of two adiabatic and two isobaric processes.
- **Key result:** The result in the paper can be generalized to a quantum Brayton cycle with a general coupled system as the working substance.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $F_x$; $F_y$; $F_x$
- **Source:** https://arxiv.org/abs/1209.1684v2

## Buildability

- Method family: cycle_calculator
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (cycle_calculator); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (cycle_calculator)
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: We explore the quantum version of Brayton cycle with a composite system as the working substance.; Two pressures can be defined in our isobaric process, one corresponds to the external magnetic field (characterized by $F_x$) exerted on the system, while the other corresponds to the coupling constant between the subsys; As a consequence, we can define two types of quantum Brayton cycle for the composite system.; We find that the subsystem experiences a quantum Brayton cycle in one quantum Brayton cycle (characterized by $F_x$), whereas the subsystem's cycle is of quantum Otto in another Brayton cycle (characterized by $F_y$).; The efficiency for the composite system equals to that for the subsystem in both cases, but the work done by the total system are usually larger than the sum of work done by the two subsystems.; The other interesting finding is that for the cycle characterized by $F_y$, the subsystem can be a refrigerator while the total system is a heat engine.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template cycle_calculator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
