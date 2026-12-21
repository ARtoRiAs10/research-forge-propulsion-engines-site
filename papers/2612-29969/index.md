# MuDS-SCA: Multiclass Decision Support for Satellite Conjunction Avoidance Using Explainability-Focused Machine Learning

- Paper: [2612.29969](https://arxiv.org/abs/2612.29969v1)
- Authors: Yeo Keyuan Sean, Shu Ting Goh, Sheral Crescent Tissera
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2642
- Topics: Engine Control & ML

## Abstract

With the continued deployment of mega-constellations, satellite operators are expected to receive significantly more Conjunction Data Messages. This has driven interest in machine learning models for predictive conjunction risk assessment to support advanced mitigation planning and provide time for conjunction screening. Existing ML approaches typically provide only probability of collision (Pc) predictions for decision making, without incorporating geometric features and tracking quality, potentially leading to unnecessary maneuvers. This paper presents a multiclass decision support framework for satellite conjunction avoidance (MuDS-SCA) that formulates conjunction risk assessment, jointly modeling 1) risk profile using Pc together with geometric features and 2) tracking quality profile. In addition, to address the rarity of critical conjunction events, the framework incorporates dataset augmentation, power-based class weighting, and priority-event replication to improve the identification of high-priority conjunctions. The proposed dual-head architecture improved classification performance across the evaluated models, with Light Gradient Boosting Machine and Explainable Boosting Machine achieving competitive external-test results. EBM achieved the highest Operational Classification Score of 0.691, representing a 14.2% improvement over the last-reported-risk prediction (LRP) baseline. Its C1 Recall also increased from 0.429 to 0.738, corresponding to a 72.0% relative improvement. Beyond classification performance, EBM offers intrinsic interpretability by linking individual predictions to physically meaningful conjunction features, enabling satellite operators to prioritize events according to their operational risk criteria. These findings highlight the significance and timeliness of explainable ML in advancing transparent, risk-informed conjunction sieving and prioritization.

## Summary (pipeline, original wording)

- **Problem:** With the continued deployment of mega-constellations, satellite operators are expected to receive significantly more Conjunction Data Messages.
- **Method:** This paper presents a multiclass decision support framework for satellite conjunction avoidance (MuDS-SCA) that formulates conjunction risk assessment, jointly modeling 1) risk profile using Pc together with geometric features and 2) tracking quality profile.
- **Key result:** This paper presents a multiclass decision support framework for satellite conjunction avoidance (MuDS-SCA) that formulates conjunction risk assessment, jointly modeling 1) risk profile using Pc together with geometric features and 2) tracking quality profile.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.29969v1
- **Key numbers:**
  - 0.691 reported value — EBM achieved the highest Operational Classification Score of 0.691, representing a 14.2% improvement over the last-reported-risk prediction (LRP) baseline. (source: https://arxiv.org/abs/2612.29969v1)
  - 14.2 reported value (%) — EBM achieved the highest Operational Classification Score of 0.691, representing a 14.2% improvement over the last-reported-risk prediction (LRP) baseline. (source: https://arxiv.org/abs/2612.29969v1)
  - 0.429 reported value — Its C1 Recall also increased from 0.429 to 0.738, corresponding to a 72.0% relative improvement. (source: https://arxiv.org/abs/2612.29969v1)
  - 0.738 reported value — Its C1 Recall also increased from 0.429 to 0.738, corresponding to a 72.0% relative improvement. (source: https://arxiv.org/abs/2612.29969v1)
  - 72.0 reported value (%) — Its C1 Recall also increased from 0.429 to 0.738, corresponding to a 72.0% relative improvement. (source: https://arxiv.org/abs/2612.29969v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: deploy, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Beyond classification performance, EBM offers intrinsic interpretability by linking individual predictions to physically meaningful conjunction features, enabling satellite operators to prioritize events according to the
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
