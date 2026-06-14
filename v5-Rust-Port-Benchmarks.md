# Rust Implementation Surface

This is the active Rust-facing wiki surface. It intentionally excludes old benchmark tables and beta-era side quests from the active story. Those details are preserved in `archive/wiki/pre-consolidation-2026-06-13` and summarized in [Research Process & Archive](Timeline-Archive).

## Current Source Of Truth

```text
repo = VRAXION/VRAXION
active_branch = main
current_evidence_anchor = 05415f5b06a43440742715ea93a5e2ec97632f21
current_evidence_subject = Add E113 FineWeb light stress recycle probe
latest_release = v5.0.0-e79.0
latest_released_runtime_slice = a908a838a1119540ed88bc91e10cfcb0bdae92a8
latest_released_runtime_subject = Add training data curriculum readiness gate
```

## Current Rust Mainline And Evidence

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
| E79 | `a908a838` | Training data/curriculum readiness gate |
| E80-E85 | `56a9cf03` | CALC-SCRIBE visible calculation-trace and mixed-stream evidence |
| E86-E89 | `a6935e61` | LocalGolden curriculum, active-set selection, survival, naming lock |
| E90-E106 | `b75c64cb` | Operator curriculum expansions |
| E107 | `1fcdf954` | Operator survival/regression gauntlet |
| E108 | `0389c211` | External transfer no-harm gauntlet |
| E109 | `555c5006` | Rank ladder and GoldenWatch policy |
| E110 | `b378c2c5` | Silver-to-Gold scoped probation wave |
| E111 | `d71e3657` | Bronze mutation/prune scoped Gold conversion wave |
| E112 | `9de33241` | Gold-to-CoreMemoryCandidate prune-heavy probation wave |
| E113 | `05415f5b` | FineWeb light stress hard mutation/recycle probe |

## Current Validation Surface

The released validation story is the E69-E79 chain:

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
- Training-data/curriculum readiness: validates 24 curriculum lessons across train/validation/adversarial splits, 8 families, 8 capability signatures, score policy, inference target coverage, and full candidate rotation before `final_train` starts global supervisor work.

E80-E113 add the current post-release evidence layer:

- CALC-SCRIBE visible calculation-trace validation and mixed-stream no-call routing.
- LocalGolden seeded curriculum, sparse active-set selection, survival gauntlet, and Operator naming/schema lock.
- Operator curriculum expansions from E90 through E106.
- E107/E108 survival, transfer, and negative-scope no-harm gauntlets.
- E109-E112 rank probation through 136 scoped CoreMemoryCandidate operators.
- E113 FineWeb-Edu 100k light stress/recycle: baseline 2,624 hard negatives across 88 operators; selected recycled variants 0 hard negatives and 0 neutral waste.

The resume and final-bake layers matter because long runs must continuously write partial outcomes. A run that only reports at the end is not acceptable for the current operating model.

E113 does not claim final production dataset completion, trained weights, GSM8K solving, natural-language word-problem solving, PermaCore, TrueGolden promotion, or open-ended inference readiness. It claims scoped post-release Operator evidence and a light FineWeb stress/recycle result with explicit boundaries.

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
