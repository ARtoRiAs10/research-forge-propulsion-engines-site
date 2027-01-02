# Minimum-Displacement Safe Admission to Open Formations Under Fixed Deadlines

- Paper: [2612.48141](https://arxiv.org/abs/2612.48141v1)
- Authors: Heng Shi, Tianyu Gao, Longjie Gao, Minchi Kuang, Jihong Zhu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3191
- Topics: Engine Control & ML, Turbomachinery, ICE & Hybrid Powertrains

## Abstract

When a newcomer joins a formation, can every incumbent yield as little as possible and still return by its original deadline? We answer this question for an ordered chain of double integrators. The incumbents start at rest, acceleration limits are identical, speed limits are sufficiently high, and the target lies no farther left than either the newcomer's full-braking stop or the nearest admissible slot. Each incumbent's minimum peak displacement equals the positive part of the braking distance left uncovered by the front clearance and intervening spacing slack. We derive necessary and sufficient deadline conditions and construct one maneuver that attains all these minima simultaneously. For agents already in motion, we give necessary tests based on terminal states and separation along paths, and plan piecewise-constant controls in fixed corridors. On 18 initial admissions constructed from NTU VIRAL data, minimizing peak displacement reduced the episode peak by a median of 75.0% relative to minimizing control effort. On 21 recovery tasks with shared histories, all episode peaks tied. Post-event peaks fell on 11 tasks and tied on ten, while mean control effort rose from 4.32 to 7.11 $\mathrm{m}^2/\mathrm{s}^3$. In six offline simulations with seven quadrotors, both planners met the prescribed tolerances, but all peaks preceded the first arrival.

## Summary (pipeline, original wording)

- **Problem:** When a newcomer joins a formation, can every incumbent yield as little as possible and still return by its original deadline?
- **Method:** We answer this question for an ordered chain of double integrators.
- **Key result:** On 18 initial admissions constructed from NTU VIRAL data, minimizing peak displacement reduced the episode peak by a median of 75.0% relative to minimizing control effort.
- **Claimed novelty:** In six offline simulations with seven quadrotors, both planners met the prescribed tolerances, but all peaks preceded the first arrival.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{m}^2/\mathrm{s}^3$
- **Source:** https://arxiv.org/abs/2612.48141v1
- **Key numbers:**
  - 18 reported value — On 18 initial admissions constructed from NTU VIRAL data, minimizing peak displacement reduced the episode peak by a median of 75.0% relative to minimizing control effort. (source: https://arxiv.org/abs/2612.48141v1)
  - 75.0 reported value (%) — On 18 initial admissions constructed from NTU VIRAL data, minimizing peak displacement reduced the episode peak by a median of 75.0% relative to minimizing control effort. (source: https://arxiv.org/abs/2612.48141v1)
  - 21 reported value — On 21 recovery tasks with shared histories, all episode peaks tied. (source: https://arxiv.org/abs/2612.48141v1)
  - 11 reported value — Post-event peaks fell on 11 tasks and tied on ten, while mean control effort rose from 4.32 to 7.11 $\mathrm{m}^2/\mathrm{s}^3$. (source: https://arxiv.org/abs/2612.48141v1)
  - 4.32 reported value — Post-event peaks fell on 11 tasks and tied on ten, while mean control effort rose from 4.32 to 7.11 $\mathrm{m}^2/\mathrm{s}^3$. (source: https://arxiv.org/abs/2612.48141v1)
  - 7.11 reported value — Post-event peaks fell on 11 tasks and tied on ten, while mean control effort rose from 4.32 to 7.11 $\mathrm{m}^2/\mathrm{s}^3$. (source: https://arxiv.org/abs/2612.48141v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: When a newcomer joins a formation, can every incumbent yield as little as possible and still return by its original deadline?; We answer this question for an ordered chain of double integrators.; Each incumbent's minimum peak displacement equals the positive part of the braking distance left uncovered by the front clearance and intervening spacing slack.; We derive necessary and sufficient deadline conditions and construct one maneuver that attains all these minima simultaneously.; For agents already in motion, we give necessary tests based on terminal states and separation along paths, and plan piecewise-constant controls in fixed corridors.; On 18 initial admissions constructed from NTU VIRAL data, minimizing peak displacement reduced the episode peak by a median of 75.0% relative to minimizing control effort.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
