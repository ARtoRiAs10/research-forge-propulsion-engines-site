# What is the best density functional for adsorption? Assessment on CADS36

- Paper: [2612.37047](https://arxiv.org/abs/2612.37047v1)
- Authors: Giaan Kler-Young, Flaviano Della Pia, Timo Lebeda, Gábor Csányi, Fabian Berger, Angelos Michaelides
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3496
- Topics: ICE & Hybrid Powertrains

## Abstract

Density functional theory has provided insight into a multitude of chemical and physical questions, but its accuracy depends on the density functional approximation (DFA) and dispersion treatment. This is particularly relevant for adsorption of molecules on surfaces, where the opposing requirements imposed by molecules and solids challenge the reliability of DFAs. However, assessments of DFAs for adsorption remain scattered across the literature, and several modern DFAs that have shown promise in other domains remain unassessed. This work curates two decades of high-accuracy calculations for surface adsorption into a unified reference set, CADS36 (Computed Adsorption on Diverse Surfaces), and evaluates 29 DFAs against its 36 adsorbate-surface combinations. The five best-performing DFAs, with similar performance, are HSE06-D3(0), HSE06-MBDNL, PBE-MBDNL, B86bPBE-XDM and PBE-XDM. While the best-performing DFA is a hybrid, we see no systematic improvement in performance at higher rungs of Jacob's ladder. The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. Accuracy varies substantially across systems for all DFAs, as reflected in the sizable standard deviations of absolute errors. Moreover, we find that errors on CADS36 are only moderately correlated with those on two related molecular benchmarks, indicating that CADS36 probes aspects of DFA performance not captured elsewhere. Our findings highlight the need for additional reference data to enable improved assessments of DFA performance for interfaces, and for interacting surfaces to be routinely considered in the design and assessment of DFAs.

## Summary (pipeline, original wording)

- **Problem:** This is particularly relevant for adsorption of molecules on surfaces, where the opposing requirements imposed by molecules and solids challenge the reliability of DFAs.
- **Method:** This is particularly relevant for adsorption of molecules on surfaces, where the opposing requirements imposed by molecules and solids challenge the reliability of DFAs.
- **Key result:** This work curates two decades of high-accuracy calculations for surface adsorption into a unified reference set, CADS36 (Computed Adsorption on Diverse Surfaces), and evaluates 29 DFAs against its 36 adsorbate-surface combinations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, assessments of DFAs for adsorption remain scattered across the literature, and several modern DFAs that have shown promise in other domains remain unassessed.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37047v1
- **Key numbers:**
  - 29 reported value — This work curates two decades of high-accuracy calculations for surface adsorption into a unified reference set, CADS36 (Computed Adsorption on Diverse Surfaces), and evaluates 29 DFAs against its 36  (source: https://arxiv.org/abs/2612.37047v1)
  - 36 reported value — This work curates two decades of high-accuracy calculations for surface adsorption into a unified reference set, CADS36 (Computed Adsorption on Diverse Surfaces), and evaluates 29 DFAs against its 36  (source: https://arxiv.org/abs/2612.37047v1)
  - 15 reported value — The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. (source: https://arxiv.org/abs/2612.37047v1)
  - 20 reported value (%) — The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. (source: https://arxiv.org/abs/2612.37047v1)
  - 55 reported value — The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. (source: https://arxiv.org/abs/2612.37047v1)
  - 65 reported value — The best-performing DFAs achieve a mean absolute percentage error (MAPE) of 15-20% and a mean absolute error (MAE) of 55-65 meV. (source: https://arxiv.org/abs/2612.37047v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: This is particularly relevant for adsorption of molecules on surfaces, where the opposing requirements imposed by molecules and solids challenge the reliability of DFAs.; While the best-performing DFA is a hybrid, we see no systematic improvement in performance at higher rungs of Jacob's ladder.; Moreover, we find that errors on CADS36 are only moderately correlated with those on two related molecular benchmarks, indicating that CADS36 probes aspects of DFA performance not captured elsewhere.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
