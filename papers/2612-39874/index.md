# ruApps: Radio Unit Applications for RF-Edge Intelligence and Control in O-RAN

- Paper: [2612.39874](https://arxiv.org/abs/2612.39874v1)
- Authors: Azuka Chiejina, Xiaowen Tian, Kevin Chuang, Suresh Venkatesh, Vijay K. Shah
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Open RAN has steadily moved programmability toward the radio: rApps and xApps optimize the network from the RAN Intelligent Controllers, and dApps bring real-time inference into the Distributed Unit (DU). One tier remains closed. The Radio Unit (RU) is where radio-frequency (RF) signals are generated and observed, where the power amplifier accounts for a substantial share of radio power consumption, and where calibration, linearization, and spectrum state originate; yet its internal capabilities remain largely inaccessible to third-party applications. In this article, we develop \emph{Radio Unit applications (ruApps)}, a concept introduced by the Open Compute Project, into a governed application model for intelligence at the RF edge. A ruApp executes in a managed environment on the O-RU, using approved platform services to observe RF state, process it locally, and request bounded radio actions. We examine the data, control, and timing boundaries that motivate RU-local execution, present several ruApp use cases spanning energy efficiency, RF situational awareness, calibration, sensing, and massive-MIMO processing, and propose a reference architecture comprising governing principles, three logical planes, and embedded and accelerated compute profiles. An analytical digital predistortion case study shows that exporting the oversampled transmit waveform at 16-bit I/Q precision would require 15.7~Gb/s per transmit chain, compared with 6.85~Gb/s for four compressed downlink streams. It further illustrates how feedback-transfer and iterative-control overhead influence the placement of DPD adaptation between the RU and DU. We conclude with implementation challenges and a roadmap for ruApps adoption.

## Summary (pipeline, original wording)

_No summary generated._
