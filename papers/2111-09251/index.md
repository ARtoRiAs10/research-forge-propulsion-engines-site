# A fast solver for the pseudo-two-dimensional model of lithium-ion batteries

- Paper: [2111.09251](https://arxiv.org/abs/2111.09251v1)
- Authors: Rachel Han, Colin Macdonald, Brian Wetton
- Published: 2021-11-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.0650
- Topics: Electric Propulsion

## Abstract

The pseudo-two-dimensional (P2D) model is a complex mathematical model that can capture the electrochemical processes in Li-ion batteries. However, the model also brings a heavy computational burden. Many simplifications to the model have been introduced in the literature to reduce the complexity. We present a method for fast computation of the P2D model which can be used when simplifications are not accurate enough. By rearranging the calculations, we reduce the complexity of the linear algebra problem. We also employ automatic differentiation, using an open source package JAX for robustness, while also allowing easy implementation of changes to coefficient expressions. The method alleviates the computational bottleneck in P2D models without compromising accuracy.

## Summary (pipeline, original wording)

- **Problem:** However, the model also brings a heavy computational burden.
- **Method:** We present a method for fast computation of the P2D model which can be used when simplifications are not accurate enough.
- **Key result:** The pseudo-two-dimensional (P2D) model is a complex mathematical model that can capture the electrochemical processes in Li-ion batteries.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.702
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the model also brings a heavy computational burden.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2111.09251v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a method for fast computation of the P2D model which can be used when simplifications are not accurate enough.; By rearranging the calculations, we reduce the complexity of the linear algebra problem.; We also employ automatic differentiation, using an open source package JAX for robustness, while also allowing easy implementation of changes to coefficient expressions.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
