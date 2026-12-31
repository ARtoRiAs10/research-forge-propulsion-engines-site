# Data-Efficient Forecasting for Compressed Air Systems: Retraining Instead of More Data

- Paper: [2612.45444](https://arxiv.org/abs/2612.45444v1)
- Authors: Vincent Bezold, Nathanael Weckerlein, Felix Schnell, Alexander Sauer
- Published: 2026-12-28 · Venue: 2025 6th International Conference on Clean and Green Energy Engineering (CGEE), IEEE, pp. 95-99, 2025
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.3824
- Topics: Engine Control & ML, Turbomachinery, Thermodynamic Cycles, ICE & Hybrid Powertrains

## Abstract

Compressed air is a widely used but energy-intensive utility in industry, making demand forecasting an important lever for energy efficiency and intelligent system control. In addition to enabling smarter compressor scheduling, short-term forecasts support the integration of compressed air energy storage as a buffer in flexible manufacturing environments. This study investigates how retraining strategies improve forecast robustness and reduce reliance on large historical datasets. Using two real-world industrial datasets, we benchmark three representative forecasting models: Ridge regression, ExtraTreesRegressor, and LSTM, across different forecast horizons, training data volumes, and retraining frequencies. Our findings show that retraining is essential for maintaining accuracy even when training data is significantly reduced. Weekly retraining allows complex models to preserve performance despite reductions of up to 90 percent in dataset size, thereby reducing both data and computational demands. This also enables earlier model deployment without long data collection phases. The results provide practical guidance for implementing forecasting systems under industrial constraints and support efficient integration of predictive control in compressed air systems.

## Summary (pipeline, original wording)

- **Problem:** Compressed air is a widely used but energy-intensive utility in industry, making demand forecasting an important lever for energy efficiency and intelligent system control.
- **Method:** In addition to enabling smarter compressor scheduling, short-term forecasts support the integration of compressed air energy storage as a buffer in flexible manufacturing environments.
- **Key result:** This study investigates how retraining strategies improve forecast robustness and reduce reliance on large historical datasets.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45444v1
- **Key numbers:**
  - 90 reported value (percent) — Weekly retraining allows complex models to preserve performance despite reductions of up to 90 percent in dataset size, thereby reducing both data and computational demands. (source: https://arxiv.org/abs/2612.45444v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Using two real-world industrial datasets, we benchmark three representative forecasting models: Ridge regression, ExtraTreesRegressor, and LSTM, across different forecast horizons, training data volumes, and retraining f; Weekly retraining allows complex models to preserve performance despite reductions of up to 90 percent in dataset size, thereby reducing both data and computational demands.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
