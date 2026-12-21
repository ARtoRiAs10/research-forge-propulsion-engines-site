# Segmentation of Dislocation Cell Structures in 3D Dark-Field X-ray Microscopy Data

- Paper: [2612.30742](https://arxiv.org/abs/2612.30742v1)
- Authors: A. A. W. Cretton, J. Haack, A. Henningsson, A. Shukla, H. F. Poulsen, H. M. Kjer
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Dark-field X-ray microscopy (DFXM) resolves dislocation cell structures inside bulk crystals, but extracting individual cells in three dimensions requires a reproducible segmentation. The established approach, thresholding a kernel average misorientation (KAM) map, can isolate a cell only when that cell retains a connected low-KAM interior away from its boundaries. We separate the two tasks that thresholding combines: a regularised multi-seed flood fill grows coherent regions directly from the angular feature field, and a marker-based watershed on the KAM field then places their boundaries. Across ten synthetic phantoms calibrated to cell-size and misorientation statistics measured in aluminium at 6.2% applied strain, flood fill with post-watershed merging of small domains recovered $85.7\pm0.7$% of the true cells versus $48.1\pm1.8$% for KAM thresholding (at least 60% volume overlap required in both directions), with mean boundary distances of $0.031\pm0.005$ and $0.142\pm0.003$ $μ$m, respectively. Flood fill recovered more cells at all four phantom strains tested (2.4-6.2%). In two-dimensional experimental maps, the two methods gave broadly similar boundary networks with local differences in boundary position and connectivity. In an aluminium single crystal at 6.2% applied strain, flood fill produced 3411 3D domains with a median intradomain angular spread of $0.184^\circ$, compared with 1811 domains at $0.317^\circ$ for KAM thresholding, and direct 3D segmentation reproduced domains between adjacent layers more consistently than slice-wise segmentation.

## Summary (pipeline, original wording)

_No summary generated._
