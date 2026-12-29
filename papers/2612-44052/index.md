# PMU-Based Jacobian Estimation and Covariance Volatility Indicators for Dynamic Security Assessment with Grid-Following and Grid-Forming Inverters

- Paper: [2612.44052](https://arxiv.org/abs/2612.44052v1)
- Authors: Douglas A. Bowman, Roy A. McCann
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Rising inverter-based generation increases the need for indicators that show, from measurements alone, how close a power system is to instability. This paper estimates the power flow Jacobian from phasor measurement unit (PMU) data and pairs it with a covariance volatility indicator (CVI) for dynamic security assessment. The Jacobian is shown to be the map between the covariances of power injections and of bus voltages and angles. It is recovered from time-lagged covariances, which PMU noise does not bias. The CVI is the largest growth in voltage and angle covariance relative to a secure baseline, corrected for changes in load randomness. Both are tested on synthetic PMU data from a nonlinear four-bus model with a synchronous generator and either a grid-following or a grid-forming inverter, with MATPOWER as the reference. With 0.05\% phasor error and 60~s windows, the median Jacobian error is 5\%, against 50\% for total least squares. With grid-following control, stability is lost near the static limit, and the smallest singular value of the Jacobian falls to 12\% of its base value. With grid-forming control, an oscillatory limit appears at much lower loading, where that singular value is still 78\% of base; the CVI has risen eightfold just before it. The two indicators are shown to be complementary.

## Summary (pipeline, original wording)

_No summary generated._
