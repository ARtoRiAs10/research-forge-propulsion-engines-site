# WiFetch: Progressive Wireless Data Access for Interactive AI

- Paper: [2612.40395](https://arxiv.org/abs/2612.40395v1)
- Authors: Zongxi Liu, Hongyang Du, Kaibin Huang, Dong In Kim
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3515
- Topics: Engine Control & ML

## Abstract

As artificial intelligence (AI) models become more capable, interactive AI is emerging as a way to deliver services at the wireless edge. To respond promptly when observations from mobile devices arrive at different times, the edge server can use progressive inference to process early inputs while later ones are still in transit. However, wireless schedulers that prioritize transfers by data size and link rate cannot determine which additional inputs a task needs, when they must arrive to leave time for inference, or when the server should answer with the inputs at hand. Drawing on the write operation in remote direct memory access, we propose WiFetch, a progressive wireless data access framework that lets the server select and authorize individual transfers as tasks progress. To decide whether to fetch complementary inputs and when to deliver them, WiFetch weighs their expected contribution to a timely correct answer against their airtime and memory costs, accounting for the computation that remains before the deadline. In end-to-end simulations, WiFetch achieves higher mean weighted utility of timely correct answers than the evaluated baselines at every tested load under both memory budgets. We further implement a receiver-authorized protocol for existing network stacks to deploy WiFetch on an edge server for multi-view question answering. In live inference experiments, WiFetch achieves 2.7% higher mean weighted utility than the best-performing baseline on a controlled uplink. On a three-device Wi-Fi testbed, it achieves 4.5% higher mean weighted utility with 24.7% less image payload than the same baseline.

## Summary (pipeline, original wording)

- **Problem:** However, wireless schedulers that prioritize transfers by data size and link rate cannot determine which additional inputs a task needs, when they must arrive to leave time for inference, or when the server should answer with the inputs at hand.
- **Method:** Drawing on the write operation in remote direct memory access, we propose WiFetch, a progressive wireless data access framework that lets the server select and authorize individual transfers as tasks progress.
- **Key result:** In end-to-end simulations, WiFetch achieves higher mean weighted utility of timely correct answers than the evaluated baselines at every tested load under both memory budgets.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, wireless schedulers that prioritize transfers by data size and link rate cannot determine which additional inputs a task needs, when they must arrive to leave time for inference, or when the server should answer with the inputs at hand.; To decide whether to fetch complementary inputs and when to deliver them, WiFetch weighs their expected contribution to a timely correct answer against their airtime and memory costs, accounting for the computation that remains before the deadline.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40395v1
- **Key numbers:**
  - 2.7 reported value (%) — In live inference experiments, WiFetch achieves 2.7% higher mean weighted utility than the best-performing baseline on a controlled uplink. (source: https://arxiv.org/abs/2612.40395v1)
  - 4.5 reported value (%) — On a three-device Wi-Fi testbed, it achieves 4.5% higher mean weighted utility with 24.7% less image payload than the same baseline. (source: https://arxiv.org/abs/2612.40395v1)
  - 24.7 reported value (%) — On a three-device Wi-Fi testbed, it achieves 4.5% higher mean weighted utility with 24.7% less image payload than the same baseline. (source: https://arxiv.org/abs/2612.40395v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: However, wireless schedulers that prioritize transfers by data size and link rate cannot determine which additional inputs a task needs, when they must arrive to leave time for inference, or when the server should answer; Drawing on the write operation in remote direct memory access, we propose WiFetch, a progressive wireless data access framework that lets the server select and authorize individual transfers as tasks progress.; We further implement a receiver-authorized protocol for existing network stacks to deploy WiFetch on an edge server for multi-view question answering.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
