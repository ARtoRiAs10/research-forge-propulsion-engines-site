# Tracked Site Adaptation of a Time-Series Foundation Model for Short-Term Forecasting of AI Data Center Training Loads

- Paper: [2612.34027](https://arxiv.org/abs/2612.34027v1)
- Authors: Muhammad Haseeb Arshad
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The power of an artificial intelligence (AI) training job switches between two levels within seconds, so on-site generation and storage need a forecast of the next minute. Forecasters trained on site data cannot serve a new site, and a pretrained time-series foundation model does not improve as the site logs runs. This paper proposes tracked site adaptation (TSA), a probabilistic forecaster that works from the first day of a site and improves as runs are logged. TSA trains a low-rank adapter of the foundation model Chronos-2 on finished runs. A dial scales the adapter from 0 (zero-shot) to 1 (full adapter), and a tracker sets the dial from the recent forecast loss. On 41 runs of two workloads, TSA lowered the normalised mean absolute error by 42% against zero-shot Chronos-2 and by 53% against the best of five site-trained networks, and was better than zero-shot on every run. One past run per workload already lowered the error by 11%. On a workload absent from the site record, plain fine-tuning was 68% worse than zero-shot, whereas TSA stayed within 3.2%. To cover 95% of forecast errors, TSA held a power reserve of 4.5% of mean power for the next 30 s, against 10.4% for zero-shot, and 6.2% for generation scheduled 30 s ahead, against 34.0% for the best rule without a forecast. The mean dial of a finished job shows when to retrain, which cut the fits over 25 jobs from 25 to 9.

## Summary (pipeline, original wording)

_No summary generated._
