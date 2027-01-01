# Angles-Only Deep-Space Initial Orbit Determination: Branch-Point-Regularized Contour Integration

- Paper: [2612.49785](https://arxiv.org/abs/2612.49785v1)
- Authors: Sungmoon Choi, Simone Servadio, David D. Lee
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

This paper presents an initial-guess-free framework for angles-only deep-space navigation and initial orbit determination using contour integration with regularization near the branch point. The framework requires no prior knowledge of spacecraft position, velocity, distance, or attitude. The direct-distance contour-integral formulation recovers spacecraft-to-reference-body distances using the known ephemerides of three celestial bodies and body-frame line-of-sight measurements without requiring a pointwise initial guess. To mitigate numerical instability for roots near the branch point, a sine-based transformation is introduced to regularize the branch-point behavior and improve root-recovery robustness. Although trilateration produces mirror ambiguity during inertial-position reconstruction, a consistency test based on Wahba's problem and singular value decomposition substantially reduces the number of feasible position candidates but does not always yield a unique position. This remaining ambiguity may be associated with a small derivative magnitude of the underlying distance equation. When multiple inertial-position candidates remain, the attitude-based and position-based methods use multi-epoch measurements to distinguish among candidate position sequences. The Earth--Mars transfer analysis demonstrates the feasibility of the complete initial orbit determination framework and its robustness near the branch point. Two ill-conditioned geometries are also analyzed, demonstrating the applicability of the proposed method while revealing its sensitivity to local flatness and repeated roots.

## Summary (pipeline, original wording)

_No summary generated._
