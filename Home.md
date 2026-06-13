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
current_release = v5.0.0-e75.0
current_main_head = c7efddcdaf69737e761b57216cb58694f6799b6d
runtime_slice = 3f519732949b73d5b55ae90a740381ca81143948
runtime_subject = Add Rust final curriculum runner
base = 0879a2c004cf6a002bd5639d9cb7a759709a41aa Extract Rust final bake API
base-2 = 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b Add Rust final bake preflight
base-3 = fffc5a438078592c7ca97fd9a840fa5a7948b353 Add Rust curriculum resume preflight
base-4 = c9dcad0153d92ab3c3d2e4d89b4d1db259e94200 Add Rust curriculum queue preflight
base-5 = 9accc081855c6bfd960b25e8b1d85b78031fa62f Add Rust curriculum runner preflight
base-6 = 8b00c352128b67fe6263258ac4a8ace7b4e082b6 Consolidate persistent pocket library in Rust
```

Public docs commits may sit above the runtime slice on `main`; the runtime identity is the E75 commit above until a newer runtime slice is promoted.

The current winning line is E75 on top of E74, E73, E72, E71, E70, and E69:

- **E69:** Rust persistent Pocket Library store: registry, tokens, artifacts, ledgers, guarded load, alias survival, tamper/token/ABI/lifecycle/stale-token blocks, concurrent stale-write block, safe promotion, and reload snapshot.
- **E70:** Rust curriculum runner preflight on top of the persistent Pocket Library base.
- **E71:** Rust curriculum queue preflight on top of the runner preflight layer.
- **E72:** Rust curriculum resume preflight on top of the queue layer.
- **E73:** Rust final-bake preflight that validates the locked mechanics from one consolidated binary.
- **E74:** Rust final-bake API extraction that preserves the CLI preflight artifact contract while making the gate reusable from code.
- **E75:** Rust final curriculum pocket-generation runner with preflight gating, progress/checkpoint writeout, resume, and Pocket Library growth.

## Public Status

```text
Active branch: main
Current GitHub release: v5.0.0-e75.0
Historical branch heads: archived under archive/branches/2026-06-13/*
Repo snapshot before public-surface cleanup: archive/repo/pre-e74-public-surface-cleanup-2026-06-13
Wiki backup before cleanup: archive/wiki/pre-consolidation-2026-06-13
```

The public surface is consolidated around the current Rust mainline. Older wiki pages, releases, and branch refs are historical material, not active product guidance, unless they are explicitly carried forward by the timeline or current implementation pages.

## Read Next

- [INSTNCT Architecture](INSTNCT-Architecture) - implementation-facing architecture page.
- [Rust Implementation Surface](v5-Rust-Port-Benchmarks) - Rust validation and implementation history.
- [Research Process & Archive](Timeline-Archive) - canonical chronology, evidence rules, reversals, and retained proof trail.
- [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline) - compact day log.
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13) - branch/wiki cleanup manifest.
- [GitHub repository](https://github.com/VRAXION/VRAXION) - code source of truth.
- [Public website](https://vraxion.github.io/VRAXION/) - polished public front door.

## Claim Boundary

Current mainline claims must match code on `main`. Historical probes, archived branches, and removed wiki pages are retained for auditability, but they are not default recommendations and should not be presented as the sellable model unless promoted back into `main` and the protected timeline.
