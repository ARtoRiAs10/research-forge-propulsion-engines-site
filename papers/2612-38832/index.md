# A three-dimensional gas-kinetic scheme for hypersonic flows in thermochemical nonequilibrium

- Paper: [2612.38832](https://arxiv.org/abs/2612.38832v1)
- Authors: Xingjian Gao, Xing Ji
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2999
- Topics: Thermodynamic Cycles, Turbomachinery

## Abstract

We develop a three-dimensional reactive two-temperature gas-kinetic scheme (R2T-GKS) for hypersonic flows in thermochemical nonequilibrium. The scheme couples finite-rate air chemistry, vibrational relaxation and species transport. The finite-volume update advances the mass and momentum of each of five neutral species and two mixture energies, total and vibrational--electronic. Moments of reconstructed species distributions give the interface fluxes, including the enthalpy carried by diffusion. We derive the interspecies drag coefficients from binary diffusivities to recover Stefan--Maxwell diffusion in smooth, nonreacting flows with fast mechanical relaxation. A catalytic kinetic wall boundary condition redistributes the incident mass among the emitted species according to the prescribed catalytic efficiencies while conserving each element. The incident and emitted distributions also yield the wall heat flux. We verify the source terms in a homogeneous reactor. In a smooth periodic diffusion test on 128 cells, the diffusion fluxes differ from an independent Stefan--Maxwell solution by 0.163% in the relative $L_2$ norm. In a linearized steady diffusion test with constant drag, the corrected interface flux removes a uniform bias in the species mass flux. For the HEG 627 cylinder, full catalysis increases near-stagnation heating by 10.85% relative to a non-catalytic wall. For the ELECTRE blunt cone, we compare the predicted wall heat flux with flight measurements and the bow-shock stand-off distance with published numerical results. For Apollo AS-202, the mean absolute difference from the flight medians at 19 calorimeters is 1.67 $\mathrm{kW/m^2}$ over a measured range of 1.22--43.74 $\mathrm{kW/m^2}$. Local afterbody heating remains sensitive to mesh resolution and iteration history.

## Summary (pipeline, original wording)

- **Problem:** We develop a three-dimensional reactive two-temperature gas-kinetic scheme (R2T-GKS) for hypersonic flows in thermochemical nonequilibrium.
- **Method:** We develop a three-dimensional reactive two-temperature gas-kinetic scheme (R2T-GKS) for hypersonic flows in thermochemical nonequilibrium.
- **Key result:** We develop a three-dimensional reactive two-temperature gas-kinetic scheme (R2T-GKS) for hypersonic flows in thermochemical nonequilibrium.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Local afterbody heating remains sensitive to mesh resolution and iteration history.
- **Datasets:** MATH
- **Equations (LaTeX):** $L_2$; $\mathrm{kW/m^2}$; $\mathrm{kW/m^2}$
- **Source:** https://arxiv.org/abs/2612.38832v1
- **Key numbers:**
  - 128 reported value — In a smooth periodic diffusion test on 128 cells, the diffusion fluxes differ from an independent Stefan--Maxwell solution by 0.163% in the relative $L_2$ norm. (source: https://arxiv.org/abs/2612.38832v1)
  - 0.163 reported value (%) — In a smooth periodic diffusion test on 128 cells, the diffusion fluxes differ from an independent Stefan--Maxwell solution by 0.163% in the relative $L_2$ norm. (source: https://arxiv.org/abs/2612.38832v1)
  - 627 reported value — For the HEG 627 cylinder, full catalysis increases near-stagnation heating by 10.85% relative to a non-catalytic wall. (source: https://arxiv.org/abs/2612.38832v1)
  - 10.85 reported value (%) — For the HEG 627 cylinder, full catalysis increases near-stagnation heating by 10.85% relative to a non-catalytic wall. (source: https://arxiv.org/abs/2612.38832v1)
  - 202 reported value — For Apollo AS-202, the mean absolute difference from the flight medians at 19 calorimeters is 1.67 $\mathrm{kW/m^2}$ over a measured range of 1.22--43.74 $\mathrm{kW/m^2}$. (source: https://arxiv.org/abs/2612.38832v1)
  - 19 reported value — For Apollo AS-202, the mean absolute difference from the flight medians at 19 calorimeters is 1.67 $\mathrm{kW/m^2}$ over a measured range of 1.22--43.74 $\mathrm{kW/m^2}$. (source: https://arxiv.org/abs/2612.38832v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop a three-dimensional reactive two-temperature gas-kinetic scheme (R2T-GKS) for hypersonic flows in thermochemical nonequilibrium.; Moments of reconstructed species distributions give the interface fluxes, including the enthalpy carried by diffusion.; We derive the interspecies drag coefficients from binary diffusivities to recover Stefan--Maxwell diffusion in smooth, nonreacting flows with fast mechanical relaxation.; We verify the source terms in a homogeneous reactor.; In a smooth periodic diffusion test on 128 cells, the diffusion fluxes differ from an independent Stefan--Maxwell solution by 0.163% in the relative $L_2$ norm.; For the HEG 627 cylinder, full catalysis increases near-stagnation heating by 10.85% relative to a non-catalytic wall.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
