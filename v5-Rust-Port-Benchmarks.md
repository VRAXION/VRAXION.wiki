# Rust Implementation Surface

This is the active Rust-facing wiki surface. It intentionally excludes old benchmark tables and beta-era side quests from the active story. Those details are preserved in `archive/wiki/pre-consolidation-2026-06-13` and summarized in [Research Process & Archive](Timeline-Archive).

## Current Source Of Truth

```text
repo = VRAXION/VRAXION
active_branch = main
current_main_head = 56a9cf0305c1bfddd0e9b763b5e0d80fc9ec3bca
current_main_subject = Add E85 calc scribe mixed stream integration
latest_release = v5.0.0-e79.0
latest_released_runtime_slice = a908a838a1119540ed88bc91e10cfcb0bdae92a8
latest_released_runtime_subject = Add training data curriculum readiness gate
base_runtime_slice = 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e E78 canonical final_train entrypoint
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
| E80 | `6c4181cf` | Dataset-backed scoring evidence |
| E81 | `b4335206` | CALC-SCRIBE v002 multiseed training |
| E82 | `3914a64a` | CALC-SCRIBE v003 floor-division confirm |
| E83 | `4370bacc` | CALC-SCRIBE v003 LocalGolden reload |
| E84 | `0a06c153` | CALC-SCRIBE transfer/negative-scope probe |
| E85 | `56a9cf03` | CALC-SCRIBE mixed-stream integration |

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

E80-E85 add the current post-release evidence layer:

- Dataset-backed pocket capability scoring and promotion evidence.
- CALC-SCRIBE v002 and v003 visible marker training.
- Floor-division failure closure.
- LocalGolden promotion/reload evidence with governance blockers.
- Transfer across explicit visible calc-trace marker formats.
- Mixed-stream routing that calls CALC-SCRIBE only for visible trace inputs and no-calls natural text without trace framing.

The resume and final-bake layers matter because long runs must continuously write partial outcomes. A run that only reports at the end is not acceptable for the current operating model.

E85 does not claim final production dataset completion, trained weights, GSM8K solving, natural-language word-problem solving, Core memory, True Golden promotion, or open-ended inference readiness. It claims scoped visible calculation-trace validation with explicit negative controls.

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
