# Storage limits and the local identifiability of regional plans in receding-horizon control

- Paper: [2612.34825](https://arxiv.org/abs/2612.34825v1)
- Authors: Filipe Rodrigues
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3578
- Topics: Engine Control & ML

## Abstract

Predictive controllers often track references set by another layer and not logged, while their states, inputs and applied actions are. We study which parts of such a reference a known controller's logged actions determine. We consider a receding-horizon controller that steers a storage network's regional totals towards a schedule of targets and applies each solution's first action, so successive solutions share schedule entries. We call the targets read at the start of a window of logged actions the current plan, and study its local identification at the true schedule, i.e. which of its combinations the window fixes to first order when later targets are unknown. We first show that, without node-level costs or active storage limits, any window reveals at most R combinations of the current plan for R regions. Then, with other active constraints held fixed, we give an exact condition under which one binding storage limit later in the horizon adds an identified combination, a condition under which this gain remains with later targets unknown, and show that limits on the level the applied action reaches never add one. Empirically, in four configurations of synthetic networks with two or three nodes per region, a small action cost and no node-level costs, ten-action windows identify the full current plan in about half to two thirds of the windows analysed exactly at every call, and in none of those that remain exactly analysed without storage limits. Lastly, using a simple estimator, we show that identification need not make estimates reliable.

## Summary (pipeline, original wording)

- **Problem:** We study which parts of such a reference a known controller's logged actions determine.
- **Method:** Lastly, using a simple estimator, we show that identification need not make estimates reliable.
- **Key result:** Lastly, using a simple estimator, we show that identification need not make estimates reliable.
- **Claimed novelty:** We consider a receding-horizon controller that steers a storage network's regional totals towards a schedule of targets and applies each solution's first action, so successive solutions share schedule entries.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** We consider a receding-horizon controller that steers a storage network's regional totals towards a schedule of targets and applies each solution's first action, so successive solutions share schedule entries.
- **Limitations:** Then, with other active constraints held fixed, we give an exact condition under which one binding storage limit later in the horizon adds an identified combination, a condition under which this gain remains with later targets unknown, and show that limits on the level the applied action reaches never add one.; Empirically, in four configurations of synthetic networks with two or three nodes per region, a small action cost and no node-level costs, ten-action windows identify the full current plan in about half to two thirds of the windows analysed exactly at every call, and in none of those that remain exactly analysed without storage limits.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34825v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Predictive controllers often track references set by another layer and not logged, while their states, inputs and applied actions are.; We study which parts of such a reference a known controller's logged actions determine.; We consider a receding-horizon controller that steers a storage network's regional totals towards a schedule of targets and applies each solution's first action, so successive solutions share schedule entries.; We call the targets read at the start of a window of logged actions the current plan, and study its local identification at the true schedule, i.e.; which of its combinations the window fixes to first order when later targets are unknown.; We first show that, without node-level costs or active storage limits, any window reveals at most R combinations of the current plan for R regions.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
