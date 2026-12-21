# Calculation of the Minimum Ignition Energy based on the ignition delay time

- Paper: [1110.1163](https://arxiv.org/abs/1110.1163v1)
- Authors: Jens Tarjei Jensen, Nils Erland L. Haugen, Natalia Babkovskaia
- Published: 2011-10-06 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #8 · Score: 0.0560
- Topics: Combustion & Chemical Kinetics, Fuel Cells & Hydrogen

## Abstract

The Minimum Ignition Energy (MIE) of an initially Gaussian temperature profile is found both by Direct Numerical Simulations (DNS) and from a new novel model. The model is based on solving the heat diffusion equation in zero dimensions for a Gaussian velocity distribution. The chemistry is taken into account through the ignition delay time, which is required as input to the model. The model results reproduce the DNS results very well for the Hydrogen mixture investigated. Furthermore, the effect of ignition source dimensionality is explored, and it is shown that for compact ignition kernels there is a strong effect on dimensionality. Here, three, two and one dimensional ignition sources represent a spherical kernel, a long spark and an ignition sheet, respectively.

## Summary (pipeline, original wording)

- **Problem:** The Minimum Ignition Energy (MIE) of an initially Gaussian temperature profile is found both by Direct Numerical Simulations (DNS) and from a new novel model.
- **Method:** The model is based on solving the heat diffusion equation in zero dimensions for a Gaussian velocity distribution.
- **Key result:** Here, three, two and one dimensional ignition sources represent a spherical kernel, a long spark and an ignition sheet, respectively.
- **Claimed novelty:** The Minimum Ignition Energy (MIE) of an initially Gaussian temperature profile is found both by Direct Numerical Simulations (DNS) and from a new novel model.
- **Confidence:** 0.744
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1110.1163v1

## Buildability

- Method family: ignition_delay
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ignition_delay); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ignition_delay)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The Minimum Ignition Energy (MIE) of an initially Gaussian temperature profile is found both by Direct Numerical Simulations (DNS) and from a new novel model.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ignition_delay
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
