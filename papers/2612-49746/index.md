# A Gate-Driven Multistage Op-amp for Low Power Biomedical Instrumentation in 180 nm CMOS

- Paper: [2612.49746](https://arxiv.org/abs/2612.49746v1)
- Authors: Raihan Khan Akash
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3090
- Topics: Thermodynamic Cycles

## Abstract

This work presents the design and simulation of a gate-driven multistage operational amplifier (op-amp) in 180 nm CMOS for low-power biomedical instrumentation. The amplifier employs a three-stage architecture consisting of an NMOS differential input pair with a PMOS active load, a PMOS common-source gain stage with Miller compensation, and a push-pull output stage incorporating resistive body-biasing networks. A behavioral macromodel is also developed for system-level simulations. The circuit is evaluated in LTspice using 180 nm predictive technology models (PTMs). At 27$^\circ$C with a capacitive load of 200 pF, the amplifier achieves an open-loop DC gain of 98.4 dB, a phase margin of 69.2$^\circ$, and a common-mode rejection ratio of 96.8 dB. The open-loop $-3$ dB bandwidth, unity-gain bandwidth, and slew rate are 0.124 Hz, 10.5 kHz, and 2.11 V/$μ$s, respectively. The power drawn from the positive supply is 0.59 mW under a dual supply voltage of $\pm$1.8 V. The simulated input-referred noise is 1.84, 2.60, and 5.78 $μ$V$_{\mathrm{rms}}$ over the EEG, ECG, and EMG frequency bands considered in this study, respectively. Temperature-dependent simulations at $-27^\circ$C, 0$^\circ$C, and 27$^\circ$C are performed to evaluate variations in circuit performance. Compared with selected previously reported designs, the amplifier achieves higher DC gain at the expense of bandwidth and power efficiency. These simulation results indicate its potential for low-frequency biomedical signal acquisition.

## Summary (pipeline, original wording)

- **Problem:** This work presents the design and simulation of a gate-driven multistage operational amplifier (op-amp) in 180 nm CMOS for low-power biomedical instrumentation.
- **Method:** The amplifier employs a three-stage architecture consisting of an NMOS differential input pair with a PMOS active load, a PMOS common-source gain stage with Miller compensation, and a push-pull output stage incorporating resistive body-biasing networks.
- **Key result:** This work presents the design and simulation of a gate-driven multistage operational amplifier (op-amp) in 180 nm CMOS for low-power biomedical instrumentation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $^\circ$; $^\circ$; $-3$
- **Source:** https://arxiv.org/abs/2612.49746v1
- **Key numbers:**
  - 180 reported value — This work presents the design and simulation of a gate-driven multistage operational amplifier (op-amp) in 180 nm CMOS for low-power biomedical instrumentation. (source: https://arxiv.org/abs/2612.49746v1)
  - 180 reported value — The circuit is evaluated in LTspice using 180 nm predictive technology models (PTMs). (source: https://arxiv.org/abs/2612.49746v1)
  - 27 reported value — At 27$^\circ$C with a capacitive load of 200 pF, the amplifier achieves an open-loop DC gain of 98.4 dB, a phase margin of 69.2$^\circ$, and a common-mode rejection ratio of 96.8 dB. (source: https://arxiv.org/abs/2612.49746v1)
  - 200 reported value — At 27$^\circ$C with a capacitive load of 200 pF, the amplifier achieves an open-loop DC gain of 98.4 dB, a phase margin of 69.2$^\circ$, and a common-mode rejection ratio of 96.8 dB. (source: https://arxiv.org/abs/2612.49746v1)
  - 98.4 reported value — At 27$^\circ$C with a capacitive load of 200 pF, the amplifier achieves an open-loop DC gain of 98.4 dB, a phase margin of 69.2$^\circ$, and a common-mode rejection ratio of 96.8 dB. (source: https://arxiv.org/abs/2612.49746v1)
  - 69.2 reported value — At 27$^\circ$C with a capacitive load of 200 pF, the amplifier achieves an open-loop DC gain of 98.4 dB, a phase margin of 69.2$^\circ$, and a common-mode rejection ratio of 96.8 dB. (source: https://arxiv.org/abs/2612.49746v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: practical cues: design
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: This work presents the design and simulation of a gate-driven multistage operational amplifier (op-amp) in 180 nm CMOS for low-power biomedical instrumentation.; The amplifier employs a three-stage architecture consisting of an NMOS differential input pair with a PMOS active load, a PMOS common-source gain stage with Miller compensation, and a push-pull output stage incorporating; A behavioral macromodel is also developed for system-level simulations.
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
