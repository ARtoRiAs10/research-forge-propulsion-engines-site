# Projection Filtering on Gaussian-Mixture Manifolds: Closed-Form Direct-$L^2$ Geometry in the Log-Cholesky Chart

- Paper: [2612.40325](https://arxiv.org/abs/2612.40325v1)
- Authors: Muhammad F. Emzir
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this paper, we propose a projection filter on the manifold of Gaussian mixtures where, in addition to the weights, the means and covariances of the components are also treated as free parameters. To obtain the projection filter ODE, we use the direct $L^2$ metric of Armstrong and Brigo (2016). This allows the projected Fokker-Planck equation to be reduced to evaluations of Gaussian expectations of certain functions, which are exact for the class of SDEs with polynomial drift and diffusion. Unlike many Gaussian-sum filter methods which either lack component weight updates or address the weight update via an optimization procedure, the direct $L^2$ projection gives a locally optimal joint propagation of weights, means, and covariances. We show how to implement the projected Fokker-Planck ODE by parametrizing each component as one Cholesky matrix, following Hosseini and Sra (2015), and then writing the projected Fokker-Planck equations using the log-Cholesky chart of Lin (2019). We then evaluate the effectiveness of the proposed approach on the stochastic Lorenz system and on atmospheric re-entry dynamics, where we compare the Fokker-Planck projection against existing Gaussian-mixture methods, including the adaptive splitting and combining ones. We then complete the numerical evaluation by applying the projection method to the continuous-discrete filtering problem of the re-entry dynamics, where, with a fixed number of eight components, it attains the smallest median sliced Wasserstein distance and cross-entropy at every update among the compared Gaussian-mixture filters, at a higher computational cost.

## Summary (pipeline, original wording)

_No summary generated._
