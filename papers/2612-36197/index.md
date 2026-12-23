# NetAgent: Agentic Wireless Base-Station Planning with Differentiable Propagation Optimization

- Paper: [2612.36197](https://arxiv.org/abs/2612.36197v1)
- Authors: Kailong Wang, Xiucheng Wang, Junxi Huang, Meitong Shen, Yuehan Kou, Leihao Zhao, Yiru Yao, Nan Cheng
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Base-station planning must provide coverage in service regions while limiting received power in protected regions. Transmitter locations, power allocation, and station count jointly determine these regional outcomes. Therefore, an agentic electromagnetic solver: NetAgent, was proposed to address this constrained inverse-design problem by optimizing latent inputs to a frozen RadioDiff-based radio-map generator trained without prescribed transmitter locations. Regional losses are differentiated through a short deterministic denoising process, through which the radio map for each transmitter and its power weight are updated together. Once optimization is complete, the dominant peak of each map is used to determine a deployment coordinate within the permitted region; because the transmitters are optimized jointly, nested deployments ordered by power weight are produced, after which a constraint-first rule is applied to select the number of stations. Meanwhile, drawing and natural-language inputs are translated into the same regional masks and numerical requirements, so either input mode can be handled by the same planning procedure. The resulting deployments are evaluated using both independent electromagnetic simulations on frozen urban scenarios and received-signal measurements in physical obstacle layouts. To distinguish the effects of placement from those of power allocation, fixed-count comparisons are conducted, while source-selection variants are used to assess the performance and computational cost of shared count selection. With shared count selection, the mean decision time is reduced by 72.8%, while a mean measured Score of 3.999 is achieved by NetAgent across the physical settings.

## Summary (pipeline, original wording)

_No summary generated._
