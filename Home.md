# Vraxion

> **Vraxion** /vræk.ʃən/ ("VRAK-shun") - **INSTNCT** /ˈɪnstɪŋkt/ ("instinct")

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-home-hero.jpg" alt="Vraxion front-door illustration" width="740">
  <br>
  <em>The engineering of the "I"</em>
</p>

Vraxion is building **INSTNCT**: a gradient-free, self-wiring architecture whose learnable object is the directed computational graph itself, not only the weights inside a fixed network.

## Current Mainline

The online source of truth is the GitHub `main` branch. The current Rust runtime slice on that branch is:

```text
active_branch = main
current_release = v5.0.0-e79.0
current_main_head = 092233a61f79d304aa49467eb76f9f3357403d5d
runtime_slice = a908a838a1119540ed88bc91e10cfcb0bdae92a8
runtime_subject = Add training data curriculum readiness gate
base = 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e Add canonical final train entrypoint
base-2 = 7e91aaaa8a5e1571f60d06baa0b00c56e096c5cc Add global Pocket Library merge supervisor
base-3 = 3b44cfe0a246ce19677c595143877af27c381c6e Add Rust final training supervisor
base-4 = 3f519732949b73d5b55ae90a740381ca81143948 Add Rust final curriculum runner
base-5 = 0879a2c004cf6a002bd5639d9cb7a759709a41aa Extract Rust final bake API
base-6 = 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b Add Rust final bake preflight
base-7 = fffc5a438078592c7ca97fd9a840fa5a7948b353 Add Rust curriculum resume preflight
base-8 = c9dcad0153d92ab3c3d2e4d89b4d1db259e94200 Add Rust curriculum queue preflight
base-9 = 9accc081855c6bfd960b25e8b1d85b78031fa62f Add Rust curriculum runner preflight
base-10 = 8b00c352128b67fe6263258ac4a8ace7b4e082b6 Consolidate persistent pocket library in Rust
```

Public docs commits may sit above the runtime slice on `main`; the runtime identity is the E79 commit above until a newer runtime slice is promoted.

The current winning line is E79 on top of E78, E77, E76, E75, E74, E73, E72, E71, E70, and E69:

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

## Public Status

```text
Active branch: main
Current GitHub release: v5.0.0-e79.0
Historical branch heads: archived under archive/branches/2026-06-13/*
Repo snapshot before public-surface cleanup: archive/repo/pre-e74-public-surface-cleanup-2026-06-13
Wiki backup before cleanup: archive/wiki/pre-consolidation-2026-06-13
```

The public surface is consolidated around the current Rust mainline and current latest release. Older wiki pages, releases, and branch refs are historical material, not active product guidance, unless they are explicitly carried forward by the timeline or current implementation pages.

## Read Next

- [INSTNCT Architecture](INSTNCT-Architecture) - implementation-facing architecture page.
- [Rust Implementation Surface](v5-Rust-Port-Benchmarks) - Rust validation and implementation history.
- [Research Process & Archive](Timeline-Archive) - canonical chronology, evidence rules, reversals, and retained proof trail.
- [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline) - compact day log.
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13) - branch/wiki cleanup manifest.
- [GitHub repository](https://github.com/VRAXION/VRAXION) - code source of truth.
- [Public website](https://vraxion.github.io/VRAXION/) - polished public front door.

## Claim Boundary

Current mainline claims must match code on `main`. Historical probes, archived branches, and removed wiki pages are retained for auditability, but they are not default recommendations and should not be presented as the sellable model unless promoted back into `main` and the protected timeline. E79 proves a training-data/curriculum readiness contract and fail-fast runtime gate; it is not a claim that the final production dataset, trained weights, or open-ended inference readiness are complete.
