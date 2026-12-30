# Carving out Control Code: Automated Identification of Control Software in Autopilot Systems

- Paper: [2612.45623](https://arxiv.org/abs/2612.45623v1)
- Authors: Balaji Balasubramaniam, Iftekhar Ahmed, Hamid Bagheri, Justin Bradley
- Published: 2026-12-28 · Venue: ACM Transactions on Cyber-Physical Systems 8(4), Article 39, 2024
- Citations: 1 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Cyber-physical systems interact with the world through software controlling physical effectors. Carefully designed controllers, implemented as safety-critical control software, also interact with other parts of the software suite, and may be difficult to separate, verify, or maintain. Moreover, some software changes, not intended to impact control system performance, do change controller response through a variety of means including interaction with external libraries or unmodeled changes only existing in the cyber system (e.g., exception handling). As a result, identifying safety-critical control software, its boundaries with other embedded software in the system, and the way in which control software evolves could help developers isolate, test, and verify control implementation, and improve control software development. In this work we present an automated technique, based on a novel application of machine learning, to detect commits related to control software, its changes, and how the control software evolves. We leverage messages from developers (e.g., commit comments), and code changes themselves to understand how control software is refined, extended, and adapted over time. We examine three distinct, popular, real-world, safety-critical autopilots -- ArduPilot, Paparazzi UAV, and LibrePilot to test our method demonstrating an effective detection rate of 0.95 for control-related code changes.

## Summary (pipeline, original wording)

_No summary generated._
