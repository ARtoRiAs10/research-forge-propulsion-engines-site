# Ignition Delay Times of Kerosene (Jet-A)/Air Mixtures

- Paper: [1208.4779](https://arxiv.org/abs/1208.4779v2)
- Authors: V. P. Zhukov, V. A. Sechenov, A. Yu. Starikovskiy
- Published: 2012-08-23 · Venue: V.P. Zhukov, V.A. Sechenov, A.Yu. Starikovskiy, Fuel 126 (2014) 169-176
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.0691
- Topics: Combustion & Chemical Kinetics, Rocket & Jet Propulsion, Heat Transfer

## Abstract

Ignition of Jet-A/air mixtures was studied behind reflected shock waves. Heating of shock tube at temperature of 150 C was used to prepare a homogeneous fuel mixture. Ignition delay times were measured from OH emission at 309 nm and from absorption of He-Ne laser radiation at 3.3922 micrometers. The conditions behind shock waves were calculated by one-dimensional shock wave theory from initial conditions T1, P1, mixture composition and incident shock wave velocity. The ignition delay times were obtained at two fixed pressures 10, 20 atm for lean, stoichiometric and rich mixtures (ER=0.5, 1, 2) at an overall temperature range of 1040-1380 K.

## Summary (pipeline, original wording)

- **Problem:** Ignition of Jet-A/air mixtures was studied behind reflected shock waves.
- **Method:** Heating of shock tube at temperature of 150 C was used to prepare a homogeneous fuel mixture.
- **Key result:** Heating of shock tube at temperature of 150 C was used to prepare a homogeneous fuel mixture.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.87
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1208.4779v2
- **Key numbers:**
  - 150 reported value — Heating of shock tube at temperature of 150 C was used to prepare a homogeneous fuel mixture. (source: https://arxiv.org/abs/1208.4779v2)
  - 309 reported value — Ignition delay times were measured from OH emission at 309 nm and from absorption of He-Ne laser radiation at 3.3922 micrometers. (source: https://arxiv.org/abs/1208.4779v2)
  - 3.3922 reported value — Ignition delay times were measured from OH emission at 309 nm and from absorption of He-Ne laser radiation at 3.3922 micrometers. (source: https://arxiv.org/abs/1208.4779v2)
  - 10 reported value — The ignition delay times were obtained at two fixed pressures 10, 20 atm for lean, stoichiometric and rich mixtures (ER=0.5, 1, 2) at an overall temperature range of 1040-1380 K. (source: https://arxiv.org/abs/1208.4779v2)
  - 20 reported value — The ignition delay times were obtained at two fixed pressures 10, 20 atm for lean, stoichiometric and rich mixtures (ER=0.5, 1, 2) at an overall temperature range of 1040-1380 K. (source: https://arxiv.org/abs/1208.4779v2)
  - 0.5 reported value — The ignition delay times were obtained at two fixed pressures 10, 20 atm for lean, stoichiometric and rich mixtures (ER=0.5, 1, 2) at an overall temperature range of 1040-1380 K. (source: https://arxiv.org/abs/1208.4779v2)

## Buildability

- Method family: ignition_delay
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ignition_delay)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ignition_delay)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The conditions behind shock waves were calculated by one-dimensional shock wave theory from initial conditions T1, P1, mixture composition and incident shock wave velocity.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ignition_delay
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **failed** · Template: `ignition_delay`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/1208-4779/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/1208-4779/index.md#reproduction-report)

```python
"""Global single-step Arrhenius ignition-delay correlation.
Educational correlation — not for safety analysis or energetic-material design.
"""
from __future__ import annotations
import math

R_GAS = 8.314


def ignition_delay(T, p_bar=10.0, A=1e-5, Ea=120000.0, n=1.0):
    """Return ignition delay in seconds: tau = A * p^-n * exp(Ea/(R*T))."""
    if T <= 0 or p_bar <= 0:
        raise ValueError("temperature and pressure must be positive")
    return A * (p_bar ** -n) * math.exp(Ea / (R_GAS * T))


def ignition_delay_ms(T, p_bar=10.0, **kwargs):
    return 1000.0 * ignition_delay(T, p_bar, **kwargs)


def apparent_activation_temperature(T1, T2, tau1, tau2):
    """Arrhenius slope: Ea/R = ln(tau1/tau2) / (1/T1 - 1/T2)."""
    return math.log(tau1 / tau2) / (1.0 / T1 - 1.0 / T2)
```
