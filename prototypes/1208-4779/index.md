# Prototype: Ignition Delay Times of Kerosene (Jet-A)/Air Mixtures

- Paper: [paper page](/research-forge-propulsion-engines-site/papers/1208-4779/index.md)
- Template: `ignition_delay`
- Reproduction status: **failed**
- Difficulty: 3/5 · Application potential: 3/5

## README

# Ignition Delay Times of Kerosene (Jet-A)/Air Mixtures

- **Paper:** [1208.4779](https://arxiv.org/abs/1208.4779v2)
- **Prototype template:** `ignition_delay` — Combustion Ignition-Delay Predictor
- **Generated:** 2026-12-21T06:51:00.271351+00:00

## What

Arrhenius ignition-delay predictor validated against limiting cases (monotonic in temperature, pressure scaling).

Pipeline summary of the paper (original wording, from the abstract only):

> Heating of shock tube at temperature of 150 C was used to prepare a homogeneous fuel mixture.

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

- Global single-step Arrhenius correlation with illustrative constants.
- Homogeneous constant-volume reactor.
- No low-temperature chemistry or heat-loss effects.


## Tool stack (domain)

Cantera, CoolProp, OpenFOAM, SciPy, PyTorch, pyomo

## Notices

- No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.
- Educational ignition-delay correlation — not for safety analysis or energetic-material design.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import math, sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_delay_decreases_with_temperature():
    """Ignition delay decreases monotonically as temperature rises"""
    values = [method.ignition_delay(T) for T in (900.0, 1100.0, 1300.0, 1600.0)]
    assert all(a > b for a, b in zip(values, values[1:]))


def test_pressure_scaling_exponent():
    """Doubling pressure at n=1 halves the ignition delay"""
    ratio = method.ignition_delay(1200.0, p_bar=20.0) / method.ignition_delay(1200.0, p_bar=10.0)
    assert abs(ratio - 0.5) < 1e-12


def test_positive_finite_and_arrhenius_slope():
    """Delay is positive/finite and recovers the prescribed activation energy"""
    t1, t2 = 1000.0, 1300.0
    tau1, tau2 = method.ignition_delay(t1), method.ignition_delay(t2)
    assert tau1 > 0 and math.isfinite(tau1)
    slope = method.apparent_activation_temperature(t1, t2, tau1, tau2)
    assert abs(slope - 120000.0 / method.R_GAS) < 1e-6


def test_invalid_inputs_raise():
    """Non-positive temperature/pressure are rejected"""
    for args in ((0.0, 10.0), (1000.0, 0.0)):
        try:
            method.ignition_delay(*args)
            assert False, "expected ValueError"
        except ValueError:
            pass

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
    tau = method.ignition_delay_ms(1200.0, p_bar=10.0)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "ignition_delay_ms_1200K_10bar": {"mean": tau, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["ignition delay", "ignition delay time"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "delay_positive_finite", "passed": tau > 0}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Ignition Delay Times of Kerosene (Jet-A)/Air Mixtures

## 0. Summary

Overall verdict: NOT REPRODUCED; confidence: Medium. 5 verification tests ran (not reproduced: 5). Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 1208.4779
- URL: https://arxiv.org/abs/1208.4779v2
- Version/date: 2014-03-17
- Report date: 2026-12-21T06:51:00.665026+00:00
- Prototype commit: 3a0d9be
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [IN SCOPE] reported value: matched to prototype measurement
- C3 [IN SCOPE] reported value: matched to prototype measurement
- C4 [IN SCOPE] reported value: matched to prototype measurement
- C5 [IN SCOPE] reported value: matched to prototype measurement
- C6 [IN SCOPE] reported value: matched to prototype measurement

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 150 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 309 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] 167.36 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | -45.84% | NOT REPRODUCED | results/measurements.json |
| C3 | reported value | [PAPER] 3.3922 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] 167.36 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | 4834% | NOT REPRODUCED | results/measurements.json |
| C4 | reported value | [PAPER] 10 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] 167.36 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | 1574% | NOT REPRODUCED | results/measurements.json |
| C5 | reported value | [PAPER] 20 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] 167.36 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | 736.8% | NOT REPRODUCED | results/measurements.json |
| C6 | reported value | [PAPER] 0.5 (https://arxiv.org/abs/1208.4779v2) | [MEASURED] 167.36 ± 0 (1 runs) | deterministic/analytic: relative error <= 1e-6 (paper gives no uncertainty) | 3.337e+04% | NOT REPRODUCED | results/measurements.json |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_delay_decreases_with_temperature | Ignition delay decreases monotonically as temperature rises | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_pressure_scaling_exponent | Doubling pressure at n=1 halves the ignition delay | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_positive_finite_and_arrhenius_slope | Delay is positive/finite and recovers the prescribed activation energy | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_invalid_inputs_raise | Non-positive temperature/pressure are rejected | PASS | PYTHONPATH=src python -m pytest tests -q |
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
- C4 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.
- C5 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.
- C6 (NOT REPRODUCED): Outside pre-declared tolerance.. Candidate causes: (1) toy prototype does not implement the full-scale benchmark; (2) paper reports empirical metrics on data/compute not available here; (3) abstract-level extraction may omit details. None were tuned toward the target.

## 8. Experimental Environment

- OS: Linux 7.0.0-1013-oracle
- Python: 3.12.3
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=2
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.381 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/1208-4779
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

- prototype_path=/home/ubuntu/main_GA/research/domains/propulsion-engines/prototypes/1208-4779
- code_commit=3a0d9be
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Missing input: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

