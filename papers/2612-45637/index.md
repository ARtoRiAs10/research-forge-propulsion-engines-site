# TransLoopMPC: Model Predictive Control of Internal Computational Dynamics in Looped Transformers

- Paper: [2612.45637](https://arxiv.org/abs/2612.45637v1)
- Authors: Athanasios Zeris
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Language models based on Transformers form predictions from internal representations that are refined through successive computational operations. Looped Transformers make this refinement explicit by reusing the same layers before selecting an output token. We investigate whether model predictive control (MPC) can guide this process during inference without retraining the language model. TransLoopMPC measures intermediate output distributions and changes in hidden representations, and uses an identified dynamical model to predict the effects of adjusting the attention and feed-forward residual gains. At each recurrent boundary, a constrained optimizer selects a sequence of gain adjustments, applies the first adjustment and repeats the calculation using new measurements. Experiments on the pretrained Ouro language model show that bounded variations in the gains influence subsequent computation and that the predictor captures part of this response. The controller adapts its decisions as computation progresses. Answer accuracy improves slightly over nominal inference in the evaluated samples, but a clear advantage over simpler control strategies is not established. Improvements in correct-answer probability on internal questions do not carry over to the external evaluation. The study establishes a framework for constrained predictive feedback within a pretrained looped Transformer and highlights the importance of predicting how control actions affect answer correctness.

## Summary (pipeline, original wording)

_No summary generated._
