# Prototype: Flame Bifurcation, Flashback Margins, and NOx Scaling in a Swirl-Stabilized Hydrogen Aero-Engine Combustor

- Paper: [paper page](/research-forge-propulsion-engines-site/papers/2609-17600/index.md)
- Template: `mechanism_reduction`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# Flame Bifurcation, Flashback Margins, and NOx Scaling in a Swirl-Stabilized Hydrogen Aero-Engine Combustor

- **Paper:** [2609.17600](https://arxiv.org/abs/2609.17600v2)
- **Prototype template:** `mechanism_reduction` — Reaction-Mechanism Reduction
- **Generated:** 2026-12-21T06:50:59.855297+00:00

## What

Skeletal reduction of a toy first-order reaction network preserving ignition-delay trends; unit tests check limiting cases.

Pipeline summary of the paper (original wording, from the abstract only):

> This study investigates aerothermal holding mechanisms, flashback safety margins, and emission pathways in a dual-swirl combustor across equivalence ratios from 0.55 to 1.00.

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

- Toy Arrhenius reaction network with illustrative parameters.
- Constant-volume adiabatic batch reactor.
- Reduction preserves the slowest time scale in the tested range.


## Tool stack (domain)

Cantera, CoolProp, OpenFOAM, SciPy, PyTorch, pyomo

## Notices

- No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.
- Educational kinetics demonstration — not for safety analysis or energetic-material design.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_mass_conservation_and_nonnegativity():
    """Total mass A+B is conserved and species remain non-negative"""
    traj, _k1, _k2 = method.simulate_network(dt=0.0001, steps=500)
    totals = [a + b + c for a, b, c in traj]
    assert max(totals) - min(totals) < 1e-9
    assert all(a >= 0 and b >= 0 and c >= 0 for a, b, c in traj)


def test_qssa_limit_fast_intermediate():
    """When k2 >> k1 the reduced rate approaches k1 (rate-limiting first step)"""
    k_eff = method.qssa_effective_rate(0.1, 1000.0)
    assert abs(k_eff - 0.1) / 0.1 < 1e-3


def test_qssa_limit_slow_second_step():
    """When k2 << k1 the reduced rate approaches k2 (B accumulates then slowly decays)"""
    k_eff = method.qssa_effective_rate(1000.0, 0.1)
    assert abs(k_eff - 0.1) / 0.1 < 1e-3


def test_arrhenius_increases_with_temperature():
    """Arrhenius rate constant increases with temperature"""
    assert method.arrhenius(1200.0) > method.arrhenius(1000.0) > 0
    r = method.reduce_mechanism(1100.0)
    assert r["k_eff"] > 0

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
    r = method.reduce_mechanism(1000.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "qssa_effective_rate": {"mean": r["k_eff"], "std": 0.0, "n": 1, "deterministic": True, "aliases": ["effective rate", "reduced rate"], "evidence": "results/measurements.json"},
               "slow_step_rate": {"mean": r["k1"], "std": 0.0, "n": 1, "deterministic": True, "aliases": [], "evidence": "results/measurements.json"}},
           "properties": [{"name": "reduced_rate_bounded_by_slowest_step", "passed": 0 < r["k_eff"] <= min(r["k1"], r["k2"]) + 1e-12}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Flame Bifurcation, Flashback Margins, and NOx Scaling in a Swirl-Stabilized Hydrogen Aero-Engine Combustor

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2609.17600
- URL: https://arxiv.org/abs/2609.17600v2
- Version/date: 2026-11-01
- Report date: 2026-12-21T06:51:00.251912+00:00
- Prototype commit: 3a0d9be
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 0.55 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 1.0 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 0.895 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 3.42 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 28.01 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 1.85 (https://arxiv.org/abs/2609.17600v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_mass_conservation_and_nonnegativity | Total mass A+B is conserved and species remain non-negative | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_qssa_limit_fast_intermediate | When k2 >> k1 the reduced rate approaches k1 (rate-limiting first step) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_qssa_limit_slow_second_step | When k2 << k1 the reduced rate approaches k2 (B accumulates then slowly decays) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_arrhenius_increases_with_temperature | Arrhenius rate constant increases with temperature | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- No claim is currently in a failing/inconclusive state; out-of-scope claims are listed as NOT ATTEMPTED.

## 8. Experimental Environment

- OS: Linux 7.0.0-1013-oracle
- Python: 3.12.3
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=2
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.384 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/2609-17600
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

- prototype_path=/home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/2609-17600
- code_commit=3a0d9be
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Missing input: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

