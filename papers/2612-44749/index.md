# "Negative Temperature Coefficient" Behavior in Hypergolic Bipropellant Combustion for Orbit-Maneuvering Rocket Engines: The Critical Role of Liquid-Phase Reactions

- Paper: [2612.44749](https://arxiv.org/abs/2612.44749v1)
- Authors: Haoyu Ding, Peng Zhang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2988
- Topics: Rocket & Jet Propulsion, ICE & Hybrid Powertrains, Heat Transfer, Combustion & Chemical Kinetics

## Abstract

In bipropellant hypergolic rocket engines for orbit maneuvering, combustion efficiency and specific impulse often exhibit a "negative temperature coefficient" behavior, decreasing as propellant temperature increases in a certain range. This phenomenon was reported before in the literature but remains to be physically interpreted. Employing a three-dimensional RANS simulation solver for Eulerian-Lagrangian spray combustion with liquid-phase reactions, the present study successfully reproduced and interpreted the phenomenon from the multi-stage combustion perspective, particularly revealing the critical role of liquid-phase reactions. In general, increasing the temperature of the propellants would promote their combustion. Still, increasing the temperature of the volatile oxidizer propellant enhances the liquid-phase reaction rate, thereby substantially promoting its vaporization. Consequently, the oxidizer propellant does not have sufficient penetration downstream to mix and react with the fuel propellant injected toward the combustor wall for cooling, resulting in reduced combustion completeness and, accordingly, reduced combustion efficiency and specific impulse. To substantiate these insights and validate the proposed theoretical guidance, we conducted parametric studies of various injection strategies and performed LES on representative test cases.

## Summary (pipeline, original wording)

- **Problem:** In bipropellant hypergolic rocket engines for orbit maneuvering, combustion efficiency and specific impulse often exhibit a "negative temperature coefficient" behavior, decreasing as propellant temperature increases in a certain range.
- **Method:** This phenomenon was reported before in the literature but remains to be physically interpreted.
- **Key result:** In bipropellant hypergolic rocket engines for orbit maneuvering, combustion efficiency and specific impulse often exhibit a "negative temperature coefficient" behavior, decreasing as propellant temperature increases in a certain range.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** This phenomenon was reported before in the literature but remains to be physically interpreted.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44749v1

## Buildability

- Method family: nozzle_flow
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (nozzle_flow); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (nozzle_flow); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Still, increasing the temperature of the volatile oxidizer propellant enhances the liquid-phase reaction rate, thereby substantially promoting its vaporization.; To substantiate these insights and validate the proposed theoretical guidance, we conducted parametric studies of various injection strategies and performed LES on representative test cases.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template nozzle_flow
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `nozzle_flow`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-44749/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-44749/index.md#reproduction-report)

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
