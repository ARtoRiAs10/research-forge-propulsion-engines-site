# A Physically Consistent Gradient-Boosted Surrogate for Adequacy Assessment in Wind-Integrated Power Systems with Battery Storage

- Paper: [2612.36325](https://arxiv.org/abs/2612.36325v1)
- Authors: Samita Rani Pani, Pallav Kumar Bera
- Published: 2026-12-22 · Venue: Electric Power Systems Research, December 2026, 114781
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.2994
- Topics: Engine Control & ML, ICE & Hybrid Powertrains

## Abstract

Large-scale probabilistic adequacy studies, particularly chronological simulations, are computationally costly, which motivates machine-learning surrogates that predict loss-of-load hours (LOLH), loss-of-load expectation (LOLE) and expected energy not supplied (EENS) rapidly. This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind resource and a battery energy storage system (BESS). Every scenario is evaluated with the capacity outage probability table (COPT) without storage and under three load-based dispatch rules (greedy, risk-aware, daily foresight), and its wind features are kept parametrically consistent with the COPT; 4000 further scenarios are simulated chronologically under outage-aware dispatch, which discharges the battery only into realised shortfalls. On 2000 independent test scenarios, XGBoost reaches a coefficient of determination of 0.990-0.995 and a median error of 5-8%, and classifies compliance with the 3 h/yr and 0.1 day/yr standards with a balanced accuracy of 97-99%; on 1000 chronological test scenarios it reaches 0.977-0.982 and 15-17%. LightGBM performs equally well, and CatBoost reduces the error by a further 8-10%. Near the standard, the same 50-600 MW battery reduces LOLH by 4%, 21%, 44% and 71% under the four rules, and its features carry 1-18% of the SHapley Additive exPlanations (SHAP) attribution, consistent with exact COPT sensitivities. The models also perform well under different wind conditions, but retraining is needed when the generator fleet or load pattern changes significantly. Overall, this study provides a fast and accurate method for assessing power system reliability and shows the importance of battery operating strategies in systems with high wind power.

## Summary (pipeline, original wording)

- **Problem:** Large-scale probabilistic adequacy studies, particularly chronological simulations, are computationally costly, which motivates machine-learning surrogates that predict loss-of-load hours (LOLH), loss-of-load expectation (LOLE) and expected energy not supplied (EENS) rapidly.
- **Method:** This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind resource and a battery energy storage system (BESS).
- **Key result:** This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind resource and a battery energy storage system (BESS).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.36325v1
- **Key numbers:**
  - 10000 reported value — This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind  (source: https://arxiv.org/abs/2612.36325v1)
  - 32 reported value — This paper trains gradient-boosted surrogates on 10000 stochastically generated scenarios sampled around the adequacy standard, each combining a 32-unit conventional fleet, a Weibull-distributed wind  (source: https://arxiv.org/abs/2612.36325v1)
  - 4000 reported value — Every scenario is evaluated with the capacity outage probability table (COPT) without storage and under three load-based dispatch rules (greedy, risk-aware, daily foresight), and its wind features are (source: https://arxiv.org/abs/2612.36325v1)
  - 2000 reported value — On 2000 independent test scenarios, XGBoost reaches a coefficient of determination of 0.990-0.995 and a median error of 5-8%, and classifies compliance with the 3 h/yr and 0.1 day/yr standards with a  (source: https://arxiv.org/abs/2612.36325v1)
  - 0.99 reported value — On 2000 independent test scenarios, XGBoost reaches a coefficient of determination of 0.990-0.995 and a median error of 5-8%, and classifies compliance with the 3 h/yr and 0.1 day/yr standards with a  (source: https://arxiv.org/abs/2612.36325v1)
  - 0.995 reported value — On 2000 independent test scenarios, XGBoost reaches a coefficient of determination of 0.990-0.995 and a median error of 5-8%, and classifies compliance with the 3 h/yr and 0.1 day/yr standards with a  (source: https://arxiv.org/abs/2612.36325v1)

## Buildability

- Method family: engine_map_surrogate
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (engine_map_surrogate)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (engine_map_surrogate); +1: practical cues: efficient, fast, surrogate
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: LightGBM performs equally well, and CatBoost reduces the error by a further 8-10%.; Near the standard, the same 50-600 MW battery reduces LOLH by 4%, 21%, 44% and 71% under the four rules, and its features carry 1-18% of the SHapley Additive exPlanations (SHAP) attribution, consistent with exact COPT se
- Inputs: paper abstract and metadata; toy/synthetic inputs per template engine_map_surrogate
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `engine_map_surrogate`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-propulsion-engines-site/prototypes/2612-36325/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-propulsion-engines-site/prototypes/2612-36325/index.md#reproduction-report)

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
