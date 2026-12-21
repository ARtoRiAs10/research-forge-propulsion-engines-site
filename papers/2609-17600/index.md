# Flame Bifurcation, Flashback Margins, and NOx Scaling in a Swirl-Stabilized Hydrogen Aero-Engine Combustor

- Paper: [2609.17600](https://arxiv.org/abs/2609.17600v2)
- Authors: Prashant Suresh Kamble
- Published: 2026-09-13 · Venue: Open Transport 1(1), 20260033 (2026)
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.1219
- Topics: Combustion & Chemical Kinetics, ICE & Hybrid Powertrains, Fuel Cells & Hydrogen, Rocket & Jet Propulsion

## Abstract

Burning neat hydrogen in aircraft turbines eliminates carbon emissions, yet rapid reaction rates trigger nozzle flashback hazards and high nitrogen oxide emissions across flight throttles. This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00. Three-dimensional simulations combine curvature-corrected shear-stress transport turbulence closure, dual-rate finite-rate and eddy-dissipation chemical kinetics, and discrete ordinates radiation, validated against experimental laser benchmarks using ASME grid standards. Advancing engine throttle triggers a topological flame bifurcation from a faceplate-attached M-flame at lean idle to a lifted V-flame above equivalence ratio 0.895, while wall flashback safety indices consistently exceed 3.42. Nitric oxide emissions transition from water-chaperoned nitrous oxide intermediate reactions at lean idle (28.01 ppm, EINOx = 1.85 g/kg), scaling to 319.21 ppm (EINOx = 35.40 g/kg) at takeoff under thermal Zeldovich dominance, governed by a power-law exponent of 4.92. These findings deliver validated operability limits and establish an accessible workstation-based screening methodology for practical zero-carbon aero-engine combustor development.

## Summary (pipeline, original wording)

- **Problem:** Burning neat hydrogen in aircraft turbines eliminates carbon emissions, yet rapid reaction rates trigger nozzle flashback hazards and high nitrogen oxide emissions across flight throttles.
- **Method:** This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00.
- **Key result:** This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2609.17600v2
- **Key numbers:**
  - 0.55 reported value — This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00. (source: https://arxiv.org/abs/2609.17600v2)
  - 1.0 reported value — This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00. (source: https://arxiv.org/abs/2609.17600v2)
  - 0.895 reported value — Advancing engine throttle triggers a topological flame bifurcation from a faceplate-attached M-flame at lean idle to a lifted V-flame above equivalence ratio 0.895, while wall flashback safety indices (source: https://arxiv.org/abs/2609.17600v2)
  - 3.42 reported value — Advancing engine throttle triggers a topological flame bifurcation from a faceplate-attached M-flame at lean idle to a lifted V-flame above equivalence ratio 0.895, while wall flashback safety indices (source: https://arxiv.org/abs/2609.17600v2)
  - 28.01 reported value — Nitric oxide emissions transition from water-chaperoned nitrous oxide intermediate reactions at lean idle (28.01 ppm, EINOx = 1.85 g/kg), scaling to 319.21 ppm (EINOx = 35.40 g/kg) at takeoff under th (source: https://arxiv.org/abs/2609.17600v2)
  - 1.85 reported value — Nitric oxide emissions transition from water-chaperoned nitrous oxide intermediate reactions at lean idle (28.01 ppm, EINOx = 1.85 g/kg), scaling to 319.21 ppm (EINOx = 35.40 g/kg) at takeoff under th (source: https://arxiv.org/abs/2609.17600v2)

## Buildability

- Method family: mechanism_reduction
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (mechanism_reduction)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (mechanism_reduction); +1: practical cues: benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Nitric oxide emissions transition from water-chaperoned nitrous oxide intermediate reactions at lean idle (28.01 ppm, EINOx = 1.85 g/kg), scaling to 319.21 ppm (EINOx = 35.40 g/kg) at takeoff under thermal Zeldovich domi
- Inputs: paper abstract and metadata; toy/synthetic inputs per template mechanism_reduction
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `mechanism_reduction`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2609-17600/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2609-17600/index.md#reproduction-report)

```python
"""Skeletal reduction of a toy consecutive first-order Arrhenius reaction network.
Educational kinetics demonstration — not for safety analysis or energetic-material design.
"""
from __future__ import annotations
import math

R_GAS = 8.314  # J/mol/K


def arrhenius(T, A=1e6, Ea=60000.0):
    return A * math.exp(-Ea / (R_GAS * T))


def simulate_network(T=1000.0, k1=None, k2=None, y0=(1.0, 0.0), dt=0.01, steps=1000):
    """Integrate A -> B -> C with rates k1 and k2 using explicit Euler."""
    k1 = arrhenius(T, 1e6, 60000.0) if k1 is None else k1
    k2 = arrhenius(T, 1e8, 90000.0) if k2 is None else k2
    A, B = float(y0[0]), float(y0[1])
    C = 1.0 - A - B
    out = [(A, B, C)]
    for _ in range(steps):
        dA = -k1 * A
        dB = k1 * A - k2 * B
        dC = k2 * B
        A = max(0.0, A + dt * dA)
        B = max(0.0, B + dt * dB)
        C = max(0.0, C + dt * dC)
        out.append((A, B, C))
    return out, k1, k2


def qssa_effective_rate(k1, k2):
    """Quasi-steady-state reduction for intermediate B: A decays at k1*k2/(k1+k2)."""
    return k1 * k2 / (k1 + k2)


def reduce_mechanism(T, k1=None, k2=None):
    """Return effective first-order rate for A using the QSSA reduction."""
    k1 = arrhenius(T, 1e6, 60000.0) if k1 is None else k1
    k2 = arrhenius(T, 1e8, 90000.0) if k2 is None else k2
    return {"k1": k1, "k2": k2, "k_eff": qssa_effective_rate(k1, k2), "method": "QSSA"}
```
