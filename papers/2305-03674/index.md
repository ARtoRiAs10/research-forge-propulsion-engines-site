# A reaction mechanism for oxygen plasmas

- Paper: [2305.03674](https://arxiv.org/abs/2305.03674v1)
- Authors: Tiago C Dias, Chloé Fromentin, Luís L Alves, Antonio Tejero-del-Caz, Tiago Silva, Vasco Guerra
- Published: 2023-05-05 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #3 · Score: 0.0917
- Topics: Electric Propulsion, Combustion & Chemical Kinetics

## Abstract

This work presents a reaction mechanism for oxygen plasmas, i.e. a set of reactions and corresponding rate coefficients that are validated against benchmark experiments. The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data. The comparison comprises not only the densities of the main species in the discharge - $\mathrm{O_2(X^3Σ_g^-)}$, $\mathrm{O_2(a^1Δ_g)}$, $\mathrm{O_2(b^1Σ_g^+)}$ and $\mathrm{O(^3P)}$ - but also the self-consistent calculation of the reduced electric field and the gas temperature. The main processes involved in the creation and destruction of these species are identified. Moreover, the results show that the oxygen atoms play a dominant role in gas heating, via recombination at the wall and quenching of $\mathrm{O_2(X^3Σ_g^-,v)}$ vibrations and $\mathrm{O_2}$ electronically-excited states. It is argued that the development and validation of kinetic schemes for plasma chemistry should adopt a paradigm based on the comparison against standard validation tests, as it is done in electron swarm validation of cross sections.

## Summary (pipeline, original wording)

- **Problem:** This work presents a reaction mechanism for oxygen plasmas, i.e.
- **Method:** a set of reactions and corresponding rate coefficients that are validated against benchmark experiments.
- **Key result:** The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{O_2(X^3Σ_g^-)}$; $\mathrm{O_2(a^1Δ_g)}$; $\mathrm{O_2(b^1Σ_g^+)}$
- **Source:** https://arxiv.org/abs/2305.03674v1
- **Key numbers:**
  - 0.2 reported value — The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data. (source: https://arxiv.org/abs/2305.03674v1)
  - 10 reported value — The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data. (source: https://arxiv.org/abs/2305.03674v1)
  - 10 reported value — The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data. (source: https://arxiv.org/abs/2305.03674v1)
  - 40 reported value — The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data. (source: https://arxiv.org/abs/2305.03674v1)

## Buildability

- Method family: mechanism_reduction
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (mechanism_reduction)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (mechanism_reduction); +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This work presents a reaction mechanism for oxygen plasmas, i.e.; a set of reactions and corresponding rate coefficients that are validated against benchmark experiments.; The kinetic scheme is validated in a DC glow discharge for gas pressures of 0.2-10 Torr and currents of 10-40 mA, using the 0D LisbOn KInetics (LoKI) simulation tool and available experimental data.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template mechanism_reduction
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
