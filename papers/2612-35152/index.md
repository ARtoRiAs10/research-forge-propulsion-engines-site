# Periodic Multiconfiguration Self-Consistent Field

- Paper: [2612.35152](https://arxiv.org/abs/2612.35152v1)
- Authors: Bhavnesh Jangid, Matthew R. Hermes, Laura Gagliardi
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2837
- Topics: Turbomachinery, Fuel Cells & Hydrogen

## Abstract

We develop three complementary methods for describing strongly correlated electronic states in crystalline materials, periodic multiconfiguration self-consistent field ($k$-MCSCF), periodic multiconfiguration pair-density functional theory ($k$-MC-PDFT), and periodic atomic valence active space ($k$-AVAS). In $k$-MCSCF, we self-consistently optimize the configuration-interaction coefficients and complex Bloch orbitals on uniform Monkhorst--Pack meshes while conserving crystal momentum. The implementation couples a momentum-adapted direct full configuration interaction solver to a second-order co-iterative augmented-Hessian algorithm for orbital optimization. We use the resulting multiconfigurational wave functions in $k$-MC-PDFT to recover dynamical correlation beyond the active space. The $k$-AVAS procedure systematically selects chemically motivated active orbitals across the Brillouin zone. We use $k$-MCSCF and $k$-MC-PDFT to compute band structures for a stretched hydrogen chain and a one-dimensional [NiO(H$_2$O)$_4$] chain and examine the $k$-mesh dependence of their gaps. For the stretched hydrogen chain, $k$-CAS yields a 6.41 eV gap on the sampled mesh, whereas PBE predicts metallic behavior. For the [NiO(H$_2$O)$_4$] chain, the tPBE correction lowers the $k$-CAS gap from 8.38 to 3.91 eV, bringing it close to the experimental gap of bulk NiO. For the [CaCuO$_2$] sheet, $k$-MC-PDFT predicts an indirect band gap of 3.66 eV on the $3\times2\times1$ mesh. In a three-dimensional periodic hydrogen cube, the $k$-CAS gap of 2.53 eV on the sampled mesh lies within the previously reported $GW$ range of 2.5--2.7 eV. We also investigate spin--spin correlations in the CrI$_2$ bilayer. These correlations are antiferromagnetic between layers and include both ferromagnetic and antiferromagnetic contributions within layers.

## Summary (pipeline, original wording)

- **Problem:** We develop three complementary methods for describing strongly correlated electronic states in crystalline materials, periodic multiconfiguration self-consistent field ($k$-MCSCF), periodic multiconfiguration pair-density functional theory ($k$-MC-PDFT), and periodic atomic valence active space ($k$-AVAS).
- **Method:** We develop three complementary methods for describing strongly correlated electronic states in crystalline materials, periodic multiconfiguration self-consistent field ($k$-MCSCF), periodic multiconfiguration pair-density functional theory ($k$-MC-PDFT), and periodic atomic valence active space ($k$-AVAS).
- **Key result:** We use $k$-MCSCF and $k$-MC-PDFT to compute band structures for a stretched hydrogen chain and a one-dimensional [NiO(H$_2$O)$_4$] chain and examine the $k$-mesh dependence of their gaps.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-MCSCF), periodic multiconfiguration pair-density functional theory ($; $-MC-PDFT), and periodic atomic valence active space ($; $-AVAS). In$
- **Source:** https://arxiv.org/abs/2612.35152v1
- **Key numbers:**
  - 6.41 reported value — For the stretched hydrogen chain, $k$-CAS yields a 6.41 eV gap on the sampled mesh, whereas PBE predicts metallic behavior. (source: https://arxiv.org/abs/2612.35152v1)
  - 8.38 reported value — For the [NiO(H$_2$O)$_4$] chain, the tPBE correction lowers the $k$-CAS gap from 8.38 to 3.91 eV, bringing it close to the experimental gap of bulk NiO. (source: https://arxiv.org/abs/2612.35152v1)
  - 3.91 reported value — For the [NiO(H$_2$O)$_4$] chain, the tPBE correction lowers the $k$-CAS gap from 8.38 to 3.91 eV, bringing it close to the experimental gap of bulk NiO. (source: https://arxiv.org/abs/2612.35152v1)
  - 3.66 reported value — For the [CaCuO$_2$] sheet, $k$-MC-PDFT predicts an indirect band gap of 3.66 eV on the $3\times2\times1$ mesh. (source: https://arxiv.org/abs/2612.35152v1)
  - 2.53 reported value — In a three-dimensional periodic hydrogen cube, the $k$-CAS gap of 2.53 eV on the sampled mesh lies within the previously reported $GW$ range of 2.5--2.7 eV. (source: https://arxiv.org/abs/2612.35152v1)
  - 2.5 reported value — In a three-dimensional periodic hydrogen cube, the $k$-CAS gap of 2.53 eV on the sampled mesh lies within the previously reported $GW$ range of 2.5--2.7 eV. (source: https://arxiv.org/abs/2612.35152v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop three complementary methods for describing strongly correlated electronic states in crystalline materials, periodic multiconfiguration self-consistent field ($k$-MCSCF), periodic multiconfiguration pair-densit; In $k$-MCSCF, we self-consistently optimize the configuration-interaction coefficients and complex Bloch orbitals on uniform Monkhorst--Pack meshes while conserving crystal momentum.; We use the resulting multiconfigurational wave functions in $k$-MC-PDFT to recover dynamical correlation beyond the active space.; We use $k$-MCSCF and $k$-MC-PDFT to compute band structures for a stretched hydrogen chain and a one-dimensional [NiO(H$_2$O)$_4$] chain and examine the $k$-mesh dependence of their gaps.; We also investigate spin--spin correlations in the CrI$_2$ bilayer.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
