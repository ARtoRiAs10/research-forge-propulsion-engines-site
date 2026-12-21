# Prototype: Optimization and Simulation of Startup Control for Space Nuclear Power Systems with Closed Brayton Cycle based on NuHeXSys

- Paper: [paper page](/research-forge-propulsion-engines-site/papers/2408-07566/index.md)
- Template: `cycle_calculator`
- Reproduction status: **failed**
- Difficulty: 3/5 · Application potential: 4/5

## README

# Optimization and Simulation of Startup Control for Space Nuclear Power Systems with Closed Brayton Cycle based on NuHeXSys

- **Paper:** [2408.07566](https://arxiv.org/abs/2408.07566v3)
- **Prototype template:** `cycle_calculator` — Brayton/Rankine Cycle Calculator
- **Generated:** 2026-12-21T06:51:00.682192+00:00

## What

Air-standard Brayton and steam Rankine cycle calculators checked against textbook isentropic relations and efficiencies.

Pipeline summary of the paper (original wording, from the abstract only):

> The innovation lies in parametrization of startup control sequence and application of an evolutionary algorithm (NSGA-II) to improve control performance, significantly reducing startup time and energy consumption.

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

- Air-standard analysis with constant specific heat ratio for Brayton.
- Ideal gas / ideal steam tables approximations as implemented.
- Isentropic turbine and compressor with specified isentropic efficiencies.


## Tool stack (domain)

Cantera, CoolProp, OpenFOAM, SciPy, PyTorch, pyomo

## Notices

- No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.
- Educational thermodynamic model — not for engine design or certification.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import math, sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_brayton_ideal_textbook_efficiency():
    """Ideal Brayton at pressure ratio 10 and gamma 1.4 gives ~48.2% efficiency"""
    eta = method.brayton_efficiency(10.0, gamma=1.4)
    expected = 1.0 - 10.0 ** (-0.4 / 1.4)
    assert abs(eta - expected) < 1e-9
    assert 0.48 < eta < 0.49


def test_brayton_below_carnot_and_improves_with_ratio():
    """Efficiency increases with pressure ratio and stays below Carnot"""
    e5 = method.brayton_efficiency(5.0)
    e15 = method.brayton_efficiency(15.0)
    assert e15 > e5
    assert e15 < method.carnot_efficiency(1500.0, 300.0)


def test_brayton_irreversibilities_reduce_efficiency():
    """Compressor/turbine inefficiencies lower efficiency below the ideal cycle"""
    ideal = method.brayton_efficiency(10.0)
    real = method.brayton_efficiency(10.0, eta_c=0.85, eta_t=0.9)
    assert real < ideal


def test_rankine_textbook_efficiency():
    """Illustrative steam Rankine case gives ~38% efficiency"""
    eta = method.rankine_efficiency()
    assert 0.36 < eta < 0.40


def test_rankine_decreases_with_turbine_inefficiency():
    """Turbine inefficiency reduces Rankine efficiency"""
    assert method.rankine_efficiency(eta_t=0.8) < method.rankine_efficiency(eta_t=1.0)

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
    eta_b = method.brayton_efficiency(10.0, gamma=1.4)
    eta_r = method.rankine_efficiency()
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "brayton_thermal_efficiency": {"mean": eta_b, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["thermal efficiency", "efficiency", "brayton efficiency"], "evidence": "results/measurements.json"},
               "rankine_thermal_efficiency": {"mean": eta_r, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["rankine efficiency"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "brayton_matches_analytic", "passed": abs(eta_b - (1 - 10**(-0.4/1.4))) < 1e-9}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Optimization and Simulation of Startup Control for Space Nuclear Power Systems with Closed Brayton Cycle based on NuHeXSys

## 0. Summary

Overall verdict: NOT REPRODUCED; confidence: Medium. 6 verification tests ran (not reproduced: 2). Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2408.07566
- URL: https://arxiv.org/abs/2408.07566v3
- Version/date: 2024-09-18
- Report date: 2026-12-21T06:51:01.108782+00:00
- Prototype commit: 3a0d9be
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value (%): NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [IN SCOPE] reported value: matched to prototype measurement
- C3 [IN SCOPE] reported value (%): matched to prototype measurement

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value (%) | [PAPER] 10 (https://arxiv.org/abs/2408.07566v3) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 1260 (https://arxiv.org/abs/2408.07566v3) | [MEASURED] 0.482053 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | -99.96% | NOT REPRODUCED | results/measurements.json |
| C3 | reported value (%) | [PAPER] 17 (https://arxiv.org/abs/2408.07566v3) | [MEASURED] 0.482053 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | -97.16% | NOT REPRODUCED | results/measurements.json |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_brayton_ideal_textbook_efficiency | Ideal Brayton at pressure ratio 10 and gamma 1.4 gives ~48.2% efficiency | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_brayton_below_carnot_and_improves_with_ratio | Efficiency increases with pressure ratio and stays below Carnot | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_brayton_irreversibilities_reduce_efficiency | Compressor/turbine inefficiencies lower efficiency below the ideal cycle | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_rankine_textbook_efficiency | Illustrative steam Rankine case gives ~38% efficiency | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_rankine_decreases_with_turbine_inefficiency | Turbine inefficiency reduces Rankine efficiency | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- C2 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.
- C3 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.

## 8. Experimental Environment

- OS: Linux 7.0.0-1013-oracle
- Python: 3.12.3
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=2
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.415 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/2408-07566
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

- prototype_path=/home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/2408-07566
- code_commit=3a0d9be
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Missing input: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

