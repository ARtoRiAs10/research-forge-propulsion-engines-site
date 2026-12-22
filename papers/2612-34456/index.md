# Communication and Control Co-Design for Nonlinear Control-Non-Affine Wireless Systems with Limited Resources

- Paper: [2612.34456](https://arxiv.org/abs/2612.34456v1)
- Authors: Rasika Vijithasena, Rafaela Scaciota, Mehdi Bennis, Sumudu Samarakoon
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.2780
- Topics: Engine Control & ML, ICE & Hybrid Powertrains

## Abstract

Maintaining control performance in wireless networked control systems (WNCS) with nonlinear and control-non-affine dynamics, where system behavior is nonlinear with respect to both states and control actions, poses a significant challenge, particularly under limited communication resources. Such systems are increasingly deployed in connected, autonomous, and remotely operated vehicles, where reliable control must be maintained despite constrained wireless communication. This paper proposes a joint communication and control solution consisting of: i) a deep Koopman model capable of learning and mapping complex nonlinear dynamics into linear representations in an embedding space, predicting missing states, and planning control actions over a future time horizon; and ii) a scheduling algorithm that schedules sensor-controller communication based on Lyapunov optimization, which dynamically allocates communication resources based on control performance and resource availability. Control actions are computed within this embedding space using a linear quadratic regulator (LQR) to minimize the control objective. The proposed model is evaluated under varying conditions and its performance is compared against five baseline models; a model that assumes systems are control-affine, a model that assumes identical control actions in the embedding and original spaces, an age-of-information (AoI)-based scheduler integrated with Koopman model, a neural network (NN)-based model that utilizes model predictive control (MPC) actions, and an event-triggered scheduling approach combined with critic NN-based nonlinear control. The evaluation results indicate that the proposed model outperforms all baselines by achieving lower communication and control costs.

## Summary (pipeline, original wording)

- **Problem:** Maintaining control performance in wireless networked control systems (WNCS) with nonlinear and control-non-affine dynamics, where system behavior is nonlinear with respect to both states and control actions, poses a significant challenge, particularly under limited communication resources.
- **Method:** This paper proposes a joint communication and control solution consisting of: i) a deep Koopman model capable of learning and mapping complex nonlinear dynamics into linear representations in an embedding space, predicting missing states, and planning control actions over a future time horizon; and ii) a scheduling algorithm that schedules sensor-controller communication based on Lyapunov optimization, which dynamically allocates communication resources based on control performance and resource availability.
- **Key result:** The evaluation results indicate that the proposed model outperforms all baselines by achieving lower communication and control costs.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** The proposed model is evaluated under varying conditions and its performance is compared against five baseline models; a model that assumes systems are control-affine, a model that assumes identical control actions in the embedding and original spaces, an age-of-information (AoI)-based scheduler integrated with Koopman model, a neural network (NN)-based model that utilizes model predictive control (MPC) actions, and an event-triggered scheduling approach combined with critic NN-based nonlinear control.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34456v1

## Buildability

- Method family: engine_map
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The evaluation results indicate that the proposed model outperforms all baselines by achieving lower communication and control costs.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
