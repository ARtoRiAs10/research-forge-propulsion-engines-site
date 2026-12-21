# Operational Experience with Synchrophasor-Based Oscillation Monitoring at RTE France

- Paper: [2612.30017](https://arxiv.org/abs/2612.30017v1)
- Authors: Saugat Ghimire, Vaithianathan Mani Venkatasubramanian, Gilles Torresan, Stephane Hivart
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.2775
- Topics: Electric Propulsion

## Abstract

Oscillations in electrical quantities are inherent to power systems and arise from interactions among system components, and are defined by the system's electromechanical modes. Poorly damped oscillations can adversely affect power quality, equipment health, and the protection system. Since modal damping varies with operating conditions, continuous monitoring of system modes is essential for maintaining stability. Motivated by this, RTE, the French transmission system operator, has implemented an online Oscillation Monitoring System (OMS) based on synchrophasor measurements. The OMS detects and tracks low-damped modes in real time and issues alarms to operators, enabling timely corrective actions. In particular, RTE adjusts the tie-line power flow between France and Spain to enhance damping of the problematic east-central-west mode. This paper presents RTE's operational experience with the OMS, detailing its overall framework and the modal estimation algorithms it employs. Three representative cases of low-damped modes, including the 2025 pre-Iberian blackout oscillations, are analyzed to illustrate the system's performance. The paper also discusses practical challenges encountered in the online implementation of the OMS and outlines strategies adopted to overcome them.

## Summary (pipeline, original wording)

- **Problem:** In particular, RTE adjusts the tie-line power flow between France and Spain to enhance damping of the problematic east-central-west mode.
- **Method:** This paper presents RTE's operational experience with the OMS, detailing its overall framework and the modal estimation algorithms it employs.
- **Key result:** Three representative cases of low-damped modes, including the 2025 pre-Iberian blackout oscillations, are analyzed to illustrate the system's performance.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30017v1
- **Key numbers:**
  - 2025 reported value — Three representative cases of low-damped modes, including the 2025 pre-Iberian blackout oscillations, are analyzed to illustrate the system's performance. (source: https://arxiv.org/abs/2612.30017v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Oscillations in electrical quantities are inherent to power systems and arise from interactions among system components, and are defined by the system's electromechanical modes.; Motivated by this, RTE, the French transmission system operator, has implemented an online Oscillation Monitoring System (OMS) based on synchrophasor measurements.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
