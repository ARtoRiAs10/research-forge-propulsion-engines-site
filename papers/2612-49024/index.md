# Considering the Contracted Schrödinger Equation for modeling the Probability Density Function. Application to the H and He atoms based on a mathematical methodology which involves the Laguerre functions

- Paper: [2612.49024](https://arxiv.org/abs/2612.49024v1)
- Authors: J. E. Pérez, D. G. Zaccari, A. T. Soltermann
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3313
- Topics: Fuel Cells & Hydrogen

## Abstract

The Contracted Schrödinger Equation depends on the exact wave function (WF), probability density and the exact energy. For an atomic system composed of N electrons, with the Coulomb interaction between them and the fixed nucleus, we propose a model in which an approximate reference WF is introduced into the terms that depend on the exact WF. Obtaining a new inhomogeneous second order partial differential equation for a new approximate probability density function and a corresponding new approximate energy. We design an algorithm to solve this differential equation by expanding a particular solution using the Laguerre functions. The expansion coefficients are determined by solving an inhomogeneous matrix system, the approximate energy is obtained by means of the normalization condition, a first principle condition. This solution is shown for the Hydrogen Atom, using the knowledge of its exact solution, given a general mathematical procedure. The method applied to the He atom using a simple approximate reference WF and the approximate solution function satisfies the cusp condition i.e. it is a general property of the solutions, giving an improvement with respect to the approximate reference one. The solution is non-negative with exponential decay at infinite. The obtained value of the approximate energy is interpreted through a relationship between the energy differences and densities differences, which is another property of the proposed model. For the simple He reference WF, we derive an alternative approximate differential equation by modeling a specific component of the kinetic energy, thereby transforming a known term in the original approximate differential equation, showing the corresponding results. Because it is a rigorously founded, the model developed here for simple atomic systems can be extended to other quantum systems.

## Summary (pipeline, original wording)

- **Problem:** The Contracted Schrödinger Equation depends on the exact wave function (WF), probability density and the exact energy.
- **Method:** For an atomic system composed of N electrons, with the Coulomb interaction between them and the fixed nucleus, we propose a model in which an approximate reference WF is introduced into the terms that depend on the exact WF.
- **Key result:** it is a general property of the solutions, giving an improvement with respect to the approximate reference one.
- **Claimed novelty:** Obtaining a new inhomogeneous second order partial differential equation for a new approximate probability density function and a corresponding new approximate energy.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49024v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, design, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: For an atomic system composed of N electrons, with the Coulomb interaction between them and the fixed nucleus, we propose a model in which an approximate reference WF is introduced into the terms that depend on the exact; We design an algorithm to solve this differential equation by expanding a particular solution using the Laguerre functions.; The expansion coefficients are determined by solving an inhomogeneous matrix system, the approximate energy is obtained by means of the normalization condition, a first principle condition.; For the simple He reference WF, we derive an alternative approximate differential equation by modeling a specific component of the kinetic energy, thereby transforming a known term in the original approximate differentia
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
