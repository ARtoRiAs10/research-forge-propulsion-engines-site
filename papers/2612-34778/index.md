# On the Interaction of Tokens in a Dynamic Field

- Paper: [2612.34778](https://arxiv.org/abs/2612.34778v1)
- Authors: Yuntao Dai
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4181
- Topics: ICE & Hybrid Powertrains

## Abstract

Standard autoregressive Transformers face two structural ceilings: an $O(N)$ KV-cache that bottlenecks long-context decoding and length extrapolation, and a fixed depth $L$ that caps multi-step reasoning without verbose Chain-of-Thought (CoT) tokens. Reinterpreting attention as a many-body dynamical system inspired by Particle-Particle / Particle-Mesh (P3M) simulation, we introduce Potato (PFD-Net v2.0), a strictly causal $O(1)$-memory architecture. Potato anchors static token identity in a constant background invariant $Z$ and splits causal forces into two parallel tracks: a long-range live-weight operator potential field $Φ_W$ updated online via a chunk-parallel Gated Delta-Rule, and a local sliding window $\mathcal{F}_{\mathrm{PP}}$, superposed into a shared damped SwiGLU core iterated for $T$ latent steps. Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF's $1\times$ optimum at $2\times$-$8\times$ context, scaling to 1.08B tokens at 28.46 PPL ($N=2048$) where zeroing $Φ_W$ raises PPL by +101.2%; on Zoology MQAR, it reaches 97.5%-93.7% recall ($K=4$-$16$) vs. 37.0%-12.2% for GLA; on zero-CoT iGSM math (trained on depth $\le 5$), autonomous Potato scales $T$ at test time to reach 57.0% (depth 7) and 41.7% (depth 9) where 6-layer baselines collapse; at $B=32, N=8192$, it decodes $2.9\times$ faster with $30.5\times$ less VRAM than KV-cache Transformers; and it generalizes to $A_5/S_5$ algebra, global reversals, and 2D mazes (89.5% at $17\times 17$ vs. 2D-ViT 0.0%). Code and checkpoints: https://github.com/NACHN/Potato

## Summary (pipeline, original wording)

- **Problem:** Standard autoregressive Transformers face two structural ceilings: an $O(N)$ KV-cache that bottlenecks long-context decoding and length extrapolation, and a fixed depth $L$ that caps multi-step reasoning without verbose Chain-of-Thought (CoT) tokens.
- **Method:** Reinterpreting attention as a many-body dynamical system inspired by Particle-Particle / Particle-Mesh (P3M) simulation, we introduce Potato (PFD-Net v2.0), a strictly causal $O(1)$-memory architecture.
- **Key result:** Reinterpreting attention as a many-body dynamical system inspired by Particle-Particle / Particle-Mesh (P3M) simulation, we introduce Potato (PFD-Net v2.0), a strictly causal $O(1)$-memory architecture.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $O(N)$; $O(1)$; $and splits causal forces into two parallel tracks: a long-range live-weight operator potential field$
- **Source:** https://arxiv.org/abs/2612.34778v1
- **Key numbers:**
  - 8 reported value (GB) — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)
  - 4060 reported value — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)
  - 35 reported value (M) — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)
  - 512 reported value — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)
  - 512 reported value — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)
  - 4096 reported value — Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF' (source: https://arxiv.org/abs/2612.34778v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: practical cues: fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Standard autoregressive Transformers face two structural ceilings: an $O(N)$ KV-cache that bottlenecks long-context decoding and length extrapolation, and a fixed depth $L$ that caps multi-step reasoning without verbose ; Reinterpreting attention as a many-body dynamical system inspired by Particle-Particle / Particle-Mesh (P3M) simulation, we introduce Potato (PFD-Net v2.0), a strictly causal $O(1)$-memory architecture.; Potato anchors static token identity in a constant background invariant $Z$ and splits causal forces into two parallel tracks: a long-range live-weight operator potential field $Φ_W$ updated online via a chunk-parallel G; Across thirteen experiments on a single 8 GB RTX 4060 GPU, Potato achieves unified gains: on 35M FineWeb-Edu ($N_{\mathrm{train}}=512$), it beats 8-layer SWA-TF across 512-4096 and surpasses Llama-TF's $1\times$ optimum 
- Inputs: paper abstract and metadata; dataset: MATH
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
