# A Three-Dimensional Level-Set Framework for Stress-Coupled Thermal Oxidation of Silicon

- Paper: [2612.40772](https://arxiv.org/abs/2612.40772v1)
- Authors: Lado Filipovic
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present a model of stress-coupled thermal oxidation of silicon in the open-source process simulator ViennaPS. Oxidant diffusion and mechanics are solved in 2-D and 3-D on a Cartesian level-set grid without a volume mesh. The oxide is modelled as a Maxwell fluid with Eyring viscosity, coupled to a Si$_3$N$_4$ mask or a permeable film in one mechanics system, and its compression lowers the reaction rate and diffusivity. The diffusion, oxide flow, mask mechanics, and stress laws are verified against exact solutions, and the stress laws are calibrated on measurements of wet and dry oxidation of silicon cylinders and holes at 800 $^\circ$C to 1200 $^\circ$C. With the same parameters, the computed Si/SiO$_2$ interface agrees better with two measured cross-sections of local oxidation of silicon (LOCOS) than that of a published LOCOS-calibrated model. For LOCOS with a permeable atomic-layer-deposited Al$_2$O$_3$ mask that lifts and bends as the oxide grows, the model reproduces the measured oxide thickness under and beside the mask with rate constants and permeability set for the experiment. In 3-D, the oxide grows thicker under the corner of a nitride island than under its straight edges, and compressed field oxide in narrow windows grows thinner than planar oxide. Adaptive time stepping reduces the number of steps by a factor of 1.6 to 4.8 with nearly identical results. On a desktop GPU, a 3-D simulation runs up to 1.8 times faster than on eight cores of a cluster node, with the same time steps and interfaces.

## Summary (pipeline, original wording)

_No summary generated._
