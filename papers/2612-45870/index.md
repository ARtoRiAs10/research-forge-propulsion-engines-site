# A linear-theory-based correction for the actuator line method under unsteady conditions

- Paper: [2612.45870](https://arxiv.org/abs/2612.45870v1)
- Authors: Elías Alva, Victor G. Kleine, André V. G. Cavalieri
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Although the actuator line method (ALM) is computationally efficient for high-fidelity rotating blade simulations, it often exhibits inaccuracies in unsteady regimes due to its open parameter $\varepsilon$ (smearing parameter of the Gaussian function used as the spatial support, or kernel, of lift and drag forces of an airfoil with chord $c$). To address this limitation, a correction method based on linear theory is developed for the ALM. To achieve this, we model the quasi-steady lift associated with the ALM response by isolating and removing the kernel-induced velocity from the sampled velocity. Subsequently, we employ the Wagner function (aerodynamic response to step changes in angle of attack) to compute the corrected unsteady lift response. The method is validated employing two-dimensional ALM simulations for pitching and plunging motions across various values of $\varepsilon/c$ and reduced frequencies $k$, showing excellent agreement with Theodorsen's theory. Crucially, the robustness of this quasi-steady velocity modeling framework establishes the basis for applications beyond 2D linear theory; by accurately modeling the quasi-steady velocity response free from the influence of the Gaussian smearing parameter, it enables target $\varepsilon/c$ substitution and opens a clear path to extend the correction to three-dimensional simulation environments where classical analytical functions are non-applicable. Thus, combined with a straightforward 2D implementation and negligible error, this approach serves as a valuable tool for unsteady aerodynamics and aeroelasticity under complex operating conditions.

## Summary (pipeline, original wording)

_No summary generated._
