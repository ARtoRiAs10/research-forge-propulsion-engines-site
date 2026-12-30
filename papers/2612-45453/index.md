# Physics-Informed Randomly Masked Observers for CBF-Based UAV Control Under Continuous Measurement Loss and Model Mismatch

- Paper: [2612.45453](https://arxiv.org/abs/2612.45453v1)
- Authors: Guanlin Wu, Sounghwan Hwang, Yifan Guo, Kartik A. Pant, Minhyun Cho, Inseok Hwang
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Control barrier function (CBF) safety filters provide a computationally efficient approach to enforcing safety in unmanned aerial vehicles (UAVs). However, model mismatch arising from actuation delays and external disturbances can cause estimation errors to accumulate during continuous measurement loss (i.e., blackouts), reducing the effectiveness of CBF-based safety filters. In practice, the next measurement may arrive too late to prevent a collision. We propose PiRaMO, a physics-informed observer that compensates for unknown model mismatch even in the absence of new measurements. Our approach effectively combines a physics prior derived from the nominal dynamics with a recurrent network that estimates the state residual from earlier measurements and control inputs. We train PiRaMO with random blackout masking to maintain accurate state estimates throughout blackouts of varying onset and duration. Simulations show that PiRaMO achieves the highest overall safe completion rate and generalizes to delays and crosswinds beyond the training range. Trained solely in simulation, PiRaMO safely completes 14 of 15 real-world flights under wind disturbances.

## Summary (pipeline, original wording)

_No summary generated._
