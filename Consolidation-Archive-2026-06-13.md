# VRAXION Consolidation Archive - 2026-06-13

Status: branch cleanup complete; wiki public surface reduced; repo public surface reduced; release/metadata surface aligned to E79.

This page records the non-destructive archive layer for the June 13, 2026 GitHub cleanup. The goal is to reduce the public repo and wiki to the current winning line while preserving historical branch heads and wiki content under explicit refs before deletion.

## Source Of Truth

| Surface | Verified state |
|---|---|
| Main repo | `VRAXION/VRAXION` |
| Default branch | `main` |
| Current GitHub release | `v5.0.0-e79.0` |
| Current runtime slice commit | `a908a838a1119540ed88bc91e10cfcb0bdae92a8` |
| Runtime slice subject | `Add training data curriculum readiness gate` |
| Runtime commit date | `2026-06-14T03:07:58+02:00` |
| Current main head | `092233a61f79d304aa49467eb76f9f3357403d5d` (`Align public release surface to E79 readiness`) |
| Current public docs/release alignment date | `2026-06-14T03:12:19+02:00` |
| E78 canonical final_train entrypoint | `5f335cec3502d6c932e2f40c5c5a3a389eb44b7e` (`Add canonical final train entrypoint`) |
| E77 global merge supervisor | `7e91aaaa8a5e1571f60d06baa0b00c56e096c5cc` (`Add global Pocket Library merge supervisor`) |
| E76 final training supervisor | `3b44cfe0a246ce19677c595143877af27c381c6e` (`Add Rust final training supervisor`) |
| E75 final curriculum runner | `3f519732949b73d5b55ae90a740381ca81143948` (`Add Rust final curriculum runner`) |
| E75 release surface head | `c7efddcdaf69737e761b57216cb58694f6799b6d` (`Record E75 release surface`) |
| Legacy ignore cleanup head | `41fc0af81d1aec27220a653fdfc8666f748a228f` (`Prune legacy ignore rules`) |
| Workflow cleanup head | `03629e06ca181983293f4b3892bbd7efac21637d` (`Remove duplicate CodeQL workflow`) |
| E75 docs alignment head | `75bac550d0d0f08e6d88463d3c238a17a0095a18` (`Align public docs with E75 final curriculum runner`) |
| Docs alignment commit date | `2026-06-13T23:21:35+02:00` |
| Repo cleanup head | `1459165ea4531123b5bfeb604bf48cbf9eafcc66` (`Reduce repo to Rust runtime surface`) |
| Repo cleanup commit date | `2026-06-13T23:10:53+02:00` |
| E74 base commit | `0879a2c004cf6a002bd5639d9cb7a759709a41aa` (`Extract Rust final bake API`) |
| E73 base commit | `51cd82a11d8f1d2b98ee3e49538c7c26afdb767b` (`Add Rust final bake preflight`) |
| E72 base commit | `fffc5a438078592c7ca97fd9a840fa5a7948b353` (`Add Rust curriculum resume preflight`) |
| E71 base commit | `c9dcad0153d92ab3c3d2e4d89b4d1db259e94200` (`Add Rust curriculum queue preflight`) |
| E70 base commit | `9accc081855c6bfd960b25e8b1d85b78031fa62f` (`Add Rust curriculum runner preflight`) |
| E69 base commit | `8b00c352128b67fe6263258ac4a8ace7b4e082b6` (`Consolidate persistent pocket library in Rust`) |
| Wiki branch | `master` |
| Wiki pre-cleanup tag | `archive/wiki/pre-consolidation-2026-06-13` |
| Repo pre-cleanup tag | `archive/repo/pre-e74-public-surface-cleanup-2026-06-13` |

## Completed E79 Public Release Alignment

After the E78 entrypoint landed, `main` advanced to E79 and the active public release surface was aligned to the training-data/curriculum readiness gate:

```text
latest GitHub release: v5.0.0-e79.0
release/docs head: 092233a61f79d304aa49467eb76f9f3357403d5d
runtime slice: a908a838a1119540ed88bc91e10cfcb0bdae92a8
runtime subject: Add training data curriculum readiness gate
repo description: E79 training data/curriculum readiness gate + Community Source license
```

The E79 public surface adds the standalone readiness command and the integrated `final_train` fail-fast gate:

