# Critical evaluation of Jet-A spray combustion using propane chemical kinetics in gas turbine combustion simulated by KIVA-2

- Paper: [ntrs-19900016854](https://ntrs.nasa.gov/citations/19900016854)
- Authors: unknown
- Published: unknown · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #4 · Score: 0.0898
- Topics: Combustion & Chemical Kinetics, ICE & Hybrid Powertrains, Rocket & Jet Propulsion, Engine Control & ML

## Abstract

Jet-A spray combustion has been evaluated in gas turbine combustion with the use of propane chemical kinetics as the first approximation for the chemical reactions. Here, the numerical solutions are obtained by using the KIVA-2 computer code. The KIVA-2 code is the most developed of the available multidimensional combustion computer programs for application of the in-cylinder combustion dynamics of internal combustion engines. The released version of KIVA-2 assumes that 12 chemical species are present; the code uses an Arrhenius kinetic-controlled combustion model governed by a four-step global chemical reaction and six equilibrium reactions. Researchers efforts involve the addition of Jet-A thermophysical properties and the implementation of detailed reaction mechanisms for propane oxidation. Three different detailed reaction mechanism models are considered. The first model consists of 131 reactions and 45 species. This is considered as the full mechanism which is developed through the study of chemical kinetics of propane combustion in an enclosed chamber. The full mechanism is evaluated by comparing calculated ignition delay times with available shock tube data. However, these detailed reactions occupy too much computer memory and CPU time for the computation. Therefore, it only serves as a benchmark case by which to evaluate other simplified models. Two possible simplified models were tested in the existing computer code KIVA-2 for the same conditions as used with the full mechanism. One model is obtained through a sensitivity analysis using LSENS, the general kinetics and sensitivity analysis program code of D. A. Bittker and K. Radhakrishnan. This model consists of 45 chemical reactions and 27 species. The other model is based on the work published by C. K. Westbrook and F. L. Dryer.

## Summary (pipeline, original wording)

- **Problem:** However, these detailed reactions occupy too much computer memory and CPU time for the computation.
- **Method:** Here, the numerical solutions are obtained by using the KIVA-2 computer code.
- **Key result:** Here, the numerical solutions are obtained by using the KIVA-2 computer code.
- **Claimed novelty:** Jet-A spray combustion has been evaluated in gas turbine combustion with the use of propane chemical kinetics as the first approximation for the chemical reactions.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** The released version of KIVA-2 assumes that 12 chemical species are present; the code uses an Arrhenius kinetic-controlled combustion model governed by a four-step global chemical reaction and six equilibrium reactions.
- **Limitations:** However, these detailed reactions occupy too much computer memory and CPU time for the computation.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://ntrs.nasa.gov/citations/19900016854
- **Key numbers:**
  - 12 reported value — The released version of KIVA-2 assumes that 12 chemical species are present; the code uses an Arrhenius kinetic-controlled combustion model governed by a four-step global chemical reaction and six equ (source: https://ntrs.nasa.gov/citations/19900016854)
  - 131 reported value — The first model consists of 131 reactions and 45 species. (source: https://ntrs.nasa.gov/citations/19900016854)
  - 45 reported value — The first model consists of 131 reactions and 45 species. (source: https://ntrs.nasa.gov/citations/19900016854)
  - 45 reported value — This model consists of 45 chemical reactions and 27 species. (source: https://ntrs.nasa.gov/citations/19900016854)
  - 27 reported value — This model consists of 45 chemical reactions and 27 species. (source: https://ntrs.nasa.gov/citations/19900016854)

## Buildability

- Method family: ignition_delay
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ignition_delay)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ignition_delay); +1: practical cues: control, benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Jet-A spray combustion has been evaluated in gas turbine combustion with the use of propane chemical kinetics as the first approximation for the chemical reactions.; Here, the numerical solutions are obtained by using the KIVA-2 computer code.; The released version of KIVA-2 assumes that 12 chemical species are present; the code uses an Arrhenius kinetic-controlled combustion model governed by a four-step global chemical reaction and six equilibrium reactions.; The first model consists of 131 reactions and 45 species.; The full mechanism is evaluated by comparing calculated ignition delay times with available shock tube data.; Therefore, it only serves as a benchmark case by which to evaluate other simplified models.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ignition_delay
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ignition_delay`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/ntrs-19900016854/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/ntrs-19900016854/index.md#reproduction-report)

```python

```
