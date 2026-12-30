# DistriMend: LLM Agents for Runtime Repair of Distributed Computing Services in Orbit

- Paper: [2612.46481](https://arxiv.org/abs/2612.46481v1)
- Authors: Pengcheng Luo, Zenghui Zhang, Genke Yang, Jian Chu
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Orbital computing clusters distribute compute stages and shared services across multiple satellites. A software fault can stall tasks on several spacecraft, and intermittent ground contact limits when the ground can obtain evidence and deliver repairs. Automated runtime repair for these services remains underexplored, particularly when diagnosis, action delivery, and verification must span intermittent contacts. We propose DistriMend, a ground-space repair framework that connects a large language model (LLM) agent on the ground to onboard executors through a shared maintenance interface. DistriMend organizes observations by task dependency so the agent can select repairs for delivery within the available contact time. Onboard executors apply received actions according to local state, and task progress guides follow-up repair, helping stalled pipelines resume execution. Across 54 configurations with 8 to 32 emulated satellites, DistriMend reduces mean cumulative service loss by 66.6% and mean time to stable recovery by 73.3% relative to RepairAgent, the strongest of nine baselines. It correctly recovers 53 configurations, compared with 39 for RepairAgent. These results show that DistriMend can improve the continuity of distributed computing services in orbit under intermittent ground contact.

## Summary (pipeline, original wording)

_No summary generated._
