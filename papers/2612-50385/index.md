# ResCert: Dual-Seam Auditing of Specification Gaming in Lean 4 Proof-Carrying Code

- Paper: [2612.50385](https://arxiv.org/abs/2612.50385v1)
- Authors: Yifeng Qin
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Automated coding agents increasingly pair generated programs with formal Lean specifications and machine-checked proofs so that kernel verifiers block fabricated proofs and unauthorized axioms. When an untrusted agent co-generates both the program and its theorem without a human reference specification, kernel verification checks internal agreement without testing whether the theorem captures the intended task. A buggy submission still passes when it excludes valid boundary inputs from its precondition, hollows its postcondition into an under-constrained relation, or mirrors its own implementation inside the postcondition. We present ResCert, a ground-truth-free dual-seam auditor that pairs candidate Python boundary execution at the input seam with counterfactual producer perturbation and definitional-equality analysis in Lean at the output seam. On real coding-agent submissions admitted by SafeVerify, ResCert's Independence-Sound mode catches 20/21 gamed specifications with 0/12 false rejections, and Full ResCert catches every gamed specification by adding reflexive graph and helper-clone checks. Across our controlled diagnostic matrix and blind confirmatory holdout, Full ResCert outperforms SafeVerify by doubling decision accuracy from 42.9% to 85.7% up to our proven observation-indistinguishability bound. We also audit the CLEVER benchmark with zero-sorry proofs and certify 13 defective human reference specifications.

## Summary (pipeline, original wording)

_No summary generated._
