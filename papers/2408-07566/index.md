# Optimization and Simulation of Startup Control for Space Nuclear Power Systems with Closed Brayton Cycle based on NuHeXSys

- Paper: [2408.07566](https://arxiv.org/abs/2408.07566v3)
- Authors: Chengyuan Li, Leran Guo, Shanfang Huang, Jian Deng
- Published: 2024-08-14 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.0616
- Topics: Thermodynamic Cycles, Engine Control & ML, Electric Propulsion, ICE & Hybrid Powertrains

## Abstract

This paper presents the development and optimization of a Space Nuclear Power System (SNPS) utilizing a helium-xenon gas-cooled Closed Brayton Cycle (CBC). A comprehensive dynamic system analysis code NuHeXSys (Nuclear Helium-Xenon Brayton Cycle Power System) was created, integrating non-ideal gas properties, a multi-channel thermal-hydraulic reactor core, and detailed turbo-machinery components. The innovation lies in parametrization of startup control sequence and application of an evolutionary algorithm (NSGA-II) to improve control performance, significantly reducing startup time and energy consumption. Model verification shows parameter deviations within 10%, confirming its accuracy. The optimized control strategy reduced startup time by 1260 seconds and lowered external energy demand by 17%, demonstrating improved efficiency and operational stability for deep space missions. This work provides a foundation for future advancements in optimizing space nuclear power systems.

## Summary (pipeline, original wording)

- **Problem:** This paper presents the development and optimization of a Space Nuclear Power System (SNPS) utilizing a helium-xenon gas-cooled Closed Brayton Cycle (CBC).
- **Method:** This paper presents the development and optimization of a Space Nuclear Power System (SNPS) utilizing a helium-xenon gas-cooled Closed Brayton Cycle (CBC).
- **Key result:** The innovation lies in parametrization of startup control sequence and application of an evolutionary algorithm (NSGA-II) to improve control performance, significantly reducing startup time and energy consumption.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2408.07566v3
- **Key numbers:**
  - 10 reported value (%) — Model verification shows parameter deviations within 10%, confirming its accuracy. (source: https://arxiv.org/abs/2408.07566v3)
  - 1260 reported value — The optimized control strategy reduced startup time by 1260 seconds and lowered external energy demand by 17%, demonstrating improved efficiency and operational stability for deep space missions. (source: https://arxiv.org/abs/2408.07566v3)
  - 17 reported value (%) — The optimized control strategy reduced startup time by 1260 seconds and lowered external energy demand by 17%, demonstrating improved efficiency and operational stability for deep space missions. (source: https://arxiv.org/abs/2408.07566v3)

## Buildability

- Method family: cycle_calculator
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (cycle_calculator)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (cycle_calculator); +1: practical cues: control, optimization, application
- Compute: CPU sufficient for the prototype; original may use larger numerical studies.
- Algorithm steps: The optimized control strategy reduced startup time by 1260 seconds and lowered external energy demand by 17%, demonstrating improved efficiency and operational stability for deep space missions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template cycle_calculator
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **failed** · Template: `cycle_calculator`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2408-07566/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2408-07566/index.md#reproduction-report)

```python
"""Brayton and Rankine thermodynamic cycle calculators.
Educational models only — not for engine design, safety analysis or certification.
"""
from __future__ import annotations
import math


def brayton_efficiency(rp, gamma=1.4, t3_over_t1=5.0, eta_c=1.0, eta_t=1.0):
    """Air-standard Brayton thermal efficiency with compressor/turbine efficiencies."""
    if rp <= 1:
        raise ValueError("pressure ratio must exceed 1")
    a = (gamma - 1.0) / gamma
    T1 = 300.0
    T3 = T1 * t3_over_t1
    T2 = T1 * rp**a
    T4 = T3 * (1.0 - eta_t * (1.0 - 1.0 / rp**a))
    wc = (T2 - T1) / eta_c
    wt = T3 - T4
    qin = T3 - T2
    if qin <= 0:
        raise ValueError("heat addition must be positive; raise T3/T1 or lower rp")
    return (wt - wc) / qin


def carnot_efficiency(t_hot, t_cold):
    return 1.0 - t_cold / t_hot


def rankine_efficiency(h1=173.9, h2s=200.9, h3=3340.0, h4s=2110.0, eta_p=1.0, eta_t=1.0):
    """Ideal Rankine efficiency from four illustrative enthalpies (kJ/kg).

    Default values approximate a textbook 8 MPa / 480 C -> 8 kPa steam cycle.
    """
    h2 = h1 + (h2s - h1) / eta_p
    h4 = h3 - eta_t * (h3 - h4s)
    w_turb = h3 - h4
    w_pump = h2 - h1
    q_in = h3 - h2
    if q_in <= 0:
        raise ValueError("invalid cycle enthalpies")
    return (w_turb - w_pump) / q_in


def brayton_work_ratio(rp, gamma=1.4, t3_over_t1=5.0):
    """Back-work ratio = compressor work / turbine work (ideal)."""
    a = (gamma - 1.0) / gamma
    t2 = rp**a
    t4 = t3_over_t1 / rp**a
    return (t2 - 1.0) / (t3_over_t1 - t4)
```
