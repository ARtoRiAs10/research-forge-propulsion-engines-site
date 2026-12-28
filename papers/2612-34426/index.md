# ISL-OR-Agent: Autonomous Optimization Modeling for Traffic Engineering in LEO Satellite Networks

- Paper: [2612.34426](https://arxiv.org/abs/2612.34426v1)
- Authors: Pengcheng Luo, Bowen Zhang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.2979
- Topics: ICE & Hybrid Powertrains

## Abstract

Low Earth orbit satellite networks such as Starlink can relay traffic across satellites to multiple ground gateways, helping sustain broadband service during congestion or outages. Meeting bandwidth and delay guarantees in these networks requires coordinating flow admission, gateway selection, and per-path rates. Most satellite traffic engineering methods assume a predefined formulation, leaving operators to translate new service rules into optimization constraints and solver code. We propose ISL-OR-Agent, a framework that automates mathematical modeling and solving for multi-gateway satellite traffic engineering. A large language model (LLM) agent maps service rules to constraints and uses executable rule checks to refine the model and solver code, yielding a reusable program that produces independently verifiable allocations. In simulations of 256- and 512-satellite networks based on Starlink orbital data, ISL-OR-Agent achieves the highest mean weighted admission for guaranteed traffic among the evaluated state-of-the-art methods under both candidate-path settings. A single generated program also finds optimal allocations in under one second on each of 54 scalability instances, with up to 384 concurrent flows. These results show how automated modeling can help satellite networks accommodate new service rules while maintaining high-quality allocations as the number of flows grows.

## Summary (pipeline, original wording)

- **Problem:** Low Earth orbit satellite networks such as Starlink can relay traffic across satellites to multiple ground gateways, helping sustain broadband service during congestion or outages.
- **Method:** We propose ISL-OR-Agent, a framework that automates mathematical modeling and solving for multi-gateway satellite traffic engineering.
- **Key result:** In simulations of 256- and 512-satellite networks based on Starlink orbital data, ISL-OR-Agent achieves the highest mean weighted admission for guaranteed traffic among the evaluated state-of-the-art methods under both candidate-path settings.
- **Claimed novelty:** Most satellite traffic engineering methods assume a predefined formulation, leaving operators to translate new service rules into optimization constraints and solver code.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Most satellite traffic engineering methods assume a predefined formulation, leaving operators to translate new service rules into optimization constraints and solver code.; In simulations of 256- and 512-satellite networks based on Starlink orbital data, ISL-OR-Agent achieves the highest mean weighted admission for guaranteed traffic among the evaluated state-of-the-art methods under both candidate-path settings.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34426v1
- **Key numbers:**
  - 256 reported value — In simulations of 256- and 512-satellite networks based on Starlink orbital data, ISL-OR-Agent achieves the highest mean weighted admission for guaranteed traffic among the evaluated state-of-the-art  (source: https://arxiv.org/abs/2612.34426v1)
  - 512 reported value — In simulations of 256- and 512-satellite networks based on Starlink orbital data, ISL-OR-Agent achieves the highest mean weighted admission for guaranteed traffic among the evaluated state-of-the-art  (source: https://arxiv.org/abs/2612.34426v1)
  - 54 reported value — A single generated program also finds optimal allocations in under one second on each of 54 scalability instances, with up to 384 concurrent flows. (source: https://arxiv.org/abs/2612.34426v1)
  - 384 reported value — A single generated program also finds optimal allocations in under one second on each of 54 scalability instances, with up to 384 concurrent flows. (source: https://arxiv.org/abs/2612.34426v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We propose ISL-OR-Agent, a framework that automates mathematical modeling and solving for multi-gateway satellite traffic engineering.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
