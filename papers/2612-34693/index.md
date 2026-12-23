# Myelin Water Imaging at 0.55 T: Feasibility and Effects of Acceleration, Reconstruction, and Denoising

- Paper: [2612.34693](https://arxiv.org/abs/2612.34693v1)
- Authors: Erick J. Canales-Rodríguez, Thomas Yu, Jocelyn Philippe, Dominik Nickel, Juan Manuel Górriz, Tobias Kober, Tom Hilbert, Gian Franco Piredda
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.2881
- Topics: ICE & Hybrid Powertrains

## Abstract

Low-field MRI could broaden access to quantitative neuroimaging. We investigated the feasibility of myelin water imaging (MWI) at 0.55 T using 3D multi-echo gradient and spin echo (GRASE) and examined how acquisition acceleration, image reconstruction, and denoising influence myelin water fraction (MWF) estimates. Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). The more accelerated data were reconstructed conventionally and with deep learning (DL). Three non-negative spectral estimators (NNLS, BayesReg, and ARUMBA) were applied with and without local principal component analysis denoising. MWF agreement was assessed across and within 20 white matter tracts, and sensitivity to the upper T2 limit used to quantify myelin water was examined. The 13-min acquisition yielded anatomically informative MWF and complementary relaxation parameter maps with conventional reconstruction and denoising. Higher acceleration substantially degraded local MWF map quality with conventional reconstruction, although tract-averaged MWF values remained relatively consistent. DL improved voxelwise agreement with the less accelerated acquisition for all estimators. Denoising reduced mean MWF and improved both voxelwise metrics in all six comparisons, whereas regional RMSE decreased in only two and regional correlation decreased in all six. NNLS was least sensitive to the myelin-water T2 cutoff, whereas BayesReg was most sensitive near the intermediate-T2 lobe. These findings support the feasibility of GRASE-based MWI at 0.55 T and highlight the importance of evaluating map quality, not only regional averages, when selecting faster acquisition and processing strategies.

## Summary (pipeline, original wording)

- **Problem:** Low-field MRI could broaden access to quantitative neuroimaging.
- **Method:** We investigated the feasibility of myelin water imaging (MWI) at 0.55 T using 3D multi-echo gradient and spin echo (GRASE) and examined how acquisition acceleration, image reconstruction, and denoising influence myelin water fraction (MWF) estimates.
- **Key result:** We investigated the feasibility of myelin water imaging (MWI) at 0.55 T using 3D multi-echo gradient and spin echo (GRASE) and examined how acquisition acceleration, image reconstruction, and denoising influence myelin water fraction (MWF) estimates.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Higher acceleration substantially degraded local MWF map quality with conventional reconstruction, although tract-averaged MWF values remained relatively consistent.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34693v1
- **Key numbers:**
  - 0.55 reported value — We investigated the feasibility of myelin water imaging (MWI) at 0.55 T using 3D multi-echo gradient and spin echo (GRASE) and examined how acquisition acceleration, image reconstruction, and denoisin (source: https://arxiv.org/abs/2612.34693v1)
  - 2.5 reported value — Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). (source: https://arxiv.org/abs/2612.34693v1)
  - 13 reported value — Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). (source: https://arxiv.org/abs/2612.34693v1)
  - 17 reported value — Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). (source: https://arxiv.org/abs/2612.34693v1)
  - 2 reported value (x) — Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). (source: https://arxiv.org/abs/2612.34693v1)
  - 41 reported value — Four healthy volunteers underwent imaging at 2.5 mm isotropic resolution with two parallel imaging schemes: GRAPPA x2 (13:17 min) and GRAPPA 2 x 2 (6:41 min). (source: https://arxiv.org/abs/2612.34693v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We investigated the feasibility of myelin water imaging (MWI) at 0.55 T using 3D multi-echo gradient and spin echo (GRASE) and examined how acquisition acceleration, image reconstruction, and denoising influence myelin w
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