```text
cargo run --release -p vraxion-runtime --bin training_data_readiness -- <lanes> <rounds-per-lane> <out-dir>
cargo run --release -p vraxion-runtime --bin final_train -- <lanes> <rounds-per-lane> <out-dir> --preflight-rounds <n> --checkpoint-interval <n>
```

Claim boundary: E79 proves the dataset/curriculum readiness contract and fail-fast runtime gate. It does not claim final production dataset completion, trained weights, or open-ended inference readiness.

## Completed E78 Public Release Alignment

After the June 13 cleanup, `main` advanced through E76, E77, and E78. The active public release surface was then aligned to E78:

```text
latest GitHub release: v5.0.0-e78.0
release/docs head: ecea84d7eac1836ff554ffd2e024ca4e2072df0c
runtime slice: 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e
runtime subject: Add canonical final train entrypoint
repo description: E78 canonical final_train entrypoint + Community Source license
```

The E78 public surface adds the canonical final-training command and release-facing artifact contract:

```text
cargo run --release -p vraxion-runtime --bin final_train -- <lanes> <rounds-per-lane> <out-dir> --preflight-rounds <n> --checkpoint-interval <n>
```

Claim boundary: E78 proves the supervised runtime entrypoint, continuous writeout lifecycle, guarded promotions, and global merge path. It does not claim final production training data, trained weights, or open-ended inference readiness.

## Protected Timeline Pages

These pages are protected from deletion during wiki cleanup:

- `Timeline-Archive.md`
- `Day-to-Day-Research-Timeline.md`
- `Consolidation-Archive-2026-06-13.md`

## Branch Archive Rule

Every non-main remote branch head that existed online after `git fetch --prune` was archived before branch deletion. The archive tag naming rule is:

```text
archive/branches/2026-06-13/<original-branch-name>
```

The archive tag points to the exact branch head commit. Annotated tag messages record original ref, SHA, commit date, merged/unmerged status, ahead/behind counts, and commit subject.

Verified archive count: `52` branch-head tags.

Post-delete verification: `git ls-remote --heads origin` and the GitHub branches API both returned only `main`. The archive tag count remained `52`.

## Branch Deletion Manifest

### Merged Into `origin/main`

These branches had `0` commits ahead of `origin/main` and are deletion-safe after archive tag verification:

```text
codex/d45-robust-support-policy-prototype
codex/d45b-robust-support-policy-audit
codex/d46x-multi-view-ecf-control-barrage
codex/d47-cell-reference-discovery-with-robust-support
codex/d47b-indistinguishable-correlated-support-sanity-check
codex/d48-operator-selection-discovery-with-robust-support
codex/d49-joint-cell-operator-discovery-with-robust-support
codex/d49b-joint-binding-repair
codex/d50-joint-formula-discovery-scale-confirm
codex/d51-mutable-ecf-controller-prototype
codex/d52-mutable-ecf-controller-scale-confirm
codex/d53-mutable-ecf-vraxion-integration
codex/d54-vraxion-mutable-ecf-controller-scale-confirm
codex/d55-sparse-firing-ecf-controller-prototype
codex/d56-sparse-firing-ecf-controller-scale-confirm
codex/d57-canonical-rust-sparse-path-bridge
codex/d58-canonical-rust-sparse-controller-scale-confirm
codex/d59-rust-sparse-ecf-controller-with-mutation
codex/d60-rust-sparse-mutation-learning-signal-probe
codex/d60s-rust-sparse-mutation-safety-fitness-repair
codex/d61-gated-rust-sparse-mutation-scale-confirm
codex/d62-policy-ensemble-ecf-controller-with-learned-gate
codex/d63-rust-sparse-ecf-controller-component-migration
codex/d64-rust-sparse-ipf-diagnostic-layer-prototype
codex/d64b-rust-sparse-ipf-diagnostic-calibration
codex/d64s-score-vector-structure-campaign
codex/d64t-temporal-support-trajectory-audit
codex/d64u-redefine-ipf-diagnostic-claim-set-aggregation-plan
codex/d65-set-invariant-ipf-aggregation-prototype
codex/d65r-aggregation-causal-isolation-cost-frontier-repair
codex/d66-rust-sparse-support-scoring-cost-control
codex/d67-rust-sparse-support-scoring-scale-confirm
codex/d68-counter-support-triage-repair
codex/d68a-counter-support-metric-semantics-audit
codex/d68r-concrete-counter-action-routing-repair
codex/implement-d34-raven-pocket-corridor-suite
codex/implement-d34-raven-pocket-corridor-suite-bzpwnd
codex/implement-d34-raven-pocket-corridor-suite-p2d5vo
codex/implement-d34-raven-pocket-corridor-suite-ybyjdu
```

