# Magnetization as a control variable: visual feedback manipulation of soft magnetic structures

- Paper: [2612.34932](https://arxiv.org/abs/2612.34932v1)
- Authors: Etienne Buehrle, Mohamed Abou-Taleb, Ahmed Hafez, Burak Arslan, Michael Muehlebach, Buse Aktas
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2833
- Topics: Engine Control & ML, ICE & Hybrid Powertrains

## Abstract

Magnetic manipulation enables untethered robots for applications such as microfabrication and minimally invasive medicine. Control of such robots has primarily focused on their position and orientation, using hard magnetic bodies with fixed magnetization. Soft magnetic materials, in contrast, are magnetized by the field itself, making magnetization an overlooked variable that can be set continuously during operation. We use it as an additional degree of freedom, beyond position and orientation, by tuning whether and how strongly magnetic bodies attract or repel each other. Exploiting this is challenging, as the same field magnetizes and moves the bodies. Combining physics-based field inversion with real-time visual feedback, we independently set the magnetization, rotation, and translation of soft magnetic bodies. Redundant coils allow us to decouple field strength, orientation, and gradient. We first use this approach to open and close an untethered gripper while moving it, enabling both human-in-the-loop pick-and-place tasks and automatic control. We further separate, independently move, and reassemble two soft magnetic spheres on demand. Scaled down to 500 micro meter particles, the controller automatically separates a touching pair and guides each particle into a different branch of a bifurcation. Magnetization thus lets the field set not only where magnetic robots go, but also what they do and how they connect with each other.

## Summary (pipeline, original wording)

- **Problem:** Magnetic manipulation enables untethered robots for applications such as microfabrication and minimally invasive medicine.
- **Method:** Control of such robots has primarily focused on their position and orientation, using hard magnetic bodies with fixed magnetization.
- **Key result:** Scaled down to 500 micro meter particles, the controller automatically separates a touching pair and guides each particle into a different branch of a bifurcation.
- **Claimed novelty:** We first use this approach to open and close an untethered gripper while moving it, enabling both human-in-the-loop pick-and-place tasks and automatic control.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34932v1
- **Key numbers:**
  - 500 reported value — Scaled down to 500 micro meter particles, the controller automatically separates a touching pair and guides each particle into a different branch of a bifurcation. (source: https://arxiv.org/abs/2612.34932v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: real-time, control, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Soft magnetic materials, in contrast, are magnetized by the field itself, making magnetization an overlooked variable that can be set continuously during operation.; We use it as an additional degree of freedom, beyond position and orientation, by tuning whether and how strongly magnetic bodies attract or repel each other.; Combining physics-based field inversion with real-time visual feedback, we independently set the magnetization, rotation, and translation of soft magnetic bodies.; We first use this approach to open and close an untethered gripper while moving it, enabling both human-in-the-loop pick-and-place tasks and automatic control.; We further separate, independently move, and reassemble two soft magnetic spheres on demand.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
