# Admission Region of Periodic AI Training Loads: Analytical Boundary in Amplitude and Frequency (Long Version)

- Paper: [2612.50220](https://arxiv.org/abs/2612.50220v1)
- Authors: Francis Yunhe Hou, Wei Sun
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.3799
- Topics: Engine Control & ML

## Abstract

Synchronous AI training jobs draw power that rises and falls with every iteration. The iteration period can be close to the periods of electromechanical modes and the response times of governors and excitation. Sustained operation is studied on the stable periodic orbit that grows from the operating equilibrium as the swing increases. The security region of an equilibrium is extended to this orbit. For a given mean power and period, a swing belongs to the admission region if, up to this swing, the orbit exists, is stable, and meets every limit. To first order, the largest swing allowed by a limit that applies at every instant is the static margin divided by the peak linear response per unit swing. The smallest such value is the first-order boundary. If the first-order response has a unique and nondegenerate peak, the margin near zero swing is a power series in the swing, with explicit coefficients to fourth order. Under the nearly two-level waveform of a training load, the least margin can switch to another response peak, and the original peak can disappear. If it merges nondegenerately with a neighboring minimum, the margin series converges no further than the swing of the merger, although the orbit remains analytic. The constrained quantity is therefore expanded and truncated at each instant of the cycle, and the least margin is taken afterward. On IEEE 39-bus restoration instances that reach an operating limit under constant reactive demand, the fourth-order prediction is within 0.5% of direct computation on all but two, and within 0.3% wherever the least margin switches peaks. The check by two directly computed orbits detects the two exceptions. In a single-pole model with fixed residue and static margin, admitting a swing at every period requires a decay rate proportional to the swing. The open-source tool GRIP implements the first-order results.

## Summary (pipeline, original wording)

- **Problem:** Synchronous AI training jobs draw power that rises and falls with every iteration.
- **Method:** The iteration period can be close to the periods of electromechanical modes and the response times of governors and excitation.
- **Key result:** Sustained operation is studied on the stable periodic orbit that grows from the operating equilibrium as the swing increases.
- **Claimed novelty:** To first order, the largest swing allowed by a limit that applies at every instant is the static margin divided by the peak linear response per unit swing.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** If it merges nondegenerately with a neighboring minimum, the margin series converges no further than the swing of the merger, although the orbit remains analytic.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50220v1
- **Key numbers:**
  - 39 reported value — On IEEE 39-bus restoration instances that reach an operating limit under constant reactive demand, the fourth-order prediction is within 0.5% of direct computation on all but two, and within 0.3% wher (source: https://arxiv.org/abs/2612.50220v1)
  - 0.5 reported value (%) — On IEEE 39-bus restoration instances that reach an operating limit under constant reactive demand, the fourth-order prediction is within 0.5% of direct computation on all but two, and within 0.3% wher (source: https://arxiv.org/abs/2612.50220v1)
  - 0.3 reported value (%) — On IEEE 39-bus restoration instances that reach an operating limit under constant reactive demand, the fourth-order prediction is within 0.5% of direct computation on all but two, and within 0.3% wher (source: https://arxiv.org/abs/2612.50220v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient, prediction, open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To first order, the largest swing allowed by a limit that applies at every instant is the static margin divided by the peak linear response per unit swing.; The smallest such value is the first-order boundary.; If the first-order response has a unique and nondegenerate peak, the margin near zero swing is a power series in the swing, with explicit coefficients to fourth order.; The check by two directly computed orbits detects the two exceptions.; The open-source tool GRIP implements the first-order results.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
