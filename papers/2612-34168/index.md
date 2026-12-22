# A unified wavelet-based boundary variation diminishing framework with characteristic-field-specific reconstruction for compressible flows

- Paper: [2612.34168](https://arxiv.org/abs/2612.34168v1)
- Authors: Bing Yang, Xiaojing Liu, Youhe Zhou, Feng Xiao, Jizeng Wang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We develop a wavelet-based boundary variation diminishing (BVD) framework for compressible flows that preserves accuracy in smooth regions, sharply captures discontinuities, and improves the resolution of shear-layer structures. BVD reconstruction selects among candidates by comparing total boundary variation (TBV). An interface-state error decomposition shows that TBV measures jumps between reconstructed states while leaving the mean of the two reconstruction errors at each interface unconstrained. Counterexamples combining high-order reconstruction with tangent of hyperbola for interface capturing (THINC) show that smaller TBV can favor less accurate reconstructions in smooth regions. To address this limitation, an independent multiresolution criterion combines the magnitudes of detail coefficients with their interlevel decay to constrain where BVD comparisons are initiated in each characteristic field. The reconstruction candidates and BVD stages are tailored to the distinct requirements of acoustic, contact, and shear waves. In the shear field, the final BVD selections guide selective centering of the interface states to better resolve vortical structures in shear layers. Numerical tests show that the scheme recovers the accuracy of its linear counterparts while retaining sharp resolution of contact and shear discontinuities. Fourth-order convergence is obtained for a nonlinear one-dimensional simple wave. Controlled double-shear-layer comparisons show that the nonoscillatory acoustic candidate and selective shear-field centering both contribute to suppressing spurious vortices. The scheme resolves finer slip-line roll-ups than conventional wavelet BVD and WENO5-Z. Comparisons with variants omitting either multiresolution-based accuracy preservation or selective centering show that both treatments contribute to this gain in effective resolution.

## Summary (pipeline, original wording)

_No summary generated._
