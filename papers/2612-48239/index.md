# Sensor Redundancy Expands the Regulation Region Over a Gaussian Feedback MAC

- Paper: [2612.48239](https://arxiv.org/abs/2612.48239v1)
- Authors: Xinming Yu, Minjie Tang, Chan Wang, Ming-min Zhao, Songfu Cai
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3102
- Topics: Engine Control & ML

## Abstract

We study how sensor redundancy affects the regulation of an $N$-dimensional linear system. Sensors communicate with a remote controller over a shared Gaussian multiple-access channel with feedback under a total transmit power budget $P$. We show that adding any one sensor to a collectively observable set strictly expands its regulation region. For any two collectively observable sensor sets $\mathcal I$ and $\mathcal J$, the ratio of their required transmit powers approaches $|\mathcal J|/|\mathcal I|$ as the target root-mean-square (RMS) regulation exponent tends to infinity. For the same power budget $P$, the difference between their optimal RMS regulation exponents approaches $\frac{1}{2N}\log_2(|\mathcal I|/|\mathcal J|)$ bits per slot as $P\to\infty$. We derive a lower bound on the required transmit power using mutual information and show that approaching this bound requires nearly identical channel inputs. We propose a periodic feedback coding and deadbeat control scheme that asymptotically achieves this bound even when the sensors have no observable state component in common.

## Summary (pipeline, original wording)

- **Problem:** We study how sensor redundancy affects the regulation of an $N$-dimensional linear system.
- **Method:** We show that adding any one sensor to a collectively observable set strictly expands its regulation region.
- **Key result:** For the same power budget $P$, the difference between their optimal RMS regulation exponents approaches $\frac{1}{2N}\log_2(|\mathcal I|/|\mathcal J|)$ bits per slot as $P\to\infty$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathcal I$; $\mathcal J$; $|\mathcal J|/|\mathcal I|$
- **Source:** https://arxiv.org/abs/2612.48239v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study how sensor redundancy affects the regulation of an $N$-dimensional linear system.; We show that adding any one sensor to a collectively observable set strictly expands its regulation region.; We derive a lower bound on the required transmit power using mutual information and show that approaching this bound requires nearly identical channel inputs.; We propose a periodic feedback coding and deadbeat control scheme that asymptotically achieves this bound even when the sensors have no observable state component in common.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
