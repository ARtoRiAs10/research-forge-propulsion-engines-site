# Sparse-sensing higher-order dynamic mode decomposition: matrix and tensor low-cost formulations for fluid and urban flow

- Paper: [2612.48442](https://arxiv.org/abs/2612.48442v1)
- Authors: Arindam Sengupta, Jose Miguel Perez, Soledad Le Clainche
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Higher-order dynamic mode decomposition (HODMD) is a commonly used method for identifying the coherent structures and temporal dynamics of complex flows. However, it starts from a decomposition of the full data set, which becomes expensive as the grid resolution and the number of variables grow. This work introduces low-cost HODMD, a sparse-sensing framework that computes the decomposition from a small set of sensor points and then recovers the full-resolution modes by projection. Two versions are presented: a matrix-based version (lcHODMD), built on low-cost singular value decomposition (lcSVD), and a tensor-based version (lc-mdHODMD), built on low-cost higher-order singular value decomposition (lcHOSVD). To the authors' knowledge, this is the first time sparse sensing has been combined with HODMD. The bases obtained from the sensors are carried, and the DMD modes are then lifted back to the full domain by a single projection, so the spatial bases are never computed from the full field. The framework is tested on two flows of different nature, a laminar three-dimensional cylinder wake and a turbulent flow through a two-building street. The sensors cover about 6\% of the grid points in the cylinder case and 4\% in the two-building case, with compression ratios of $17\times$ and $25\times$, respectively. Both versions recover the leading modes and velocity fields of their full-data counterparts. lcHODMD runs about $21\times$ faster than HODMD for the cylinder and $27\times$ faster for the two buildings, whereas lc-mdHODMD gains only 1.5--1.7$\times$ over mdHODMD. However, the tensor version reduces each spatial direction independently, so it can handle directions with different noise levels or numbers of sensors, as in real monitoring networks.

## Summary (pipeline, original wording)

_No summary generated._
