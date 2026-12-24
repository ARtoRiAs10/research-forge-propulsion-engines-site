# Acoustic perturbation equations with a variable-density operator for single-source analysis of combustion noise

- Paper: [2612.37350](https://arxiv.org/abs/2612.37350v1)
- Authors: Borja Pedro-Beltran, Zin Shahin, Sohel Herff, Matthias Meinke, Dominik Krug, Wolfgang Schröder
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3003
- Topics: Combustion & Chemical Kinetics, Fuel Cells & Hydrogen

## Abstract

The acoustic perturbation equations (APE) can be used to analyze the contribution of the individual sources of a flame to the radiated noise. We show that the left-hand side of the APE-4 formulation biases this analysis. Across a flame front, the APE-4 operator enforces continuity of the mass flux and the ratio of the pressure to the mean density, whereas the physical jump conditions require continuity of the volume flux and the pressure. Therefore, a single pressure source radiates as a source of mass at the local mean density and not as a volume source. The physical jump conditions enter the APE-4 formulation only through two source terms, such that single terms cannot be interpreted separately. We replace the left-hand side of the APE-4 formulation by the classical variable-density acoustic operator, whose jump conditions are those of a contact surface. We call this formulation APE-VD (variable density). We derive its exact sources such that the complete set reproduces the pressure field of the reacting flow. The mean flow in the operator renders the equations unstable at a density front, since sound crossing the front generates vorticity, which the mean flow converts back into sound. Leaving it out of the operator removes this instability. For a lean hydrogen-air slit flame, the APE-VD formulation with the dilatation source alone reproduces the far field of a direct numerical simulation within a fraction of a decibel, whereas the APE-4 formulation with the same source overpredicts these levels by several decibels at low frequencies.

## Summary (pipeline, original wording)

- **Problem:** The acoustic perturbation equations (APE) can be used to analyze the contribution of the individual sources of a flame to the radiated noise.
- **Method:** We show that the left-hand side of the APE-4 formulation biases this analysis.
- **Key result:** We show that the left-hand side of the APE-4 formulation biases this analysis.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37350v1

## Buildability

- Method family: ignition_delay
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ignition_delay); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ignition_delay)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that the left-hand side of the APE-4 formulation biases this analysis.; We replace the left-hand side of the APE-4 formulation by the classical variable-density acoustic operator, whose jump conditions are those of a contact surface.; We call this formulation APE-VD (variable density).; We derive its exact sources such that the complete set reproduces the pressure field of the reacting flow.; For a lean hydrogen-air slit flame, the APE-VD formulation with the dilatation source alone reproduces the far field of a direct numerical simulation within a fraction of a decibel, whereas the APE-4 formulation with the
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ignition_delay
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `ignition_delay`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-37350/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-37350/index.md#reproduction-report)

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
