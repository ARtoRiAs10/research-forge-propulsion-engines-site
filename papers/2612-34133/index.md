# Pyhami: a Python package for differentiable rotational-vibrational Hamiltonians in arbitrary coordinates

- Paper: [2612.34133](https://arxiv.org/abs/2612.34133v1)
- Authors: Yahya Saleh, Álvaro Fernández Corral, Emil Vogt, Andrey Yachmenev
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #16 · Score: 0.3394
- Topics: Engine Control & ML

## Abstract

The variational optimization of molecule-specific vibrational coordinates and their use in downstream tasks require differentiable software for the construction of the underlying rotational-vibrational Hamiltonians. This is hindered by the fact that many existing potential energy surfaces and kinetic energy operators are implemented in programming languages with little support for automatic differentiation. The reuse of potential energy surfaces in new coordinates is further hindered by the lack of common standards for their distribution and for the definition of their coordinate systems. We present Pyhami, a Python package for the automated construction of differentiable rotational-vibrational Hamiltonians in arbitrary coordinates using JAX. The kinetic energy operator is constructed in a general form using the $G$-matrix formalism. The potential energy surfaces are implemented either as native Python functions or as wrappers around Fortran libraries. Foreign code is differentiated at the LLVM intermediate-representation level using the Enzyme automatic-differentiation tool. Each surface is distributed together with an explicit definition of its coordinate system and is maintained under version control and testing, which makes Pyhami a shared resource for the community. The implementation is available at https://github.com/robochimps/pyhami.

## Summary (pipeline, original wording)

- **Problem:** The variational optimization of molecule-specific vibrational coordinates and their use in downstream tasks require differentiable software for the construction of the underlying rotational-vibrational Hamiltonians.
- **Method:** We present Pyhami, a Python package for the automated construction of differentiable rotational-vibrational Hamiltonians in arbitrary coordinates using JAX.
- **Key result:** The implementation is available at https://github.com/robochimps/pyhami.
- **Claimed novelty:** The reuse of potential energy surfaces in new coordinates is further hindered by the lack of common standards for their distribution and for the definition of their coordinate systems.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34133v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This is hindered by the fact that many existing potential energy surfaces and kinetic energy operators are implemented in programming languages with little support for automatic differentiation.; The reuse of potential energy surfaces in new coordinates is further hindered by the lack of common standards for their distribution and for the definition of their coordinate systems.; We present Pyhami, a Python package for the automated construction of differentiable rotational-vibrational Hamiltonians in arbitrary coordinates using JAX.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
