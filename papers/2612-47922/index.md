# BLEND-PINN: Bi-network Learning of Equation-wise Residual Weights for Hyperbolic Conservation and Balance Laws

- Paper: [2612.47922](https://arxiv.org/abs/2612.47922v1)
- Authors: Anju Bedwal, Naga Raju Gande, Alexander Heinlein
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Physics-informed neural networks (PINNs) represent the solution by a smooth function and penalize the strong-form residual pointwise, whereas solutions of hyperbolic conservation and balance laws may be discontinuous and satisfy the equations only in a weak sense. Uniform pointwise enforcement near shocks and contact discontinuities can therefore smooth the predicted solution excessively. We propose BLEND-PINN (Bi-network, Learned, Equation-wise, Normalized, Detached), a physics-informed neural network in which a solution network approximates the physical state, while an auxiliary network learns bounded, equation-wise weights for the governing residuals. The auxiliary network is driven only by detached, normalized descriptors of the predicted solution, namely spatial gradients, local state variations, and flow compression; neither a prescribed weighting function nor the residual itself is used as input. A positive weight floor and a normalized loss keep every equation active throughout the domain, while enforcement is relaxed where the descriptors are large. The method is evaluated on one- and two-dimensional shallow water, Burgers, and Euler problems involving shocks, contact discontinuities, rarefactions, source terms, and high-frequency oscillations, including the Woodward--Colella interacting blast waves. Ablation studies on the dam-break and Shu--Osher problems compare the learned weights with unit weights and examine the contribution of each descriptor.

## Summary (pipeline, original wording)

_No summary generated._
