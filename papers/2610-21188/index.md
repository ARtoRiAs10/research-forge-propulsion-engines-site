# Sensor Diagnosis for Fuel and Emissions Monitoring in Heavy-Duty Diesel Vehicles

- Paper: [2610.21188](https://arxiv.org/abs/2610.21188v1)
- Authors: Tejas Dahiya, Saurabh Kumar Gupta
- Published: 2026-10-15 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.1471
- Topics: ICE & Hybrid Powertrains, Combustion & Chemical Kinetics

## Abstract

Faulty sensor readings can distort estimates of fuel use and carbon dioxide emissions from diesel engines. We evaluate two procedures that use relationships learned from healthy measurements to diagnose faults and guide fuel correction. The diagnosis procedure tests whether replacing a suspected faulty reading with an estimated healthy value helps a model predict another sensor's recorded reading more accurately. It then predicts the fault type and decides whether to report the diagnosis. We evaluate five synthetic fault types on 217 steady-state operating points from a heavy-duty diesel engine, excluding all measurements at selected engine speeds from training. Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. The fuel correction procedure uses a different sensor-selection rule at individual operating points, testing how each replacement changes the largest prediction error across all six sensors. Fuel correction requires a fault alarm and engine speed and torque close to the training conditions. A fuel reading is replaced only when its replacement reduces the largest prediction error sufficiently more than replacements for the other sensors. Assuming faults in 1% of one-hour scenarios, equally likely sensors and fault types, and equal time at each measured condition, selected fuel corrections reduce mean absolute error in calculated combustion CO2 by 83.8%. On this engine map, learned relationships support complete sensor diagnoses and fuel corrections that improve emissions accounting while preserving unaffected readings.

## Summary (pipeline, original wording)

- **Problem:** Faulty sensor readings can distort estimates of fuel use and carbon dioxide emissions from diesel engines.
- **Method:** We evaluate two procedures that use relationships learned from healthy measurements to diagnose faults and guide fuel correction.
- **Key result:** We evaluate five synthetic fault types on 217 steady-state operating points from a heavy-duty diesel engine, excluding all measurements at selected engine speeds from training.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2610.21188v1
- **Key numbers:**
  - 217 reported value — We evaluate five synthetic fault types on 217 steady-state operating points from a heavy-duty diesel engine, excluding all measurements at selected engine speeds from training. (source: https://arxiv.org/abs/2610.21188v1)
  - 31 reported value — Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. (source: https://arxiv.org/abs/2610.21188v1)
  - 500 reported value — Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. (source: https://arxiv.org/abs/2610.21188v1)
  - 20 reported value — Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. (source: https://arxiv.org/abs/2610.21188v1)
  - 77.3 reported value (%) — Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. (source: https://arxiv.org/abs/2610.21188v1)
  - 92.1 reported value (%) — Across 31,500 fault-injected groups of 20 operating points, it issues diagnoses for 77.3% of groups, with 92.1% of diagnoses issued on these groups correct. (source: https://arxiv.org/abs/2610.21188v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We evaluate two procedures that use relationships learned from healthy measurements to diagnose faults and guide fuel correction.; It then predicts the fault type and decides whether to report the diagnosis.; We evaluate five synthetic fault types on 217 steady-state operating points from a heavy-duty diesel engine, excluding all measurements at selected engine speeds from training.; Assuming faults in 1% of one-hour scenarios, equally likely sensors and fault types, and equal time at each measured condition, selected fuel corrections reduce mean absolute error in calculated combustion CO2 by 83.8%.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `engine_map_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2610-21188/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2610-21188/index.md#reproduction-report)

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
