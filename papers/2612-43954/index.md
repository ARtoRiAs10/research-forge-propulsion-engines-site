# Quantile Models of Outage Share at Grid-Monitored Sites: Predictability Ceiling and Matched-Control Cold-Start Evaluation

- Paper: [2612.43954](https://arxiv.org/abs/2612.43954v1)
- Authors: Zablon Ombiro
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.3699
- Topics: Engine Control & ML

## Abstract

Sites behind unreliable power grids need to know how much of the next 12 to 24 hours the grid will be down. We study how well this can be predicted from a site's own power record, and how a model for a new site with almost no history should be tested. We use half-hourly records from 179 sites in Uttar Pradesh, 117 in Sierra Leone and a sample from Greater Accra, and score gradient boosting quantile models against each site's time-of-week quantiles. At irregular sites the calendar alone gives no gain, while seven recent-outage features add a gain of 0.055 at 24 hours in Uttar Pradesh. For new sites, the usual comparison with a naive own-history table shows a gain of 0.121 even on synthetic fleets where neighbours carry no information, and a shuffled-neighbour control shows the true neighbour effect is near zero. That gain therefore says nothing about neighbours. On real fleets our controls are too weak to credit neighbours, and all three cold-start decision rules we set before the real runs were missed. We report these misses and give a short checklist for claims about new sites.

## Summary (pipeline, original wording)

- **Problem:** We study how well this can be predicted from a site's own power record, and how a model for a new site with almost no history should be tested.
- **Method:** We study how well this can be predicted from a site's own power record, and how a model for a new site with almost no history should be tested.
- **Key result:** Sites behind unreliable power grids need to know how much of the next 12 to 24 hours the grid will be down.
- **Claimed novelty:** We study how well this can be predicted from a site's own power record, and how a model for a new site with almost no history should be tested.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.43954v1
- **Key numbers:**
  - 12 reported value — Sites behind unreliable power grids need to know how much of the next 12 to 24 hours the grid will be down. (source: https://arxiv.org/abs/2612.43954v1)
  - 24 reported value — Sites behind unreliable power grids need to know how much of the next 12 to 24 hours the grid will be down. (source: https://arxiv.org/abs/2612.43954v1)
  - 179 reported value — We use half-hourly records from 179 sites in Uttar Pradesh, 117 in Sierra Leone and a sample from Greater Accra, and score gradient boosting quantile models against each site's time-of-week quantiles. (source: https://arxiv.org/abs/2612.43954v1)
  - 117 reported value — We use half-hourly records from 179 sites in Uttar Pradesh, 117 in Sierra Leone and a sample from Greater Accra, and score gradient boosting quantile models against each site's time-of-week quantiles. (source: https://arxiv.org/abs/2612.43954v1)
  - 0.055 reported value — At irregular sites the calendar alone gives no gain, while seven recent-outage features add a gain of 0.055 at 24 hours in Uttar Pradesh. (source: https://arxiv.org/abs/2612.43954v1)
  - 24 reported value — At irregular sites the calendar alone gives no gain, while seven recent-outage features add a gain of 0.055 at 24 hours in Uttar Pradesh. (source: https://arxiv.org/abs/2612.43954v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Sites behind unreliable power grids need to know how much of the next 12 to 24 hours the grid will be down.; We study how well this can be predicted from a site's own power record, and how a model for a new site with almost no history should be tested.; We use half-hourly records from 179 sites in Uttar Pradesh, 117 in Sierra Leone and a sample from Greater Accra, and score gradient boosting quantile models against each site's time-of-week quantiles.; On real fleets our controls are too weak to credit neighbours, and all three cold-start decision rules we set before the real runs were missed.; We report these misses and give a short checklist for claims about new sites.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
