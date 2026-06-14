# Vraxion

> **Vraxion** /vræk.ʃən/ ("VRAK-shun") - **INSTNCT** /ˈɪnstɪŋkt/ ("instinct")

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-home-hero.jpg" alt="Vraxion front-door illustration" width="740">
  <br>
  <em>The engineering of the "I"</em>
</p>

Vraxion is building **INSTNCT**: a gradient-free, self-wiring architecture whose learnable object is the directed computational graph itself, not only the weights inside a fixed network.

## Current Mainline

The online source of truth is the GitHub `main` branch.

```text
active_branch = main
current_release = v5.0.0-e79.0
current_main_head = 56a9cf0305c1bfddd0e9b763b5e0d80fc9ec3bca
current_main_subject = Add E85 calc scribe mixed stream integration
latest_released_runtime_slice = a908a838a1119540ed88bc91e10cfcb0bdae92a8
latest_released_runtime_subject = Add training data curriculum readiness gate
base_runtime_slice = 0879a2c004cf6a002bd5639d9cb7a759709a41aa Extract Rust final bake API
```

The latest GitHub release is `v5.0.0-e79.0`. The live `main` branch carries E80-E85 post-release evidence above that release line.

The current winning line is E85 on top of the E79 released Rust runtime chain:

- **E69:** Rust persistent Pocket Library store: registry, tokens, artifacts, ledgers, guarded load, alias survival, tamper/token/ABI/lifecycle/stale-token blocks, concurrent stale-write block, safe promotion, and reload snapshot.
- **E70:** Rust curriculum runner preflight on top of the persistent Pocket Library base.
- **E71:** Rust curriculum queue preflight on top of the runner preflight layer.
- **E72:** Rust curriculum resume preflight on top of the queue layer.
- **E73:** Rust final-bake preflight that validates the locked mechanics from one consolidated binary.
- **E74:** Rust final-bake API extraction that preserves the CLI preflight artifact contract while making the gate reusable from code.
- **E75:** Rust final curriculum pocket-generation runner with preflight gating, progress/checkpoint writeout, resume, and Pocket Library growth.
- **E76:** Rust final training supervisor that runs lanes, writes heartbeat/progress/partial artifacts, and blocks unsafe promotions.
- **E77:** Global Pocket Library merge supervisor that deduplicates lane outputs and records audited global library summaries.
- **E78:** Canonical `final_train` entrypoint that wires supervisor, global merge, final-bake preflight, CI smoke, and release-facing artifact checks into one public command.
- **E79:** Training-data/curriculum readiness gate that validates split/family/capability coverage, score/inference contracts, and blocks `final_train` before global supervisor work if the contract is incomplete.
- **E80:** Dataset-backed pocket capability scoring and promotion evidence.
- **E81:** CALC-SCRIBE v002 multiseed visible-marker training.
- **E82:** CALC-SCRIBE v003 floor-division confirmation.
- **E83:** CALC-SCRIBE v003 LocalGolden promotion/reload evidence.
- **E84:** CALC-SCRIBE visible-trace transfer and negative-scope probe.
- **E85:** CALC-SCRIBE mixed-stream inference integration.

## Public Status

```text
Active branch: main
Latest GitHub release: v5.0.0-e79.0
Current main evidence head: E85 CALC-SCRIBE mixed-stream integration
Historical branch heads: archived under archive/branches/2026-06-13/*
Repo snapshot before public-surface cleanup: archive/repo/pre-e74-public-surface-cleanup-2026-06-13
Wiki backup before cleanup: archive/wiki/pre-consolidation-2026-06-13
```

The public surface is consolidated around the current Rust mainline, current tracked evidence, and current latest release. Older wiki pages, releases, and branch refs are historical material, not active product guidance, unless they are explicitly carried forward by the timeline or current implementation pages.

## Read Next

- [INSTNCT Architecture](INSTNCT-Architecture) - implementation-facing architecture page.
- [Rust Implementation Surface](v5-Rust-Port-Benchmarks) - Rust validation and implementation history.
- [Research Process & Archive](Timeline-Archive) - canonical chronology, evidence rules, reversals, and retained proof trail.
- [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline) - compact day log.
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13) - branch/wiki cleanup manifest.
- [GitHub repository](https://github.com/VRAXION/VRAXION) - code source of truth.
- [Public website](https://vraxion.github.io/VRAXION/) - polished public front door.

## Claim Boundary

Current mainline claims must match code and tracked evidence on `main`. Historical probes, archived branches, and removed wiki pages are retained for auditability, but they are not default recommendations and should not be presented as the sellable model unless promoted back into `main` and the protected timeline.

E79 proves a training-data/curriculum readiness contract and fail-fast runtime gate. E80-E85 add scoped CALC-SCRIBE evidence for visible calculation-trace validation in mixed input streams. This is not a claim that the final production dataset, trained weights, GSM8K solving, natural-language word-problem solving, open-ended inference readiness, Core memory, or True Golden promotion are complete.
