# A massive MIMO-based CSI Dataset for Wireless UE Tracking

- Paper: [2612.40084](https://arxiv.org/abs/2612.40084v1)
- Authors: Luisa Schuhmacher, Georgios Mystriotis, Robbert Beerten, Achiel Colpaert, Qing Zhang, Hazem Sallouha Sofie Pollin
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #20 · Score: 0.3127
- Topics: Engine Control & ML

## Abstract

Channel State Information (CSI) obtained from massive Multiple-Input Multiple-Output (MIMO) systems has emerged as a valuable source of information for localization, tracking, and wireless sensing applications. Recent advances in machine learning have increased the demand for realistic and accurately labeled CSI datasets that enable the development and benchmarking of data-driven tracking algorithms. This paper presents a new massive MIMO CSI dataset for User Equipment (UE) tracking collected using the 64-antenna KU Leuven massive MIMO testbed and a motion-capture system providing accurate ground-truth positions. The dataset comprises measurements in three indoor room layouts with varying obstruction levels and includes static, robotic, human-carried, and multi-user scenarios. Mobile measurements contain both structured robot trajectories and natural human movement patterns with varying speeds. Each experiment is repeated three times to facilitate reproducible evaluation and robustness analysis. In total, the dataset contains over 45 minutes of synchronized CSI and position measurements. The combination of controlled obstacle layouts, multiple UE types, multi-user experiments, and motion-capture ground truth makes the dataset a valuable benchmark for CSI-based localization, tracking, sensing, and machine learning research.

## Summary (pipeline, original wording)

- **Problem:** Channel State Information (CSI) obtained from massive Multiple-Input Multiple-Output (MIMO) systems has emerged as a valuable source of information for localization, tracking, and wireless sensing applications.
- **Method:** This paper presents a new massive MIMO CSI dataset for User Equipment (UE) tracking collected using the 64-antenna KU Leuven massive MIMO testbed and a motion-capture system providing accurate ground-truth positions.
- **Key result:** Recent advances in machine learning have increased the demand for realistic and accurately labeled CSI datasets that enable the development and benchmarking of data-driven tracking algorithms.
- **Claimed novelty:** This paper presents a new massive MIMO CSI dataset for User Equipment (UE) tracking collected using the 64-antenna KU Leuven massive MIMO testbed and a motion-capture system providing accurate ground-truth positions.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** CSI, The
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40084v1
- **Key numbers:**
  - 64 reported value — This paper presents a new massive MIMO CSI dataset for User Equipment (UE) tracking collected using the 64-antenna KU Leuven massive MIMO testbed and a motion-capture system providing accurate ground- (source: https://arxiv.org/abs/2612.40084v1)
  - 45 reported value — In total, the dataset contains over 45 minutes of synchronized CSI and position measurements. (source: https://arxiv.org/abs/2612.40084v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: control, benchmark, application
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Channel State Information (CSI) obtained from massive Multiple-Input Multiple-Output (MIMO) systems has emerged as a valuable source of information for localization, tracking, and wireless sensing applications.; Recent advances in machine learning have increased the demand for realistic and accurately labeled CSI datasets that enable the development and benchmarking of data-driven tracking algorithms.; This paper presents a new massive MIMO CSI dataset for User Equipment (UE) tracking collected using the 64-antenna KU Leuven massive MIMO testbed and a motion-capture system providing accurate ground-truth positions.
- Inputs: paper abstract and metadata; dataset: CSI; dataset: The; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `engine_map_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-40084/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-40084/index.md#reproduction-report)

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
