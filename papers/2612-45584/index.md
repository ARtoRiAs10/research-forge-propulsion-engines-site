# Formulation of Synced Parallel Control Paths on the Direct Control Scheme for Seamless Grid-Forming/Grid-Following Transitions of Multiple Inverters

- Paper: [2612.45584](https://arxiv.org/abs/2612.45584v1)
- Authors: Fariba Fateh, Behrooz Mirafzal
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

The Control-Sync method builds on the direct control scheme for grid-forming (GFM) inverters, in which decoupled phase-angle and voltage-amplitude paths drive the PWM generator without inner current loops. In Control-Sync, the GFM and grid-following (GFL) controllers run simultaneously: the inactive controller runs in the background and is kept aligned with the active one, so the inverter can transition smoothly between modes (GFL-to-GFM and GFM-to-GFL). Because the direct scheme has no inner current loop to suppress inrush currents, current limiting during short-circuit faults or low-impedance conditions is achieved by reducing the voltage magnitude through a nonlinear feedforward path. This paper analyzes the mode transition of Control-Sync under the direct scheme and derives a type-2 synchronization law with frequency-state transfer. Unlike the type-1 law at the same bandwidth, it eliminates the steady-state angle offset and keeps the angle and frequency references continuous through the transition; the output power is also continuous when the local load matches the pre-islanding export. The method is then extended to a microgrid of N inverters. Hardware results from a three-inverter microgrid show a GFL-to-GFM transition with only a brief power deviation of about 0.04 kW, and numerical results evaluate the type-2 law and the multi-inverter rules.

## Summary (pipeline, original wording)

_No summary generated._
