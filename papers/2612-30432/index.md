# Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration

- Paper: [2612.30432](https://arxiv.org/abs/2612.30432v1)
- Authors: Linus C. Erhard, Johannes Schörghuber, Liangzhao Huang, Yury Lysogorskiy, Aleix Comas-Vives, Ralf Drautz, Georg K. H. Madsen
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #28 · Score: 0.3055
- Topics: Engine Control & ML, Fuel Cells & Hydrogen

## Abstract

Simulating electrified systems on the required length and time scales to match experimental observations is a central challenge in atomistic modeling. Machine learning potentials are in principle able to reach these time scales; however, they typically fail to include the required physics in the form of charge transfer, long-range interactions, and different electrochemical potentials. In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced charge equilibration scheme. We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators. We show that the model is able to appropriately differentiate between metallic and dielectric response. Finally, we apply this model to two systems, electrified copper--water interfaces and solvated iron ions in water. In molecular dynamics simulations of a water film between two copper electrodes held at a fixed voltage, the model reproduces the characteristic response of the water in contact with the electrodes, which turns its hydrogen atoms toward the negative electrode and chemisorbs on the positive one. Moreover, since the model takes oxidation states as input, it provides separate diabatic potential energy surfaces for $\mathrm{Fe}^{2+}$ and $\mathrm{Fe}^{3+}$, which allows us to calculate the reorganization energy of the $\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$ self-exchange reaction.

## Summary (pipeline, original wording)

- **Problem:** Simulating electrified systems on the required length and time scales to match experimental observations is a central challenge in atomistic modeling.
- **Method:** We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators.
- **Key result:** In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced charge equilibration scheme.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Machine learning potentials are in principle able to reach these time scales; however, they typically fail to include the required physics in the form of charge transfer, long-range interactions, and different electrochemical potentials.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{Fe}^{2+}$; $\mathrm{Fe}^{3+}$; $\mathrm{Fe}^{2+}$
- **Source:** https://arxiv.org/abs/2612.30432v1

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (engine_map_surrogate)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced; We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators.; We show that the model is able to appropriately differentiate between metallic and dielectric response.; Finally, we apply this model to two systems, electrified copper--water interfaces and solvated iron ions in water.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `engine_map_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-30432/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-30432/index.md#reproduction-report)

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
