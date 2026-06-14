# Rust Implementation Surface

This is the active Rust-facing wiki surface. It intentionally excludes old benchmark tables and beta-era side quests from the active story. Those details are preserved in `archive/wiki/pre-consolidation-2026-06-13` and summarized in [Research Process & Archive](Timeline-Archive).

## Current Source Of Truth

```text
repo = VRAXION/VRAXION
active_branch = main
runtime_slice = 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e
runtime_subject = Add canonical final train entrypoint
base_runtime_slice = 7e91aaaa8a5e1571f60d06baa0b00c56e096c5cc E77 global Pocket Library merge supervisor
```

## Current Rust Mainline

| Slice | Commit | Purpose |
|---|---|---|
| E69 | `8b00c352` | Persistent Pocket Library store |
| E70 | `9accc081` | Curriculum runner preflight |
| E71 | `c9dcad01` | Curriculum queue preflight |
| E72 | `fffc5a43` | Curriculum resume preflight |
| E73 | `51cd82a1` | Unified Rust final-bake preflight |
| E74 | `0879a2c0` | Final-bake library API extraction |
| E75 | `3f519732` | Final curriculum pocket-generation runner |
| E76 | `3b44cfe0` | Rust final training supervisor |
| E77 | `7e91aaaa` | Global Pocket Library merge supervisor |
| E78 | `5f335cec` | Canonical `final_train` entrypoint |

## Current Validation Surface

The current validation story is the E69-E78 chain:

- Persistent store: registry, token/artifact/ledger handling, guarded load, alias survival, safety blockers, safe promotion, reload snapshot.
- Runner preflight: loads active set, runs curriculum path, writes audited progress/results.
- Queue preflight: handles queued curriculum rows and queue-level progress.
- Resume preflight: proves checkpoint/progress resume behavior rather than treating long runs as black boxes.
- Final-bake preflight: validates the locked body/text/registry/manager+mutation/library/resume chain from one Rust binary.
- Final-bake API: exposes the same validation gate as a reusable Rust module while preserving the CLI progress/result/report artifact contract.
- Final curriculum runner: runs deterministic curriculum queues through Pocket Library growth with progress, checkpoint, partial summary, final result, library summary, report, and resume artifacts.
- Final training supervisor: runs lane-level final training work with continuous progress, heartbeat, lane summaries, and guarded promotion checks.
- Global merge supervisor: deduplicates lane candidates, blocks redundant clones, and records global library summaries.
- Canonical final-train entrypoint: exposes the E76/E77 stack as `cargo run --release -p vraxion-runtime --bin final_train -- ...` and is covered by CI smoke artifact checks.

The resume and final-bake layers matter because long runs must continuously write partial outcomes. A run that only reports at the end is not acceptable for the current operating model.

E78 does not claim final production dataset readiness, trained weights, or open-ended inference readiness. It claims the audited runtime entrypoint and writeout lifecycle needed before those final-training inputs can be run safely.

## Historical Material

Older Rust pages previously carried beta release notes, byte-pipeline notes, grower-era benchmark tables, C19/EP experiments, and many negative/side-quest results. They are no longer active public guidance.

Historical material is retained in:

- `archive/wiki/pre-consolidation-2026-06-13`
- [Research Process & Archive](Timeline-Archive)
- Git history of `VRAXION/VRAXION`

## Read Next

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Research Process & Archive](Timeline-Archive)
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13)
