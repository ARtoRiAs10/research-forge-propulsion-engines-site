# Privacy-Preserving Control of Vehicle Platoon Target State Using Encryption and Information Separation

- Paper: [2612.49596](https://arxiv.org/abs/2612.49596v1)
- Authors: Takeshi Hyodo, Kenji Sawada, Yohei Watanabe, Mitsugu Iwamoto
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2977
- Topics: Engine Control & ML

## Abstract

In vehicle platoon control, cybersecurity measures are becoming increasingly important. In an intelligent transportation system (ITS) based on vehicle-to-everything (V2X) communication, an attacker may estimate vehicle states by eavesdropping on communication between the infrastructure and the platoon or on vehicle-to-vehicle (V2V) communication within the platoon. The estimated information may then facilitate data-spoofing attacks. This study proposes a countermeasure combining encryption with information separation. Encryption is applied to the relatively infrequent communication between the infrastructure and the platoon. For the more frequent V2V communication, where continuous encryption is difficult to implement, the proposed platoon control algorithm uses state decomposition to separate externally shared information from internally processed information. We prove that the resulting closed-loop system is exponentially stable and that the target inter-vehicle distance, designated as private information, is undetectable by an attacker eavesdropping on the V2V communication of any single vehicle. Numerical experiments show that the platoon velocity and inter-vehicle distances converge to their target values, even after the target values are changed, while the private state remains protected. The proposed method therefore achieves both stable platoon formation and privacy preservation without encrypting the more frequent V2V communication.

## Summary (pipeline, original wording)

- **Problem:** In vehicle platoon control, cybersecurity measures are becoming increasingly important.
- **Method:** In an intelligent transportation system (ITS) based on vehicle-to-everything (V2X) communication, an attacker may estimate vehicle states by eavesdropping on communication between the infrastructure and the platoon or on vehicle-to-vehicle (V2V) communication within the platoon.
- **Key result:** In an intelligent transportation system (ITS) based on vehicle-to-everything (V2X) communication, an attacker may estimate vehicle states by eavesdropping on communication between the infrastructure and the platoon or on vehicle-to-vehicle (V2V) communication within the platoon.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Numerical experiments show that the platoon velocity and inter-vehicle distances converge to their target values, even after the target values are changed, while the private state remains protected.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49596v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In an intelligent transportation system (ITS) based on vehicle-to-everything (V2X) communication, an attacker may estimate vehicle states by eavesdropping on communication between the infrastructure and the platoon or on; The estimated information may then facilitate data-spoofing attacks.; We prove that the resulting closed-loop system is exponentially stable and that the target inter-vehicle distance, designated as private information, is undetectable by an attacker eavesdropping on the V2V communication 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
