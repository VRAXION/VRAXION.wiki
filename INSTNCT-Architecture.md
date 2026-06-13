# INSTNCT Architecture

**Architecture line:** INSTNCT ("instinct")

INSTNCT is the current Vraxion architecture line: a Rust-first, gradient-free system that treats the learnable object as a governed computational substrate rather than a fixed layer stack.

## Current Mainline

The source of truth is GitHub `main`. The current Rust runtime slice on that branch is:

```text
active_branch = main
runtime_slice = 3f519732949b73d5b55ae90a740381ca81143948
runtime_subject = Add Rust final curriculum runner
base_runtime_slice = 0879a2c004cf6a002bd5639d9cb7a759709a41aa E74 Rust final bake API extraction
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
```

## What Is Current

The sellable line is no longer the older beta/grower/byte-pipeline story. The active architecture surface is now the Rust Pocket Library plus curriculum execution layer:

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

## Runtime Shape

```text
Pocket Library store
  -> guarded active set
  -> curriculum runner
  -> queued curriculum rows
  -> resumable checkpoint/progress stream
  -> unified final-bake gate
  -> reusable final-bake API
  -> deterministic final curriculum runner
  -> audited write-back only after successful promotion
```

The important boundary is governance: the system must be able to load a known-good active set, run curriculum work, write progress continuously, resume from checkpoints, and reject unsafe or stale writes.

## Claim Boundary

| Claim type | Current status |
|---|---|
| Rust persistent Pocket Library | Current mainline |
| Curriculum runner/queue/resume/final-bake preflights | Current mainline |
| Reusable final-bake Rust API | Current mainline |
| Final curriculum pocket-generation runner | Current mainline |
| Older byte-unit / merger pipeline | Historical research, preserved in timeline |
| Older beta release claims | Historical release trail, not the current sales surface |
| Consciousness or open-domain assistant claims | Not claimed by this page |

## Read Next

- [Rust Implementation Surface](v5-Rust-Port-Benchmarks)
- [Research Process & Archive](Timeline-Archive)
- [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline)
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13)
