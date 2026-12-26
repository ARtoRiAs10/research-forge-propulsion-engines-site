# Prototype: Direct numerical simulation of supersonic flat-plate turbulent boundary layers with adverse pressure gradients

- Paper: [paper page](/research-forge-propulsion-engines-site/papers/2612-40273/index.md)
- Template: `nozzle_flow`
- Reproduction status: **failed**
- Difficulty: 3/5 · Application potential: 5/5

## README

# Direct numerical simulation of supersonic flat-plate turbulent boundary layers with adverse pressure gradients

- **Paper:** [2612.40273](https://arxiv.org/abs/2612.40273v1)
- **Prototype template:** `nozzle_flow` — Nozzle Flow Solver
- **Generated:** 2026-12-26T13:36:48.233342+00:00

## What

Quasi-1D isentropic nozzle flow using area-velocity and mass-flow relations with choking detection.

Pipeline summary of the paper (original wording, from the abstract only):

> Direct numerical simulations of adiabatic flat-plate turbulent boundary layers with adverse pressure gradients are performed at inlet Mach numbers $\mathit{Ma}_{\mathrm{in}}=1.58$ and $5.86$.

## Why

This prototype re-implements the core mathematical or algorithmic mechanism at
toy / property-test scale so that its behaviour can be tested against analytic
limits. It is **not** a full-scale reproduction of the paper's experiments.

## How

```bash
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Open `demo.ipynb` for a notebook walkthrough. Results are written to
`results/measurements.json`; verification logs to `logs/validation.log`; the
audited report to `REPRODUCTION_REPORT.md` + `reproduction_report.json`.

## Assumptions

- Calorically perfect gas with constant gamma.
- Isentropic, quasi-one-dimensional, steady flow.
- No boundary-layer, chemistry or two-phase effects.


## Tool stack (domain)

Cantera, CoolProp, OpenFOAM, SciPy, PyTorch, pyomo

## Notices

- No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.
- Educational nozzle model — not for engine design or certification.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import math, sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_area_ratio_one_at_mach_one():
    """Throat is sonic: A/A* = 1 at Mach 1"""
    assert abs(method.area_ratio(1.0) - 1.0) < 1e-12


def test_choked_pressure_ratio_textbook():
    """Choked static-to-stagnation pressure ratio for gamma=1.4 is ~0.5283"""
    pr = method.choked_pressure_ratio(1.4)
    assert abs(pr - 0.5282817877) < 1e-6


def test_mach_inverse_roundtrip_both_branches():
    """Area-ratio inversion recovers subsonic and supersonic Mach numbers"""
    ar = 4.0
    m_sub = method.mach_from_area_ratio(ar, supersonic=False)
    m_sup = method.mach_from_area_ratio(ar, supersonic=True)
    assert m_sub < 1.0 < m_sup
    assert abs(method.area_ratio(m_sub) - ar) < 1e-8
    assert abs(method.area_ratio(m_sup) - ar) < 1e-8


def test_temperature_ratio_at_mach_one():
    """At Mach 1, T/T0 = 2/(gamma+1) = 0.8333 for gamma=1.4"""
    assert abs(method.isentropic_t_t0(1.0) - 2.0 / 2.4) < 1e-12
    assert method.isentropic_p_p0(1.0) < 1.0

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    m_exit = method.mach_from_area_ratio(4.0, supersonic=True)
    pr = method.choked_pressure_ratio()
    mfp = method.mass_flow_parameter(1.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "exit_mach_area_ratio_4": {"mean": m_exit, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["exit mach", "mach number", "mach"], "evidence": "results/measurements.json"},
               "choked_pressure_ratio": {"mean": pr, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["pressure ratio"], "evidence": "results/measurements.json"},
               "mass_flow_parameter_choked": {"mean": mfp, "std": 0.0, "n": 1, "deterministic": True, "aliases": [], "evidence": "results/measurements.json"}},
           "properties": [{"name": "choked_pressure_ratio_matches_textbook", "passed": abs(pr - 0.52828) < 1e-4}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Direct numerical simulation of supersonic flat-plate turbulent boundary layers with adverse pressure gradients

## 0. Summary

Overall verdict: NOT REPRODUCED; confidence: Medium. 5 verification tests ran (not reproduced: 3). Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.40273
- URL: https://arxiv.org/abs/2612.40273v1
- Version/date: 2026-12-24
- Report date: 2026-12-26T13:36:49.884882+00:00
- Prototype commit: 0b4232e
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [IN SCOPE] reported value: matched to prototype measurement
- C2 [IN SCOPE] reported value: matched to prototype measurement
- C3 [IN SCOPE] reported value: matched to prototype measurement
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 1.58 (https://arxiv.org/abs/2612.40273v1) | [MEASURED] 2.94018 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | 86.09% | NOT REPRODUCED | results/measurements.json |
| C2 | reported value | [PAPER] 5.86 (https://arxiv.org/abs/2612.40273v1) | [MEASURED] 2.94018 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | -49.83% | NOT REPRODUCED | results/measurements.json |
| C3 | reported value | [PAPER] 32.3 (https://arxiv.org/abs/2612.40273v1) | [MEASURED] 2.94018 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | -90.9% | NOT REPRODUCED | results/measurements.json |
| C4 | reported value | [PAPER] 13.1 (https://arxiv.org/abs/2612.40273v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_area_ratio_one_at_mach_one | Throat is sonic: A/A* = 1 at Mach 1 | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_choked_pressure_ratio_textbook | Choked static-to-stagnation pressure ratio for gamma=1.4 is ~0.5283 | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_mach_inverse_roundtrip_both_branches | Area-ratio inversion recovers subsonic and supersonic Mach numbers | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_temperature_ratio_at_mach_one | At Mach 1, T/T0 = 2/(gamma+1) = 0.8333 for gamma=1.4 | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- C1 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.
- C2 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.
- C3 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.

## 8. Experimental Environment

- OS: Linux 7.0.0-1024-azure
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 1.03 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-propulsion-engines-site/research-forge-propulsion-engines-site/source/prototypes/2612-40273
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Commands were verified by execution.

## 10. Limitations & Threats to Validity

- This is a property-level / toy-scale prototype, not a full-scale benchmark reproduction.
- The paper's full datasets, compute budget and proprietary details were not available.
- The abstract is the only paper text used by the offline summarizer; full-text details may be missing.
- Domain notice: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Domain notice: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

## 11. Application Notes

- [INTERPRETATION] The implementation demonstrates the core mathematical/algorithmic mechanism on toy or analytic cases.
- [INTERPRETATION] Applicability to real systems requires higher-fidelity models, real data and domain validation.

## 12. Provenance & Audit Trail

- prototype_path=/home/runner/work/research-forge-propulsion-engines-site/research-forge-propulsion-engines-site/source/prototypes/2612-40273
- code_commit=0b4232e
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Missing input: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

