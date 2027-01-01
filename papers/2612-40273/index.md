# Direct numerical simulation of supersonic flat-plate turbulent boundary layers with adverse pressure gradients

- Paper: [2612.40273](https://arxiv.org/abs/2612.40273v1)
- Authors: Ruixin Li, Fuzhou Lyu, Lihao Zhao, Chunxiao Xu
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.3010
- Topics: ICE & Hybrid Powertrains

## Abstract

Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$. For the higher Mach number, a characteristic-based reverse-design method is proposed for the external compression field and coupled with compressible equivalent boundary-layer inflow and characteristic relaxation at the upper boundary. At comparable kinematic pressure-gradient strengths, the lower-Mach-number layer thickens downstream, whereas the higher-Mach-number layer contracts by $32.3\%$, with the sonic line moving towards the wall as the Reynolds numbers increase. Mean streamlines descend more steeply than the contracting edge, so that fluid continues to enter the layer. Under nearly isentropic compression, the density rise accompanying modest external deceleration more than offsets the thickening associated with this influx. Despite the contraction, the kinematic shape factor remains nearly constant and the outer velocity defect retains streamwise self-similarity. A local hybrid stress scale incorporating the pressure gradient collapses the peak Reynolds shear stresses across Mach numbers. Owing to the near balance between outward heat transport and inward shear work, the corresponding shear-work scale likewise collapses the outer turbulent heat-flux profiles. At the wall, the skin-friction coefficient rises by $13.1\%$ as the wall-to-edge density ratio increases, while a compressible Renard--Deck decomposition shows that turbulent production, increasingly shifted towards the outer layer, becomes the primary dynamical contributor to skin friction under strong adverse pressure gradients. Strong adverse-pressure-gradient compression preserves the nearly quadratic mean velocity--temperature relation while depressing the adiabatic recovery factor below its zero-pressure-gradient value.

## Summary (pipeline, original wording)

- **Problem:** Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$.
- **Method:** For the higher Mach number, a characteristic-based reverse-design method is proposed for the external compression field and coupled with compressible equivalent boundary-layer inflow and characteristic relaxation at the upper boundary.
- **Key result:** Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Despite the contraction, the kinematic shape factor remains nearly constant and the outer velocity defect retains streamwise self-similarity.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathit{Ma}_{\mathrm{in}}=1.58$; $5.86$; $32.3\%$
- **Source:** https://arxiv.org/abs/2612.40273v1
- **Key numbers:**
  - 1.58 reported value — Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$. (source: https://arxiv.org/abs/2612.40273v1)
  - 5.86 reported value — Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$. (source: https://arxiv.org/abs/2612.40273v1)
  - 32.3 reported value — At comparable kinematic pressure-gradient strengths, the lower-Mach-number layer thickens downstream, whereas the higher-Mach-number layer contracts by $32.3\%$, with the sonic line moving towards the (source: https://arxiv.org/abs/2612.40273v1)
  - 13.1 reported value — At the wall, the skin-friction coefficient rises by $13.1\%$ as the wall-to-edge density ratio increases, while a compressible Renard--Deck decomposition shows that turbulent production, increasingly  (source: https://arxiv.org/abs/2612.40273v1)

## Buildability

- Method family: nozzle_flow
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nozzle_flow)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (nozzle_flow); +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: At comparable kinematic pressure-gradient strengths, the lower-Mach-number layer thickens downstream, whereas the higher-Mach-number layer contracts by $32.3\%$, with the sonic line moving towards the wall as the Reynold; At the wall, the skin-friction coefficient rises by $13.1\%$ as the wall-to-edge density ratio increases, while a compressible Renard--Deck decomposition shows that turbulent production, increasingly shifted towards the 
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template nozzle_flow
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **failed** · Template: `nozzle_flow`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-40273/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-40273/index.md#reproduction-report)

```python
"""Quasi-1D isentropic nozzle flow with area-velocity and choking relations.
Educational model only — not for engine design or certification.
"""
from __future__ import annotations
import math


def isentropic_t_t0(mach, gamma=1.4):
    return 1.0 / (1.0 + 0.5 * (gamma - 1.0) * mach * mach)


def isentropic_p_p0(mach, gamma=1.4):
    return isentropic_t_t0(mach, gamma) ** (gamma / (gamma - 1.0))


def area_ratio(mach, gamma=1.4):
    """A/A* from Mach number."""
    if mach <= 0:
        raise ValueError("Mach must be positive")
    term = (2.0 / (gamma + 1.0)) * (1.0 + 0.5 * (gamma - 1.0) * mach * mach)
    return (1.0 / mach) * term ** ((gamma + 1.0) / (2.0 * (gamma - 1.0)))


def mach_from_area_ratio(ar, gamma=1.4, supersonic=False):
    """Invert A/A* by bisection on the chosen branch."""
    if ar < 1.0:
        raise ValueError("area ratio must be >= 1")
    lo, hi = (1.0, 50.0) if supersonic else (1e-4, 1.0)
    for _ in range(200):
        mid = 0.5 * (lo + hi)
        val = area_ratio(mid, gamma)
        if abs(val - ar) < 1e-12:
            return mid
        if supersonic:
            if val < ar:
                lo = mid
            else:
                hi = mid
        else:
            if val < ar:
                hi = mid
            else:
                lo = mid
    return 0.5 * (lo + hi)


def mass_flow_parameter(mach, gamma=1.4):
    """mdot*sqrt(R*T0)/(A*P0) (dimensionless)."""
    return math.sqrt(gamma) * mach * (1.0 + 0.5 * (gamma - 1.0) * mach * mach) ** (
        -(gamma + 1.0) / (2.0 * (gamma - 1.0))
    )


def choked_pressure_ratio(gamma=1.4):
    return (2.0 / (gamma + 1.0)) ** (gamma / (gamma - 1.0))
```
