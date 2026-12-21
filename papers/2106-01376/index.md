# The nozzle shock in tidal disruption events

- Paper: [2106.01376](https://arxiv.org/abs/2106.01376v2)
- Authors: Clément Bonnerot, Wenbin Lu
- Published: 2021-06-02 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.0314
- Topics: Rocket & Jet Propulsion

## Abstract

Tidal disruption events (TDEs) occur when a star gets torn apart by the strong tidal forces of a supermassive black hole, which results in the formation of a debris stream that partly falls back towards the compact object. This gas moves along inclined orbital planes that intersect near pericenter, resulting in a so-called "nozzle shock". We perform the first dedicated study of this interaction, making use of a two-dimensional simulation that follows the transverse gas evolution inside a given section of stream. This numerical approach circumvents the lack of resolution encountered near pericenter passage in global three-dimensional simulations using particle-based methods. As it moves inward, we find that the gas motion is purely ballistic, which near pericenter causes strong vertical compression that squeezes the stream into a thin sheet. Dissipation takes place at the resulting nozzle shock, inducing a rise in pressure that causes the collapsing gas to bounce back, although without imparting significant net expansion. As it recedes to larger distances, this matter continues to expand while remaining thin despite the influence of pressure forces. This gas evolution specifies the strength of the subsequent self-crossing shock, which we find to be more affected by black hole spin than previously estimated. We also evaluate the impact of general-relativistic effects, viscous dissipation, magnetic fields and radiative processes on the nozzle shock. This study represents an important step forward in the theoretical understanding of TDEs, bridging the gap between our robust knowledge of the fallback rate and the more complex following stages, during which most of the emission occurs.

## Summary (pipeline, original wording)

- **Problem:** Tidal disruption events (TDEs) occur when a star gets torn apart by the strong tidal forces of a supermassive black hole, which results in the formation of a debris stream that partly falls back towards the compact object.
- **Method:** This gas moves along inclined orbital planes that intersect near pericenter, resulting in a so-called "nozzle shock".
- **Key result:** This study represents an important step forward in the theoretical understanding of TDEs, bridging the gap between our robust knowledge of the fallback rate and the more complex following stages, during which most of the emission occurs.
- **Claimed novelty:** We perform the first dedicated study of this interaction, making use of a two-dimensional simulation that follows the transverse gas evolution inside a given section of stream.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** As it recedes to larger distances, this matter continues to expand while remaining thin despite the influence of pressure forces.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2106.01376v2

## Buildability

- Method family: nozzle_flow
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nozzle_flow); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (nozzle_flow)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Tidal disruption events (TDEs) occur when a star gets torn apart by the strong tidal forces of a supermassive black hole, which results in the formation of a debris stream that partly falls back towards the compact objec; We perform the first dedicated study of this interaction, making use of a two-dimensional simulation that follows the transverse gas evolution inside a given section of stream.; As it moves inward, we find that the gas motion is purely ballistic, which near pericenter causes strong vertical compression that squeezes the stream into a thin sheet.; This gas evolution specifies the strength of the subsequent self-crossing shock, which we find to be more affected by black hole spin than previously estimated.; We also evaluate the impact of general-relativistic effects, viscous dissipation, magnetic fields and radiative processes on the nozzle shock.; This study represents an important step forward in the theoretical understanding of TDEs, bridging the gap between our robust knowledge of the fallback rate and the more complex following stages, during which most of the
- Inputs: paper abstract and metadata; toy/synthetic inputs per template nozzle_flow
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
