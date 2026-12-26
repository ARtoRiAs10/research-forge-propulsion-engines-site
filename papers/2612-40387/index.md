# Real-Time Encrypted Nonlinear Control: Swing-Up and Stabilization of a Rotary Inverted Pendulum

- Paper: [2612.40387](https://arxiv.org/abs/2612.40387v1)
- Authors: Uta Kawakami, Kaoru Teranishi, Taichi Ikezaki, Kenji Sawada
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Homomorphic encryption enables a remote server to compute control inputs without accessing plaintext control data, but the restricted arithmetic and computational cost of encrypted operations make real-time nonlinear control difficult. This study develops two implementations of a nonlinear dynamic controller for confidential outsourced computation. A rotary inverted pendulum is used because automatic swing-up requires nonlinear control before local stabilization can take over. Both implementations use Cheon--Kim--Kim--Song (CKKS) encryption. In one, the plant-side computer evaluates the original nonlinear functions and outsources only the encrypted weighted sum. In the other, the server uses polynomial approximations to compute the control input and recursively update the controller state on encrypted data. The client applies the saturation limits. In hardware experiments with the client and server on a shared workstation, both implementations achieved automatic swing-up from downward rest followed by upright stabilization at 60 Hz using CKKS parameters providing 128-bit security. Server-side nonlinear evaluation increased processing time. In this implementation, polynomial approximation contributed substantially more to input error than CKKS arithmetic did. These results demonstrate the feasibility of real-time encrypted nonlinear control and clarify the computational and numerical costs of extending confidential computation to nonlinear controller evaluation.

## Summary (pipeline, original wording)

_No summary generated._
