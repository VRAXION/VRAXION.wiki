# Research Intake - VRA-43 Deep Web Research (2026-02-05)

> **Hidden raw archive page.** This page preserves memory-stability intake detail and source-integrity notes that are too specific for canon prose. Use [Timeline & Archive](Timeline-Archive) for chronology and [Theory of Thought](Theory-of-Thought) or [Validated Findings](Validated-Findings) for promoted claims.

![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg) ![DRAFT](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/draft.svg)

**Stage:** Hypotheses

This page is a cleaned intake of an internal deep web research report for
**VRA-43 (Memory Stability)**.

## Source integrity

- Source file (internal intake): `deep-research-report (4).md`
- SHA256: `FA77FCFF2E43AD20EAE1154BB60FF0069279DD9071666E1875900F58CAE39514`
- Imported: 2026-02-05

## What survives triage (decision log)

**Verdict: PARTIAL KEEP.**

Keep only ideas that:
- are **deterministic under fixed seeds**,
- are **cheap to A/B**,
- and directly target **stability / drift** without adding inference-time
complexity.

### Keep (E1 probe candidates)

1) **Deterministic multi-view consistency (H2)**
- Two deterministic "views" of the same sample (symmetry/perturbation you claim
  preserves semantics).
- Add a consistency loss (start output-level: logits / predicted distribution).
- Avoid EMA teacher networks at E1 to keep dynamics simple and deterministic.

2) **Deterministic noise anneal schedule (H3)**
- Step-scheduled explore -> consolidate.
- Prefer: annealed gradient noise; alternative: early-dropout schedule (on early,
  off late).
- Explicitly forbid validation-feedback control loops at E1.

### Park (do not pursue now)

- **Geometry-heavy "curved latent"** machinery (RiemannInfer-like manifold
  construction + geodesics/path planning): too heavy for fast falsification and
  primarily framed as inference-time planning.
- **Curvature-triggered sharpness penalties**: sharpness itself is slippery in
  deep nets; gating introduces speculative control loops.
- **Anchor/prototype atlas / territory assignment**: proven components exist,
  but assignment/routing instability risk is high and tends to be slow to
  stabilize.

## External reference validation: RiemannInfer

- **Reality check:** the RiemannInfer paper exists (Scientific Reports).
- **What it is:** primarily an inference-time / post-hoc geometric planning
  framework (dimensionality reduction -> manifold construction -> shortest-path
  planning), not a lightweight training-time regularizer.
- **Reproducibility:** weak (no clear public code artifact in the paper text; data
  described as "available upon request").

Conclusion: treat it as **inspiration only** unless/until there is a small,
reproducible training-time slice that is cheap to A/B.

## Two kill-fast probe specs (what "E1" means here)

These are written to minimize ambiguity and maximize falsifiability.

### Probe A: 2-view deterministic consistency (output-level first)

- **Change:** add a second deterministic view and a consistency loss.
- **Measure:**
  - disjoint eval (primary)
  - stability/drift proxy (secondary)
  - determinism check (same seed/config => identical eval)
- **Kill-fast:** stop after 10-20% of the usual steps if disjoint regresses beyond
  baseline variance or stability does not improve directionally.
- **Guardrails:** view generation must be a pure function of (seed, step, sample
  id); no adaptive augmentation logic.

### Probe B: deterministic noise anneal (single channel)

- **Change:** pick one noise channel and schedule it as a pure function of step:
  - preferred: gradient noise schedule sigma(t) -> 0
  - alternative: dropout schedule (on early, off late)
- **Measure:** disjoint eval + stability metric + training health.
- **Kill-fast:** if no directional improvement by the time anneal reaches its
  consolidation phase, stop.

## References (URLs)

- RiemannInfer (Scientific Reports, 2026-01-29): https://www.nature.com/articles/s41598-026-37328-x
- Mean Teacher (consistency regularization): https://arxiv.org/abs/1703.01780
- FixMatch (consistency + pseudo-labels): https://arxiv.org/abs/2001.07685
- VAT (local smoothness): https://arxiv.org/abs/1507.00677
- Adding Gradient Noise Improves Learning for Very Deep Networks: https://arxiv.org/abs/1511.06807
- Dropout: A Simple Way to Prevent Neural Networks from Overfitting: https://jmlr.org/papers/v15/srivastava14a.html

