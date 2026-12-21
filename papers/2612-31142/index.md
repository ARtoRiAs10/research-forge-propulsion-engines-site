# Evidence-Guided Scientific Agents for Molecular Photophysics

- Paper: [2612.31142](https://arxiv.org/abs/2612.31142v1)
- Authors: Kuo-cheng Wu, Zexin Wei, Zijie Qiu, Tan Lee, Shuquan Ye, Zhihui Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #27 · Score: 0.2728
- Topics: Engine Control & ML

## Abstract

LLM agents are increasingly used to explain molecular behavior, but they are typically judged on whether their predictions match reference answers, not on whether their evidence supports them. We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it. We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. Mechanism recovery is scored against source-reported annotations, evidence support with mechanism-specific criteria (MechRubric), and both jointly with ES-nDCG@3. Neither chemistry-specialized models nor tool-augmented LLMs reliably outperform direct reasoning. We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim. Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning.

## Summary (pipeline, original wording)

- **Problem:** We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it.
- **Method:** We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence.
- **Key result:** We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31142v1
- **Key numbers:**
  - 120 reported value — We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. (source: https://arxiv.org/abs/2612.31142v1)
  - 11 reported value — We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence. (source: https://arxiv.org/abs/2612.31142v1)
  - 40.4 reported value (%) — Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning. (source: https://arxiv.org/abs/2612.31142v1)
  - 77.8 reported value (%) — Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning. (source: https://arxiv.org/abs/2612.31142v1)
  - 31.1 reported value (%) — Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning. (source: https://arxiv.org/abs/2612.31142v1)
  - 44.4 reported value (%) — Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning. (source: https://arxiv.org/abs/2612.31142v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study this gap in molecular photophysics, where multiple mechanisms often coexist and a structural motif can make a mechanism plausible without establishing it.; We introduce PhotoMechBench, 120 human-verified cases in which a system receives only a SMILES string, ranks three of 11 mechanism families, and justifies each with evidence.; We propose MechCAL, a planner-centered multi-agent loop that targets evidence gaps, collects structural and computational evidence, and audits each claim.; Across three backbones, MechCAL improves ES-nDCG@3 by 40.4%-77.8% and Recall@3 by 31.1%-44.4% over direct reasoning.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
