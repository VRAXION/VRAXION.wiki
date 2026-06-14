# INSTNCT Architecture

**Architecture line:** INSTNCT ("instinct")

INSTNCT is the current Vraxion architecture line: a Rust-first, gradient-free system that treats the learnable object as a governed computational substrate rather than a fixed layer stack.

## Current Mainline

The source of truth is GitHub `main`.

```text
active_branch = main
current_main_head = 56a9cf0305c1bfddd0e9b763b5e0d80fc9ec3bca
current_main_subject = Add E85 calc scribe mixed stream integration
latest_release = v5.0.0-e79.0
latest_released_runtime_slice = a908a838a1119540ed88bc91e10cfcb0bdae92a8
latest_released_runtime_subject = Add training data curriculum readiness gate
base_runtime_slice = 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e E78 canonical final_train entrypoint
```

The current stack is:

```text
E69  persistent Pocket Library store
E70  curriculum runner preflight
E71  curriculum queue preflight
E72  curriculum resume preflight
E73  final-bake preflight
E74  reusable final-bake API extraction
E75  final curriculum pocket-generation runner
E76  final training supervisor
E77  global Pocket Library merge supervisor
E78  canonical final_train entrypoint
E79  training data/curriculum readiness gate
E80  dataset-backed pocket capability scoring evidence
E81  CALC-SCRIBE v002 multiseed visible-marker training
E82  CALC-SCRIBE v003 floor-division confirmation
E83  CALC-SCRIBE v003 LocalGolden promotion/reload
E84  CALC-SCRIBE transfer and negative-scope probe
E85  CALC-SCRIBE mixed-stream inference integration
```

## What Is Current

The sellable line is no longer the older beta/grower/byte-pipeline story. The active architecture surface is now the Rust Pocket Library plus curriculum execution layer, with post-release evidence for one governed scoped Pocket:

- Pocket registry, tokens, artifacts, and ledgers.
- Guarded load and reload snapshot checks.
- Alias survival, tamper block, token block, ABI block, lifecycle block, stale-token block.
- Concurrent stale-write block.
- Safe promotion.
- Curriculum runner preflight.
- Curriculum queue preflight.
- Curriculum resume preflight.
- Unified final-bake preflight.
- Reusable final-bake library API.
- Final curriculum runner with progress, checkpoint, resume, and Pocket Library growth artifacts.
- Final training supervisor with lane-level progress, heartbeat, partial summaries, and guarded promotion checks.
- Global Pocket Library merge supervisor with duplicate blocking and audited global library summaries.
- Canonical `final_train` command that wires preflight, supervised lanes, global merge, and release-facing artifact checks.
- Training-data/curriculum readiness gate that validates split/family/capability coverage, score policy, inference target coverage, curriculum digest, and candidate rotation before supervised training work.
- CALC-SCRIBE v003 governed LocalGolden evidence for visible calculation-trace validation.
- Mixed-stream routing that only calls CALC-SCRIBE when explicit visible trace framing exists.

## Runtime Shape

```text
Pocket Library store
  -> guarded active set
  -> curriculum runner
  -> queued curriculum rows
  -> resumable checkpoint/progress stream
  -> unified final-bake gate
  -> reusable final-bake API
  -> training data/curriculum readiness gate
  -> deterministic final curriculum runner
  -> lane-level final training supervisor
  -> global Pocket Library merge supervisor
  -> canonical final_train entrypoint
  -> scoped pocket validation evidence
  -> audited write-back only after successful promotion
```

The important boundary is governance: the system must be able to load a known-good active set, run curriculum work, write progress continuously, resume from checkpoints, reject unsafe or stale writes, and avoid overbroad pocket calls outside the tested scope.

## Claim Boundary

| Claim type | Current status |
|---|---|
| Rust persistent Pocket Library | Current mainline |
| Curriculum runner/queue/resume/final-bake preflights | Current mainline |
| Reusable final-bake Rust API | Current mainline |
| Final curriculum pocket-generation runner | Current mainline |
| Final training supervisor | Current mainline |
| Global Pocket Library merge supervisor | Current mainline |
| Canonical `final_train` entrypoint | Current mainline |
| Training-data/curriculum readiness gate | Latest GitHub release |
| CALC-SCRIBE visible calc-trace validation | Current post-release main evidence |
| Mixed-stream CALC-SCRIBE routing | Current post-release main evidence |
| GSM8K / natural-language word-problem solving | Not claimed by this page |
| Final production dataset / trained weights / open-ended inference | Not claimed by this page |
| Core memory / True Golden | Not claimed by this page |
| Older byte-unit / merger pipeline | Historical research, preserved in timeline |
| Older beta release claims | Historical release trail, not the current sales surface |
| Consciousness or open-domain assistant claims | Not claimed by this page |

## Read Next

- [Rust Implementation Surface](v5-Rust-Port-Benchmarks)
- [Research Process & Archive](Timeline-Archive)
- [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline)
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13)
