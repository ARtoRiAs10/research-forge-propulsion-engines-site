# Hybrid Riemannian Gradient Tracking for Decentralized Geodesically Convex Optimization

- Paper: [2612.38385](https://arxiv.org/abs/2612.38385v1)
- Authors: Emre Sahinoglu, Zhanyuan Cai, Shahin Shahrampour
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3176
- Topics: ICE & Hybrid Powertrains

## Abstract

We study deterministic decentralized optimization of a smooth geodesically convex aggregate objective over a general class of isometrically embedded Riemannian manifolds under local geometric regularity. The central challenge is that exact decentralized methods rely heavily on linear operations at both the algorithmic and analytical levels, whereas manifolds do not admit a common global linear structure. We introduce Hybrid Riemannian Gradient Tracking (H-RGT), which stores and communicates first-order tracking variables in the ambient Euclidean space while preserving intrinsic consensus and manifold-valued decision updates. This architecture avoids vector transport in the tracking recursion, ambient averaging and nearest-point projection of the primal variables, and any requirement that the local objectives admit ambient extensions. In the analysis, we use ambient smoothness and develop a unified objective--network Lyapunov framework that does not rely on a tractable centralized trajectory. With fixed step sizes, H-RGT converges linearly to exact optimality and consensus under aggregate strong geodesic convexity and achieves an $\mathcal{O}(1/t)$ bound on the last-iterate objective gap of each agent under aggregate geodesic convexity. In both regimes, geodesic convexity is required only of the aggregate objective, while individual local objectives may be geodesically nonconvex.

## Summary (pipeline, original wording)

- **Problem:** We study deterministic decentralized optimization of a smooth geodesically convex aggregate objective over a general class of isometrically embedded Riemannian manifolds under local geometric regularity.
- **Method:** We introduce Hybrid Riemannian Gradient Tracking (H-RGT), which stores and communicates first-order tracking variables in the ambient Euclidean space while preserving intrinsic consensus and manifold-valued decision updates.
- **Key result:** With fixed step sizes, H-RGT converges linearly to exact optimality and consensus under aggregate strong geodesic convexity and achieves an $\mathcal{O}(1/t)$ bound on the last-iterate objective gap of each agent under aggregate geodesic convexity.
- **Claimed novelty:** We introduce Hybrid Riemannian Gradient Tracking (H-RGT), which stores and communicates first-order tracking variables in the ambient Euclidean space while preserving intrinsic consensus and manifold-valued decision updates.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathcal{O}(1/t)$
- **Source:** https://arxiv.org/abs/2612.38385v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study deterministic decentralized optimization of a smooth geodesically convex aggregate objective over a general class of isometrically embedded Riemannian manifolds under local geometric regularity.; We introduce Hybrid Riemannian Gradient Tracking (H-RGT), which stores and communicates first-order tracking variables in the ambient Euclidean space while preserving intrinsic consensus and manifold-valued decision upda; In the analysis, we use ambient smoothness and develop a unified objective--network Lyapunov framework that does not rely on a tractable centralized trajectory.; With fixed step sizes, H-RGT converges linearly to exact optimality and consensus under aggregate strong geodesic convexity and achieves an $\mathcal{O}(1/t)$ bound on the last-iterate objective gap of each agent under a
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
