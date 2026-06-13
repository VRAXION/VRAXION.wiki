# Rust Implementation Surface

This is the active Rust-facing wiki surface. It intentionally excludes old benchmark tables and beta-era side quests from the active story. Those details are preserved in `archive/wiki/pre-consolidation-2026-06-13` and summarized in [Research Process & Archive](Timeline-Archive).

## Current Source Of Truth

```text
repo = VRAXION/VRAXION
active_branch = main
runtime_slice = 3f519732949b73d5b55ae90a740381ca81143948
runtime_subject = Add Rust final curriculum runner
base_runtime_slice = 0879a2c004cf6a002bd5639d9cb7a759709a41aa E74 Rust final bake API extraction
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

## Current Validation Surface

The current validation story is the E69-E75 chain:

- Persistent store: registry, token/artifact/ledger handling, guarded load, alias survival, safety blockers, safe promotion, reload snapshot.
- Runner preflight: loads active set, runs curriculum path, writes audited progress/results.
- Queue preflight: handles queued curriculum rows and queue-level progress.
- Resume preflight: proves checkpoint/progress resume behavior rather than treating long runs as black boxes.
- Final-bake preflight: validates the locked body/text/registry/manager+mutation/library/resume chain from one Rust binary.
- Final-bake API: exposes the same validation gate as a reusable Rust module while preserving the CLI progress/result/report artifact contract.
- Final curriculum runner: runs deterministic curriculum queues through Pocket Library growth with progress, checkpoint, partial summary, final result, library summary, report, and resume artifacts.

The resume and final-bake layers matter because long runs must continuously write partial outcomes. A run that only reports at the end is not acceptable for the current operating model.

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
