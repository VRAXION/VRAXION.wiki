# Vraxion

> **Vraxion** /vrak-shun/ - **INSTNCT** /instinct/

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-home-hero.jpg" alt="Vraxion front-door illustration" width="740">
  <br>
  <em>The engineering of the "I"</em>
</p>

Vraxion is building **INSTNCT**: a gradient-free self-wiring architecture that learns by changing its own directed computational graph instead of running backpropagation through a fixed topology.

## Public Wiki Role

This GitHub wiki is a **sanitized public mirror and historical archive**. It is useful for orientation, prior-art context, and claim boundaries, but it is not the sole authority for the current code surface.

The canonical public source of truth is the repository:

- [README.md](https://github.com/VRAXION/VRAXION/blob/main/README.md)
- [VALIDATED_FINDINGS.md](https://github.com/VRAXION/VRAXION/blob/main/VALIDATED_FINDINGS.md)
- [Releases](https://github.com/VRAXION/VRAXION/releases)
- [Public website](https://vraxion.github.io/VRAXION/)

If this wiki and tracked code disagree, **tracked code and the repository README win**.

## Current Public Surface

The public repository is maintained as a prior-art, release, and sanitized evidence surface. It should not be read as a dump of private frontier work.

Current public guidance is:

- **Code truth:** what is tracked on `main`.
- **Release truth:** published GitHub releases.
- **Evidence truth:** reproducible findings in repo-tracked docs and artifacts.
- **Historical material:** retained in the archive timeline, but not automatically active guidance.

Private frontier implementation, review packages, raw training data, full traces, and internal GUI state are intentionally outside this wiki.

## Architecture Summary

INSTNCT is built around a few persistent ideas:

- The learnable object is the graph/substrate, not only weights inside a fixed stack.
- Runs must be reproducible and checkpointed; black-box long runs are invalid evidence.
- Safety and promotion claims must be scoped to the exact tested mechanism.
- Historical findings remain useful, but only code on `main` can be called current public mainline.

## Read Next

- [INSTNCT Architecture](INSTNCT-Architecture) - concise architecture explainer.
- [Public Rust Surface](v5-Rust-Port-Benchmarks) - what the wiki currently exposes about Rust implementation status.
- [Research Archive](Timeline-Archive) - long-form historical chronology and research protocol.
- [Day-to-Day Archive](Day-to-Day-Research-Timeline) - compact historical sync log.
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13) - record of the earlier public-surface cleanup.

## Claim Boundary

This wiki does **not** claim:

- production-ready open-ended assistant behavior,
- trained general-purpose model weights,
- final production dataset completion,
- unrestricted natural-language reasoning,
- PermaCore or TrueGolden promotion,
- hosted SaaS/API readiness,
- or that archived experiments are current defaults.

Treat every claim as scoped to the artifact that proves it.
