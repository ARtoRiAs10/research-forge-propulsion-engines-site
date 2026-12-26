# Path Following for Formations: Guiding Vector Fields in Relative Coordinates

- Paper: [2612.40231](https://arxiv.org/abs/2612.40231v1)
- Authors: Nicolas Ryzhov Rando, Jose Hinojosa Hidalgo, Jesus Bautista Villar, Hector Garcia de Marina
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Formation control laws stabilize a desired shape, but do not design the transient towards it. Under the classical displacement-based law, the initial condition and the graph impose the transient, and robots may collide, even pairs that never sense each other. We bring path following to formation control. The designer chooses a path for the sensed relative positions, and the robots follow it with a guiding vector field calculated from relative measurements and one shared scalar, the path parameter. The error converges exponentially and every pair of robots, neighbors or not, keeps a distance above a bound known before the maneuver, no matter how the path parameter evolves. Hence, this evolution is a design input: the reference travels at commanded speeds, holds, moves backwards, and waits for a stopped or slow team, whose error stays bounded. The classical law is the particular case whose path nobody chose. These results extend to any dimension. In the plane, for any graph, we construct paths that tolerate the largest uncertainty in the initial condition. Unicycles align their headings with the field without a speed reference. Simulations of $100$ differential-drive robots, and an experiment with four that estimate relative positions on board, illustrate the results.

## Summary (pipeline, original wording)

_No summary generated._
