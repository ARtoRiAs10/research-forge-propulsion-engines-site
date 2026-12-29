# Rare High-Delay Events with Multi-Operator Packet Replication: An Analysis of Field Measurements on Finnish Railways

- Paper: [2612.44005](https://arxiv.org/abs/2612.44005v1)
- Authors: Saeideh Mansouri, Petri Mähönen
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multi-operator packet replication improves railway communication resilience, but rare high-delay events remain poorly understood. This paper analyzes 547,020 successful delay measurements across five services in packet replication mode, together with radio measurements from 38 days of the Finnish railway measurement campaign. Only 21 delay observations (0.0038%) meet or exceed the operational latency thresholds, all within three temporal clusters. Of the 20 observations with complete radio measurements, 18 coincide with unacceptable radio conditions across all three operators. Under such conditions, the probability of observing a delay within the highest 0.5% of its service-specific distribution is 2.9-6.2 times the overall probability. Simultaneous unacceptable radio conditions occur 5.03-5.13 times as often as expected under statistical independence. Accounting for geographical location reduces this ratio to 1.39-2.08 and substantially weakens the observed association between serving-cell sharing and high delays. Statistical dependence between the three operators' radio conditions is stronger in the East than in the West. Under leave-one-day-out validation, pooled ROC-AUC values are 0.43-0.69 for operator-specific radio and speed features, 0.48-0.75 for combined link conditions and their recent history, and 0.70-0.90 for preceding delays. With delay history, regularized XGBoost identifies the continuation of high-delay periods more effectively than their onset. Differences in model scores across measurement days also contribute to the observed performance.

## Summary (pipeline, original wording)

_No summary generated._