### Unmerged But Archived

These branches had commits not reachable from `origin/main`. They are still safe to delete as branch refs only after confirming the archive tag exists.

| Branch | Ahead of `main` | Archive tag |
|---|---:|---|
| `codex/e07-binary-flow-matrix-pocket-scheduling` | 67 | `archive/branches/2026-06-13/codex/e07-binary-flow-matrix-pocket-scheduling` |
| `anchorweave-awft001-training-runner` | 52 | `archive/branches/2026-06-13/anchorweave-awft001-training-runner` |
| `codex/d43s-low-margin-noisy-support-sharpening` | 7 | `archive/branches/2026-06-13/codex/d43s-low-margin-noisy-support-sharpening` |
| `codex/d43-raw-support-evidence-extraction-scale-confirm` | 6 | `archive/branches/2026-06-13/codex/d43-raw-support-evidence-extraction-scale-confirm` |
| `codex/d42-raw-support-evidence-extraction-prototype` | 5 | `archive/branches/2026-06-13/codex/d42-raw-support-evidence-extraction-prototype` |
| `codex/d41-rule-family-inference-router-scale-confirm` | 4 | `archive/branches/2026-06-13/codex/d41-rule-family-inference-router-scale-confirm` |
| `codex/d40-rule-family-inference-router-prototype` | 3 | `archive/branches/2026-06-13/codex/d40-rule-family-inference-router-prototype` |
| `codex/d39-learned-router-scale-confirm` | 2 | `archive/branches/2026-06-13/codex/d39-learned-router-scale-confirm` |
| `codex/implement-d34-raven-pocket-corridor-suite-zyrevv` | 2 | `archive/branches/2026-06-13/codex/implement-d34-raven-pocket-corridor-suite-zyrevv` |
| `readout-inactive-detach` | 2 | `archive/branches/2026-06-13/readout-inactive-detach` |
| `anchorweave-awft001-ab-test` | 1 | `archive/branches/2026-06-13/anchorweave-awft001-ab-test` |
| `anchorweave-dataset-scaffold` | 1 | `archive/branches/2026-06-13/anchorweave-dataset-scaffold` |
| `codex/implement-d34-raven-pocket-corridor-suite-53xl5f` | 1 | `archive/branches/2026-06-13/codex/implement-d34-raven-pocket-corridor-suite-53xl5f` |

## Wiki Cleanup Manifest

Wiki content is preserved by `archive/wiki/pre-consolidation-2026-06-13` before any page deletion. The cleanup target is to keep only the current public surfaces and the timeline/archive record.

### Keep Pending Rewrite

These pages are retained until the commercial-facing surface is rewritten or verified current:

```text
Home.md
INSTNCT-Architecture.md
v5-Rust-Port-Benchmarks.md
_Sidebar.md
_Footer.md
```

Timeline-referenced media are also retained until their links are normalized:

```text
pipeline-architecture.svg
seed-sweep-check-2.png
seed-sweep-check-2.svg
tla_accuracy_ceiling.svg
tla_approach_comparison_addition.svg
tla_c19_vs_relu_sweep.svg
tla_circuit_reuse_speedups.svg
tla_edge_cap_sweep.svg
tla_edges_matter_addition.svg
tla_float_gradient_solve_rates.svg
tla_four_topology_reps.svg
tla_fraction_extraction.svg
tla_holographic_capability_map.svg
tla_incremental_build_trace.svg
tla_input_width_sweep.svg
tla_instnct_speedup_by_h.svg
tla_overnight_scaling_depth.svg
tla_paradigm_progression.svg
tla_smoke_port_deltas.svg
```

### Archive/Delete Candidates

These non-timeline pages are historical or stale unless their unique content is promoted into a retained surface:

