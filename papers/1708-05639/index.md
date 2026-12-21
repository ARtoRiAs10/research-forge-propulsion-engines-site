# Vortex rings from notched nozzles

- Paper: [1708.05639](https://arxiv.org/abs/1708.05639v1)
- Authors: Trung Bao Le, Fotis Sotiropoulos
- Published: 2017-08-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.0360
- Topics: Rocket & Jet Propulsion, ICE & Hybrid Powertrains

## Abstract

The formation of a vortex ring from a piston/nozzle apparatus depends on the nozzle exit's shape. Here we study the formation mechanism and the evolution of asymmetrical rings from notched nozzles using direct numerical simulations. Three types of nozzle are used: i) V-notched; ii) A-notched and iii)W-notched nozzles. The results show that a distinct main vortex ring is formed following the shape of nozzle exit at initial formation time. However entrainment from the surrounding ambient fluid through the trough locations creates pairs of streamwise structure after the piston stops. This structure connects to the leading vortex ring at the trough position and propagates toward the nozzle's centerline. The special topology of the leading ring is augmented by the circumferential flow, which is split into smaller portions around the circumference. This flow drives the evolution of the ring at the later stage; excite instability growth during the flow evolution. The streamwise vortex tubes finally collide at the centerline of the nozzle and induce vortex reconnection at the end of the formation. This formation process is consistent in all examined cases, which suggests that it might be applicable for more complex nozzle cases.

## Summary (pipeline, original wording)

- **Problem:** Here we study the formation mechanism and the evolution of asymmetrical rings from notched nozzles using direct numerical simulations.
- **Method:** Here we study the formation mechanism and the evolution of asymmetrical rings from notched nozzles using direct numerical simulations.
- **Key result:** This formation process is consistent in all examined cases, which suggests that it might be applicable for more complex nozzle cases.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However entrainment from the surrounding ambient fluid through the trough locations creates pairs of streamwise structure after the piston stops.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1708.05639v1

## Buildability

- Method family: nozzle_flow
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nozzle_flow); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (nozzle_flow)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we study the formation mechanism and the evolution of asymmetrical rings from notched nozzles using direct numerical simulations.; The special topology of the leading ring is augmented by the circumferential flow, which is split into smaller portions around the circumference.; The streamwise vortex tubes finally collide at the centerline of the nozzle and induce vortex reconnection at the end of the formation.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template nozzle_flow
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `nozzle_flow`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/1708-05639/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/1708-05639/index.md#reproduction-report)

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
