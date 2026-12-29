# Trustworthy Task Offloading Under Partial Observability via Task-Conditioned Service-Suitability Feedback

- Paper: [2612.44100](https://arxiv.org/abs/2612.44100v1)
- Authors: Peng Zhang, Minghui Min, Shiyin Li, Xianbin Wang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In reliability-sensitive yet dynamic mobile edge computing (MEC), terminals must make trustworthy offloading decisions without complete observation of edge-server service conditions and actions of other terminals. Existing trust-aware methods often rely on directly available or task-agnostic trust scores and rarely distinguish a delayed service assessment from the evidential support behind it. We propose task-conditioned service-suitability feedback (TCSF), a pre-decision cloud-toterminal interface that converts the current task profile and frozen eligible service evidence into server-specific suitability scores and support confidence values. TCSF maintains consistent task-conditioned semantics between pre-decision guidance and post-execution evaluation, while confidence reflects task mapping, evidence sufficiency, and freshness. We formulate multiterminal offloading under shared MEC contention as a decentralized partially observable Markov decision process and develop confidence-aware TCSF-prior-guided multi-agent proximal policy optimization (CTP-MAPPO). Its recurrent autoregressive actor performs gate-server-ratio control using TCSF observations and a bounded adjustment of the executable server distribution, while a confidence-qualified auxiliary prior regularizes server selection during training. Multi-seed experiments show that task conditioning increases mean cross-server Spearman correlation by 108.0% over global scoring and counterfactual credit reduces final aggregate cost by 63.7% versus the no-counterfactual ablation. External trust-aware comparisons reveal distinct service-cost operating points rather than universal superiority.

## Summary (pipeline, original wording)

_No summary generated._