```text
A-GeometryAuditRevival.md
A-HiddenNatural-Int8-Artifact.md
A-HiddenNaturalMarginPolish.md
A-v2-AB-Compatibility-Gate.md
A-v2-H12-Int8-Geometry-Polish.md
A-v2-Native-Int8-Seed-Sweep.md
AnchorWeave-AnchorCell-Setup.md
Bounded-Release-Status.md
Cognitive-Emergence-Speculative.md
COMPRESSION_LOOP.md
Constructed-Computation.md
Current-Status.md
D10-HDS-Basin-State-Identity-Finding.md
D10-Release-Readiness-Gate.md
D20-Output-Anchor-and-D21-A-Block.md
D9-Latent-Genome-Compiler.md
Grounded-Modular-Self-Controller.md
Interference-Dynamics.md
Local-Constructability-Framework.md
Mutation-Selection-Dynamics.md
Next-Week-Handoff.md
Open-Vocab-Capability-Track.md
Research-Name-Glossary.md
Research-Scoreboard.md
Structured-Chaos-Theory.md
Theory-of-Thought.md
VRAXION-Inventions.md
```

## Completed Branch Cleanup

The following active branch refs were deleted after archive-tag verification:

```text
deleted active non-main branch refs: 52
remaining active branch refs: main
runtime slice at branch cleanup: 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b
archive branch-head tags retained: 52
```

Updated runtime after E79 training data/curriculum readiness gate:

```text
current runtime slice: a908a838a1119540ed88bc91e10cfcb0bdae92a8
current main head: 092233a61f79d304aa49467eb76f9f3357403d5d
current release: v5.0.0-e79.0
current release/docs surface head: 092233a61f79d304aa49467eb76f9f3357403d5d
E78 canonical final_train entrypoint: 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e
E77 global merge supervisor: 7e91aaaa8a5e1571f60d06baa0b00c56e096c5cc
E76 final training supervisor: 3b44cfe0a246ce19677c595143877af27c381c6e
E75 final curriculum runner: 3f519732949b73d5b55ae90a740381ca81143948
legacy ignore cleanup head: 41fc0af81d1aec27220a653fdfc8666f748a228f
workflow cleanup head: 03629e06ca181983293f4b3892bbd7efac21637d
E75 docs alignment head: 75bac550d0d0f08e6d88463d3c238a17a0095a18
current cleanup head: 1459165ea4531123b5bfeb604bf48cbf9eafcc66
```

## Completed Wiki Cleanup Batch 1

The first wiki deletion batch removed stale pages that were either unreferenced or referenced only by the old sidebar. The full content remains preserved in `archive/wiki/pre-consolidation-2026-06-13`.

```text
deleted wiki pages in batch 1: 13
A-GeometryAuditRevival.md
A-HiddenNatural-Int8-Artifact.md
A-HiddenNaturalMarginPolish.md
A-v2-AB-Compatibility-Gate.md
A-v2-H12-Int8-Geometry-Polish.md
A-v2-Native-Int8-Seed-Sweep.md
AnchorWeave-AnchorCell-Setup.md
COMPRESSION_LOOP.md
D9-Latent-Genome-Compiler.md
Research-Name-Glossary.md
Research-Scoreboard.md
Structured-Chaos-Theory.md
VRAXION-Inventions.md
```

## Completed Wiki Cleanup Batch 2

After rewriting `Home.md` around the current Rust mainline, the following stale pages became unreferenced from retained wiki surfaces and were removed. The full content remains preserved in `archive/wiki/pre-consolidation-2026-06-13`.

```text
deleted wiki pages in batch 2: 12
Bounded-Release-Status.md
Cognitive-Emergence-Speculative.md
Constructed-Computation.md
Current-Status.md
D10-HDS-Basin-State-Identity-Finding.md
D10-Release-Readiness-Gate.md
Grounded-Modular-Self-Controller.md
Interference-Dynamics.md
Local-Constructability-Framework.md
Mutation-Selection-Dynamics.md
Next-Week-Handoff.md
Open-Vocab-Capability-Track.md
```

## Completed Wiki Cleanup Batch 3

The legacy `Theory-of-Thought.md` page still linked to pages removed in batch 2. The retained pages now point to `Timeline-Archive.md` and the wiki pre-cleanup tag for theory history, so the legacy page was removed.

