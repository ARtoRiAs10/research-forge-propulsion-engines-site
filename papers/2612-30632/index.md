# Physics-informed neural networks for Gibbs energy minimization: From single-phase, fixed-feed to multiphase equilibrium

- Paper: [2612.30632](https://arxiv.org/abs/2612.30632v1)
- Authors: Leonardo Boledi, Jenna Poonoosamy
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.2744
- Topics: Engine Control & ML, Combustion & Chemical Kinetics

## Abstract

Neural networks for chemical equilibrium can accelerate reactive flow simulations, but data-driven (DD) approaches require labelled equilibrium solutions and do not guarantee element balance. We introduce GEM-PINNs, physics-informed neural networks that learn the equilibrium composition as a function of temperature, pressure, and feed by solving the Gibbs energy minimization (GEM) problem directly, without equilibrium data. We examine two ways of enforcing the element balance: an augmented Lagrangian penalty in the loss function, and a null-space parametrization of the reaction extents, which satisfies the balance by construction. Pure phases that may appear or disappear, such as precipitating solids or a separate fluid phase, are treated through the complementarity conditions of the optimality system, since smooth activation functions cannot exactly reproduce them. We test the GEM-PINNs on four chemical systems of increasing complexity, from fixed-feed methane combustion with an ideal gas to the multiphase $\text{CO}_2$--brine--calcite system with the Pitzer electrolyte model, and compare them with DD networks of the same size. With the null-space parametrization, the GEM-PINNs match or outperform the DD networks in species accuracy and phase identification, satisfy the element balance to machine precision, and show Gibbs energy gaps that are practically zero and never negative, i.e., physically consistent compositions. This comes at the cost of longer training, up to 15 times slower per epoch, but once trained the GEM-PINNs are up to 1,514 times faster than Reaktoro on 48 parallel processes. These results make GEM-PINNs promising surrogates for coupled simulations involving chemical equilibrium.

## Summary (pipeline, original wording)

- **Problem:** We introduce GEM-PINNs, physics-informed neural networks that learn the equilibrium composition as a function of temperature, pressure, and feed by solving the Gibbs energy minimization (GEM) problem directly, without equilibrium data.
- **Method:** We introduce GEM-PINNs, physics-informed neural networks that learn the equilibrium composition as a function of temperature, pressure, and feed by solving the Gibbs energy minimization (GEM) problem directly, without equilibrium data.
- **Key result:** We test the GEM-PINNs on four chemical systems of increasing complexity, from fixed-feed methane combustion with an ideal gas to the multiphase $\text{CO}_2$--brine--calcite system with the Pitzer electrolyte model, and compare them with DD networks of the same size.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\text{CO}_2$
- **Source:** https://arxiv.org/abs/2612.30632v1
- **Key numbers:**
  - 15 reported value — This comes at the cost of longer training, up to 15 times slower per epoch, but once trained the GEM-PINNs are up to 1,514 times faster than Reaktoro on 48 parallel processes. (source: https://arxiv.org/abs/2612.30632v1)
  - 514 reported value — This comes at the cost of longer training, up to 15 times slower per epoch, but once trained the GEM-PINNs are up to 1,514 times faster than Reaktoro on 48 parallel processes. (source: https://arxiv.org/abs/2612.30632v1)
  - 48 reported value — This comes at the cost of longer training, up to 15 times slower per epoch, but once trained the GEM-PINNs are up to 1,514 times faster than Reaktoro on 48 parallel processes. (source: https://arxiv.org/abs/2612.30632v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: practical, fast, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce GEM-PINNs, physics-informed neural networks that learn the equilibrium composition as a function of temperature, pressure, and feed by solving the Gibbs energy minimization (GEM) problem directly, without eq; We examine two ways of enforcing the element balance: an augmented Lagrangian penalty in the loss function, and a null-space parametrization of the reaction extents, which satisfies the balance by construction.; We test the GEM-PINNs on four chemical systems of increasing complexity, from fixed-feed methane combustion with an ideal gas to the multiphase $\text{CO}_2$--brine--calcite system with the Pitzer electrolyte model, and 
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
