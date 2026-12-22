# Efficient learning for accurate modeling large pore zeolites and the response to temperature and pressure

- Paper: [2612.35239](https://arxiv.org/abs/2612.35239v1)
- Authors: Antonio Rivas-Blanco, Fátima Ruíz-Ceballos, A. Rabdel Ruíz-Salvador, Said Hamad, Salvador R. G. Balestra
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2833
- Topics: Thermodynamic Cycles

## Abstract

Machine-learning potentials for zeolites are usually trained by enumerating many frameworks near ambient pressure, so that the compressibility of each framework has to be inferred from the differences between frameworks. We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZF (ZEO-5), and four dense polymorphs, relaxed between -0.4 and 1.5 GPa and sampled by molecular dynamics at fixed cell and at constant pressure, with energies, forces and stresses at the r$^2$SCAN+rVV10 level. Fine-tuning MACE-MatPES-r$^2$SCAN on these 26,507 configurations, eleven times fewer than the training data of the specialised DeePMD potential, gives MACE-SiO$_2$. On a DFT benchmark of 941 relaxed states of 199 frameworks at five pressures, MACE-SiO$_2$ reproduces the excess energies with respect to $α$-quartz with a mean absolute error of 1.0 meV/atom and the cell volumes within 1.6%, against 9.2 meV/atom and 2.8% for DeePMD and 45.8 meV/atom and 6.3% for the universal PBE potential MACE-MP-0, which places half of the zeolites below quartz. MACE-SiO$_2$ is as accurate on the 173 frameworks absent from its training set as on those it was trained on, and its errors grow only moderately under compression. The pressure sampling also carries over to collective responses: the model follows the internal relaxation that softens AFI, reproduces the enthalpy difference between the open and collapsed forms of RHO (0.3 meV/atom from 0.2 to 1.1 GPa; crossing at 0.20 against 0.28 GPa) and of PWN, the framework of PST-29, absent from training, and predicts, as DFT does, negative linear compressibility along the channels of the 18MR/3MR zeolite JU-87 (+0.56% against +0.58%), for which DeePMD predicts contraction.

## Summary (pipeline, original wording)

- **Problem:** Machine-learning potentials for zeolites are usually trained by enumerating many frameworks near ambient pressure, so that the compressibility of each framework has to be inferred from the differences between frameworks.
- **Method:** We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZF (ZEO-5), and four dense polymorphs, relaxed between -0.4 and 1.5 GPa and sampled by molecular dynamics at fixed cell and at constant pressure, with energies, forces and stresses at the r$^2$SCAN+rVV10 level.
- **Key result:** We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZF (ZEO-5), and four dense polymorphs, relaxed between -0.4 and 1.5 GPa and sampled by molecular dynamics at fixed cell and at constant pressure, with energies, forces and stresses at the r$^2$SCAN+rVV10 level.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $^2$; $^2$; $_2$
- **Source:** https://arxiv.org/abs/2612.35239v1
- **Key numbers:**
  - 27 reported value — We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZ (source: https://arxiv.org/abs/2612.35239v1)
  - 0.4 reported value — We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZ (source: https://arxiv.org/abs/2612.35239v1)
  - 1.5 reported value — We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZ (source: https://arxiv.org/abs/2612.35239v1)
  - 26 reported value — Fine-tuning MACE-MatPES-r$^2$SCAN on these 26,507 configurations, eleven times fewer than the training data of the specialised DeePMD potential, gives MACE-SiO$_2$. (source: https://arxiv.org/abs/2612.35239v1)
  - 507 reported value — Fine-tuning MACE-MatPES-r$^2$SCAN on these 26,507 configurations, eleven times fewer than the training data of the specialised DeePMD potential, gives MACE-SiO$_2$. (source: https://arxiv.org/abs/2612.35239v1)
  - 941 reported value — On a DFT benchmark of 941 relaxed states of 199 frameworks at five pressures, MACE-SiO$_2$ reproduces the excess energies with respect to $α$-quartz with a mean absolute error of 1.0 meV/atom and the  (source: https://arxiv.org/abs/2612.35239v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Machine-learning potentials for zeolites are usually trained by enumerating many frameworks near ambient pressure, so that the compressibility of each framework has to be inferred from the differences between frameworks.; We instead sample the equation of state of a compact and deliberately diverse set of structures: 27 zeolites, from frameworks with strained three-rings and double four-rings to the extra-large-pore HZF (ZEO-5), and four 
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