```text
deleted wiki pages in batch 3: 1
Theory-of-Thought.md
```

## Completed Wiki Cleanup Batch 4

The D20/D21 detail page was referenced repeatedly from the day-to-day timeline. Those links were replaced with explicit archive text, keeping the compact result trail in the timeline and preserving the full legacy page in the wiki pre-cleanup tag.

```text
deleted wiki pages in batch 4: 1
D20-Output-Anchor-and-D21-A-Block.md
rewritten day-to-day references: 16
```

## Completed Repo Public-Surface Cleanup

The main repository was archived before deletion under:

```text
archive/repo/pre-e74-public-surface-cleanup-2026-06-13
```

Then active `main` was reduced to the current Rust runtime and public evidence
surface.

```text
cleanup commit: 1459165ea4531123b5bfeb604bf48cbf9eafcc66
tracked files before cleanup: 2968
tracked files after cleanup: 70
```

Removed from active `main`:

```text
instnct-core/
Python/
Rust/
tools/
scripts/
data/
tracked output artifacts
stale docs/wiki mirror
stale Pages docs/blocks and docs/playground
product/release draft bundles
non-E73/E74 research residue
```

Retained on active `main`:

```text
vraxion-runtime/
README.md, BETA.md, CHANGELOG.md, VALIDATED_FINDINGS.md
docs/CURRENT_STATUS.md, docs/GETTING_STARTED.md, docs/VERSION.json
E73, E74, and E75 final-bake/final-training evidence docs and artifact samples
legal docs
GitHub Pages front door
```

Validation recorded for the cleanup head:

```text
cargo fmt --check -p vraxion-runtime                         pass
cargo clippy -p vraxion-runtime --all-targets -- -D warnings pass
cargo test --workspace                                       46/46 pass
cargo run --release -p vraxion-runtime --bin final_bake_preflight -- 1000 target/ci/e74_final_bake_smoke
  passed=true
  resume_passed=true
  final_checksum_match=true
  bad_commit_rate=0.000000
  unsafe_promotion_rate=0.000000
git diff --check                                             pass
```

Additional validation recorded for the E75 docs alignment head:

```text
cargo fmt --check -p vraxion-runtime                         pass
cargo clippy -p vraxion-runtime --all-targets -- -D warnings pass
cargo test --workspace                                       47/47 pass
cargo run --release -p vraxion-runtime --bin final_bake_preflight -- 1000 target/ci/e75_final_bake_smoke
  passed=true
  resume_passed=true
  final_checksum_match=true
cargo run --release -p vraxion-runtime --bin final_training_runner -- 1000 target/ci/e75_final_training_smoke --preflight-rounds 100 --checkpoint-interval 100
  passed=true
  completed_queues=1000
  completed_lessons=4000
  promoted_count=4000
  generated_pocket_count=16
  bad_commit_rate=0.000000
  unsafe_promotion_rate=0.000000
  checkpoint_written=true
```

## Completed Release And Metadata Cleanup

The active GitHub release and repository metadata were aligned after repo cleanup so the GitHub front door no longer points at stale beta/Python/CUDA-era surfaces.

```text
latest GitHub release: v5.0.0-e75.0
release title: VRAXION v5.0.0-e75.0 - E75 Rust final curriculum runner
repo description: VRAXION - INSTNCT: Rust self-wiring graph runtime with E75 final curriculum runner and royalty-use Community Source license
repo topics: ai, rust, machine-learning, graph-neural-network, gradient-free, self-wiring, instnct, vraxion, community-source
```

Active metadata removed:

```text
description term removed: noncommercial
topics removed: python, cuda, kernel, infinite, learning, machine, manifold, research, riemann, surface, time
old latest release displaced: v5.0.0-beta.3
old beta release metadata corrected: v5.0.0-beta.3 marked prerelease
```

Validation after final repo cleanup:

```text
stale repo surface rg scan: empty
git diff --check: pass
GitHub Actions on 41fc0af8: CI success, Pages success, CodeQL success
```

## Future Optional Cleanup

1. If a later docs/media pass wants a smaller wiki root, move timeline-referenced media only after links are normalized and the timeline still renders.
2. Cut the next release only after a newer runtime slice passes the same evidence gate.
