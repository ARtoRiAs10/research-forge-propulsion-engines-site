# Online Distributed Optimization With Limited Communication Data Rate, Part II: Zeroth-Order Optimization and Dynamic Probabilistic Quantization

- Paper: [2612.40260](https://arxiv.org/abs/2612.40260v1)
- Authors: Songquan Yao, Siyu Xie, Tao Li
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We investigate online distributed optimization problems under bandit feedback and dynamic probabilistic quantization. The companion paper ([1]) proposes a deterministic differential encoding-decoding scheme under exact gradient feedback. Note that the unavailability of gradient information of local loss functions and the large accumulated quantization error caused by fixed quantization intervals are two main bottlenecks in real-world applications. To address these issues, we propose an algorithm. Inspired by a variance reduction mechanism, we develop a gradient estimator for online optimization that effectively reduces estimation variance. Meanwhile, we design a dynamic probabilistic quantizer that achieves lower quantization variance and higher precision compared to the existing unbiased encoding-decoding strategies with the same quantization interval length. Furthermore, we establish the unsaturation property of the proposed quantizers and the sublinearity of the dynamic regret of the proposed algorithm. A numerical experiment demonstrates that the proposed algorithm achieves lower dynamic regret than the baseline algorithm.

## Summary (pipeline, original wording)

_No summary generated._
