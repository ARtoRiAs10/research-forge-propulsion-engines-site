# Field calibration of a multibody simulation model of a forwarder operating in rough terrain

- Paper: [2612.38806](https://arxiv.org/abs/2612.38806v1)
- Authors: Arvid Fälldin, Sofi Nordström, Andreas Grönlund, Mikael Lundbäck, Håkan Grahn, Morgan Rossander, Erik Wallin, Viktor Wiberg, Tommy Löfstedt, Martin Servin
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2845
- Topics: Engine Control & ML

## Abstract

Field data offer a way to calibrate heavy-vehicle simulators when access to the machines and details of their design and control is limited. What those measurements reveal depends on which mechanisms dominate the vehicle response under different terrain, loading, and driving conditions. We develop a multibody simulation model of a forestry forwarder to predict vehicle motion and fuel consumption in rough terrain. We calibrate the model by staged Bayesian optimization using routinely logged signals from an open field dataset. The procedure splits calibration into lower-dimensional subproblems based on differences between speed-controlled and torque- or power-limited operation. At a comparable simulation budget, it achieves a lower validation loss than fitting all parameters simultaneously. On held-out on- and off-road runs, the relative mean absolute errors are 9% in driving speed and 12% in fuel consumption rate. Across the 51 min 9 s validation set, the net relative errors in the corresponding totals are 1.6% and 2.8%, respectively.

## Summary (pipeline, original wording)

- **Problem:** The procedure splits calibration into lower-dimensional subproblems based on differences between speed-controlled and torque- or power-limited operation.
- **Method:** We develop a multibody simulation model of a forestry forwarder to predict vehicle motion and fuel consumption in rough terrain.
- **Key result:** At a comparable simulation budget, it achieves a lower validation loss than fitting all parameters simultaneously.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.38806v1
- **Key numbers:**
  - 9 reported value (%) — On held-out on- and off-road runs, the relative mean absolute errors are 9% in driving speed and 12% in fuel consumption rate. (source: https://arxiv.org/abs/2612.38806v1)
  - 12 reported value (%) — On held-out on- and off-road runs, the relative mean absolute errors are 9% in driving speed and 12% in fuel consumption rate. (source: https://arxiv.org/abs/2612.38806v1)
  - 51 reported value — Across the 51 min 9 s validation set, the net relative errors in the corresponding totals are 1.6% and 2.8%, respectively. (source: https://arxiv.org/abs/2612.38806v1)
  - 9 reported value (s) — Across the 51 min 9 s validation set, the net relative errors in the corresponding totals are 1.6% and 2.8%, respectively. (source: https://arxiv.org/abs/2612.38806v1)
  - 1.6 reported value (%) — Across the 51 min 9 s validation set, the net relative errors in the corresponding totals are 1.6% and 2.8%, respectively. (source: https://arxiv.org/abs/2612.38806v1)
  - 2.8 reported value (%) — Across the 51 min 9 s validation set, the net relative errors in the corresponding totals are 1.6% and 2.8%, respectively. (source: https://arxiv.org/abs/2612.38806v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop a multibody simulation model of a forestry forwarder to predict vehicle motion and fuel consumption in rough terrain.; We calibrate the model by staged Bayesian optimization using routinely logged signals from an open field dataset.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `engine_map_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-38806/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-38806/index.md#reproduction-report)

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
