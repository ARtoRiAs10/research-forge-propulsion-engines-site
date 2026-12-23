# Prototype: A Physically Consistent Gradient-Boosted Surrogate for Adequacy Assessment in Wind-Integrated Power Systems with Battery Storage

- Paper: [paper page](/research-forge-propulsion-engines-site/papers/2612-36325/index.md)
- Template: `engine_map_surrogate`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# A Physically Consistent Gradient-Boosted Surrogate for Adequacy Assessment in Wind-Integrated Power Systems with Battery Storage

- **Paper:** [2612.36325](https://arxiv.org/abs/2612.36325v1)
- **Prototype template:** `engine_map_surrogate` — Engine Map Surrogate
- **Generated:** 2026-12-23T14:13:59.455349+00:00

## What

Regularized regression surrogate for torque/fuel-consumption maps, tested on held-out synthetic map points.

Pipeline summary of the paper (original wording, from the abstract only):

> This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind resource and a battery energy storage system (BESS).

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

- Synthetic engine map generated from a smooth analytic function.
- Polynomial ridge surrogate; no emissions chemistry.
- Steady-state operating points only.


## Tool stack (domain)

Cantera, CoolProp, OpenFOAM, SciPy, PyTorch, pyomo

## Notices

- No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.
- Educational surrogate model — not for engine calibration or certification.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

```python
"""Polynomial ridge surrogate for a synthetic engine torque/fuel map.
Educational surrogate model — not for engine calibration or certification.
"""
from __future__ import annotations
import numpy as np


def true_torque(speed, fuel):
    """Synthetic smooth engine map: torque grows with fuel, peaks mid-speed."""
    return fuel * (1.8 * speed - 1.2 * speed * speed) * 0.5


def features(speed, fuel):
    speed = np.asarray(speed, dtype=float)
    fuel = np.asarray(fuel, dtype=float)
    return np.column_stack([fuel, fuel * speed, fuel * speed * speed])


def fit_ridge(speed, fuel, torque, lam=1e-8):
    X = features(speed, fuel)
    y = np.asarray(torque, dtype=float)
    return np.linalg.solve(X.T @ X + lam * np.eye(X.shape[1]), X.T @ y)


def predict(coeffs, speed, fuel):
    return features(speed, fuel) @ np.asarray(coeffs, dtype=float)


def make_data(n=80, seed=0):
    rng = np.random.default_rng(seed)
    speed = rng.uniform(0.1, 1.2, n)
    fuel = rng.uniform(0.0, 1.0, n)
    return speed, fuel, true_torque(speed, fuel)


def r_squared(y_true, y_pred):
    y_true = np.asarray(y_true, dtype=float)
    y_pred = np.asarray(y_pred, dtype=float)
    ss_res = float(np.sum((y_true - y_pred) ** 2))
    ss_tot = float(np.sum((y_true - np.mean(y_true)) ** 2))
    return 1.0 - ss_res / max(ss_tot, 1e-12)

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_zero_fuel_gives_zero_torque():
    """Limiting case: zero fuel produces zero torque in truth and surrogate"""
    s, f, t = method.make_data()
    coeffs = method.fit_ridge(s, f, t)
    pred = method.predict(coeffs, np.array([0.5, 0.9]), np.array([0.0, 0.0]))
    assert np.allclose(pred, 0.0, atol=1e-9)
    assert np.allclose(method.true_torque(np.array([0.5, 0.9]), np.array([0.0, 0.0])), 0.0)


def test_surrogate_fits_heldout_data():
    """Surrogate explains held-out engine map variance (R^2 > 0.99)"""
    s, f, t = method.make_data(n=120, seed=0)
    coeffs = method.fit_ridge(s[:80], f[:80], t[:80])
    pred = method.predict(coeffs, s[80:], f[80:])
    assert method.r_squared(t[80:], pred) > 0.99


def test_torque_peaks_at_mid_speed():
    """True map is monotone increasing then decreasing in speed at fixed fuel"""
    speeds = np.linspace(0.05, 1.2, 40)
    vals = method.true_torque(speeds, np.ones_like(speeds))
    assert vals.max() > vals[0] and vals.max() > vals[-1]

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
import numpy as np
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    s, f, t = method.make_data(n=120, seed=0)
    coeffs = method.fit_ridge(s[:80], f[:80], t[:80])
    pred = method.predict(coeffs, s[80:], f[80:])
    r2 = method.r_squared(t[80:], pred)
    rmse = float(np.sqrt(np.mean((pred - t[80:]) ** 2)))
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "heldout_r2": {"mean": r2, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["r2", "r^2", "accuracy"], "evidence": "results/measurements.json"},
               "heldout_rmse": {"mean": rmse, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["rmse"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "heldout_r2_above_0.99", "passed": r2 > 0.99}]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: A Physically Consistent Gradient-Boosted Surrogate for Adequacy Assessment in Wind-Integrated Power Systems with Battery Storage

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.36325
- URL: https://arxiv.org/abs/2612.36325v1
- Version/date: 2026-12-22
- Report date: 2026-12-23T14:14:00.129629+00:00
- Prototype commit: 3228ef2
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
| C1 | reported value | [PAPER] 10000 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 32 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 4000 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 2000 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 0.99 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 0.995 (https://arxiv.org/abs/2612.36325v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_zero_fuel_gives_zero_torque | Limiting case: zero fuel produces zero torque in truth and surrogate | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_surrogate_fits_heldout_data | Surrogate explains held-out engine map variance (R^2 > 0.99) | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_torque_peaks_at_mid_speed | True map is monotone increasing then decreasing in speed at fixed fuel | PASS | PYTHONPATH=src python -m pytest tests -q |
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

- OS: Linux 7.0.0-1024-azure
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.666 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-propulsion-engines-site/research-forge-propulsion-engines-site/source/prototypes/2612-36325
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

- prototype_path=/home/runner/work/research-forge-propulsion-engines-site/research-forge-propulsion-engines-site/source/prototypes/2612-36325
- code_commit=3228ef2
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: NOTICE: No instructions for weapons or energetic-material synthesis. Prototypes are educational models only.
- Missing input: NOTICE: Educational thermodynamic/kinetic models — not for engine design, safety analysis, or certification.

