# Beyond AI structure prediction: Resolving ambiguity with an adaptive Bayesian loop of NMR experiments

- Paper: [2612.48764](https://arxiv.org/abs/2612.48764v1)
- Authors: Florin Teleanu, Kushal Seetharam, Haribabu Arthanari, Alexej Jerschow
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #4 · Score: 0.3892
- Topics: Electric Propulsion

## Abstract

Generative models and language-model agents now propose molecular structures directly from one-dimensional NMR spectra. When several candidates showing slightly different connectivity or stereochemistry fit the same spectra, more computation cannot supply the missing evidence. So we ask: What experiment can decide among the candidates in the shortest time? For every candidate, spin-dynamics simulations predict what a certain menu of short selective pulse sequences would show experimentally. The most informative one per spectrometer time is selected and run, and the results update the probability of each candidate by Bayes' rule. To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability. Both simulations and experiments are fast and focused on separating the candidates that remain. Furthermore, every change in confidence traces to a specific signal in a spectrum, thus preserving human interpretability. We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. With the assignment unknown, as is often the case for real samples, it was still correct in 93%, 87%, and 80% and wrong in at most 1.6%. The remaining samples stayed undecided. Importantly, the correct structure must be among the candidates, because the loop can choose from a list but not repair it. Each settled case also leaves a structure with the spectra that decided it, which can feed back into the AI model providing a new training data stream, and a clear strategy for disambiguating and verifying data.

## Summary (pipeline, original wording)

- **Problem:** Generative models and language-model agents now propose molecular structures directly from one-dimensional NMR spectra.
- **Method:** When several candidates showing slightly different connectivity or stereochemistry fit the same spectra, more computation cannot supply the missing evidence.
- **Key result:** To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability.
- **Claimed novelty:** Each settled case also leaves a structure with the spectra that decided it, which can feed back into the AI model providing a new training data stream, and a clear strategy for disambiguating and verifying data.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Both simulations and experiments are fast and focused on separating the candidates that remain.; The remaining samples stayed undecided.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48764v1
- **Key numbers:**
  - 99 reported value (%) — To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability. (source: https://arxiv.org/abs/2612.48764v1)
  - 1000 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 100 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 30 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 98 reported value (%) — With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. (source: https://arxiv.org/abs/2612.48764v1)
  - 93 reported value (%) — With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. (source: https://arxiv.org/abs/2612.48764v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: fast, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: So we ask: What experiment can decide among the candidates in the shortest time?; The most informative one per spectrometer time is selected and run, and the results update the probability of each candidate by Bayes' rule.; To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability.; We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
