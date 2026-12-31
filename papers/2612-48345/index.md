# A Square-Root Law for Covert Control of Markov Decision Processes

- Paper: [2612.48345](https://arxiv.org/abs/2612.48345v1)
- Authors: Edoardo David Santi, Gongpu Chen, Deniz Gündüz
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We consider the following scenario: an adversary takes over the actuator of a Markov decision process and replaces the default policy with its own, while a supervisor observes the state trajectory for signs of tampering. We ask how much expected reward the adversary can gain over $n$ steps when the Kullback-Leibler (KL) divergence between the attacked and the default trajectory laws is limited by a budget, which lower-bounds the sum of the false-alarm and missed-detection probabilities of any detector. We first prove a gain-information inequality: for every adversarial policy, including randomized and history-dependent ones, the gain is at most a constant times the square root of the product of the horizon and the KL divergence. A fixed KL budget therefore caps the gain at order $\sqrt{n}$. Conversely, if the default policy is not gain optimal for the adversary, a stationary policy that deviates from it by order $1/\sqrt{n}$ stays within the KL budget and attains this order. Finally, we replace the KL budget by a direct constraint on the detection error. The square-root law then persists for stationary attacks, but we show that an adversary with one bit of memory can gain linearly in $n$.

## Summary (pipeline, original wording)

_No summary generated._
