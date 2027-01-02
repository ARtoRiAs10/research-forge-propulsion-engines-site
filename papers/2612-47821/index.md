# Synthesis of Nonlocal Metasurfaces Using Cascaded Local Metasurfaces

- Paper: [2612.47821](https://arxiv.org/abs/2612.47821v1)
- Authors: Z. Liu, S. H. Lui, M. Phaneuf, F. G. Roque, P. Mojabi
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3068
- Topics: Turbomachinery

## Abstract

This paper considers a hypothetical nonlocal metasurface with arbitrarily prescribed electromagnetic properties. It then determines a cascaded system of local metasurfaces that emulates the same nonlocal properties. The resulting cascade is equivalent to the hypothetical nonlocal metasurface in the sense that they both have identical scattering responses under any incident fields. Mathematically, this therefore constitutes an operator equivalence rather than an equivalence under a specific field transformation. Before addressing the nonlocal operator synthesis problem, two other results are established to lay the groundwork. Firstly, it is proved that the range of attainable nonlocal operators using a cascade of two local metasurfaces is limited. Secondly, it is shown that three-metasurface cascades can realize nonlocal operators that are not achievable by two-metasurface cascades. Building on these two results, the nonlocal operator synthesis approach is formulated as an optimization problem wherein the number of local metasurfaces in the cascade is progressively increased to realize the prescribed nonlocal operator. Finally, the synthesized cascades are tested under multiple incidence angles and validated using two independent solvers. The scope of this paper is limited to reciprocal, lossless, and passive metasurfaces under two-dimensional transverse electric propagation.

## Summary (pipeline, original wording)

- **Problem:** Before addressing the nonlocal operator synthesis problem, two other results are established to lay the groundwork.
- **Method:** This paper considers a hypothetical nonlocal metasurface with arbitrarily prescribed electromagnetic properties.
- **Key result:** Secondly, it is shown that three-metasurface cascades can realize nonlocal operators that are not achievable by two-metasurface cascades.
- **Claimed novelty:** Firstly, it is proved that the range of attainable nonlocal operators using a cascade of two local metasurfaces is limited.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47821v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: It then determines a cascaded system of local metasurfaces that emulates the same nonlocal properties.; Firstly, it is proved that the range of attainable nonlocal operators using a cascade of two local metasurfaces is limited.; Secondly, it is shown that three-metasurface cascades can realize nonlocal operators that are not achievable by two-metasurface cascades.; Finally, the synthesized cascades are tested under multiple incidence angles and validated using two independent solvers.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
