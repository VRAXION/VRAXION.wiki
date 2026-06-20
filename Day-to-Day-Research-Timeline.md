# VRAXION Day-to-Day Research Timeline

Last updated as active log: 2026-06-14

Archive notice: this page is preserved as a historical day-to-day sync record. It is not the current live project tracker. For the current public source, use the repository `README.md` and tracked code on `main`.

This was the compact public sync surface for the research thread at the time it was written. Finished gates are marked as done. Running cleanup or experiments are historical notes, not live status. Generated run data belongs in explicit local or `target/` paths and is not tracked by default.

## Historical Snapshot

```text
Release-ready mainline cleanup plus E113 evidence alignment:
[==========] branch/archive/wiki/repo/release/metadata surface reduced and verified; E113 evidence anchor recorded

[1] Winning mainline
    DONE: E69 pushed to main
    DONE: E70 pushed to main on top of E69
    DONE: E71 pushed to main on top of E70
    DONE: E72 pushed to main on top of E71
    DONE: E73 pushed to main on top of E72
    DONE: E74 pushed to main on top of E73
    DONE: E75 pushed to main on top of E74
    DONE: E76 pushed to main on top of E75
    DONE: E77 pushed to main on top of E76
    DONE: E78 pushed to main on top of E77
    DONE: E79 pushed to main on top of E78
    DONE: runtime slice = a908a838 Add training data curriculum readiness gate
    DONE: cleanup head = 1459165e Reduce repo to Rust runtime surface
    DONE: docs alignment head = 75bac550 Align public docs with E75 final curriculum runner
    DONE: workflow cleanup head = 03629e06 Remove duplicate CodeQL workflow
    DONE: ignore cleanup head = 41fc0af8 Prune legacy ignore rules
    DONE: release surface head = c7efddcd Record E75 release surface
    DONE: E78 public docs/release alignment head = ecea84d7 Align public release surface to E78 final train
    DONE: E79 runtime head = a908a838 Add training data curriculum readiness gate
    DONE: E79 public docs/release alignment head = 092233a6 Align public release surface to E79 readiness
    DONE: E80 pushed to main on top of E79
    DONE: E81 pushed to main on top of E80
    DONE: E82 pushed to main on top of E81
    DONE: E83 pushed to main on top of E82
    DONE: E84 pushed to main on top of E83
    DONE: E85 pushed to main on top of E84
    DONE: E86-E113 pushed to main as governed post-release Operator evidence
    DONE: current evidence anchor = 05415f5b Add E113 FineWeb light stress recycle probe
    DONE: latest GitHub release = v5.0.0-e79.0

[2] Branch preservation before deletion
    DONE: 52 online non-main branch heads archived under archive/branches/2026-06-13/*
    DONE: 52 active non-main branch refs deleted after archive verification
    DONE: online active branch list now contains only main

[3] Wiki cleanup
    DONE: Timeline-Archive.md and Day-to-Day-Research-Timeline.md located and protected
    DONE: full wiki state archived under archive/wiki/pre-consolidation-2026-06-13
    DONE: sidebar minimized and 13 stale wiki pages deleted in batch 1
    DONE: Home rewritten and 12 stale wiki pages deleted in batch 2
    DONE: legacy Theory-of-Thought page deleted in batch 3 after link rewrite
    DONE: D20 detail links rewritten and D20 page deleted in batch 4
    DONE: active wiki pages advanced to the E79 runtime slice after the June 13 cleanup record
    DONE: active wiki pages advanced again to E113 evidence while keeping E79 as latest release

[4] Repo public-surface cleanup
    DONE: pre-cleanup repo snapshot archived under archive/repo/pre-e74-public-surface-cleanup-2026-06-13
    DONE: tracked files reduced 2968 -> 70
    DONE: stale instnct-core/Python/Rust SDK/tools/scripts/probes/data/output/docs residue removed
    DONE: retained vraxion-runtime, current docs, E73/E74/E75 evidence, legal, and Pages front door
    DONE: legacy .gitignore rules for removed instnct/Python/Rust/output surfaces pruned

[5] Release and metadata cleanup
    DONE: GitHub latest release moved from old beta to v5.0.0-e75.0
    DONE: old v5.0.0-beta.3 release marked prerelease instead of stable latest
    DONE: repo description advanced from E75 runtime wording to E78 canonical final_train wording
    DONE: repo topics reduced to current Rust/AI/self-wiring/INSTNCT surface
    DONE: GitHub latest release moved from v5.0.0-e75.0 to v5.0.0-e78.0
    DONE: repo description aligned to E78 canonical final_train entrypoint
    DONE: GitHub latest release moved from v5.0.0-e78.0 to v5.0.0-e79.0
    DONE: repo description aligned to E79 training data/curriculum readiness gate
    DONE: repo description aligned to E79 release + E113 current evidence

[6] Commercial readiness target
    Keep only E79+ mainline code/evidence, current public docs, protected timeline/archive pages,
    and explicit archive refs for historical material.
    Next gate: decide whether E80-E113 becomes a release or stays post-release evidence.
```

## Day-by-Day Timeline

## 2026-06-14 - E109-E113 Operator rank and FineWeb stress evidence

- Online source of truth advanced after the E79 release:

```text
repo: VRAXION/VRAXION
branch: main
latest_release: v5.0.0-e79.0
current_evidence_anchor: 05415f5b06a43440742715ea93a5e2ec97632f21 Add E113 FineWeb light stress recycle probe
latest_released_runtime_slice: a908a838a1119540ed88bc91e10cfcb0bdae92a8 Add training data curriculum readiness gate
```

- E109-E113 post-release evidence:

```text
E109 rank ladder: 14 Gold, 35 Silver, 87 Bronze, 0 DiamondCandidate, 0 RedFlag, 3 Deprecated
E110 Silver-to-Gold: 35/35 promoted, 0 hard negatives
E111 Bronze mutation/prune: 87/87 scoped Gold variant promotions, 0 hard negatives
E112 Gold-to-CoreMemoryCandidate: 136/136 qualified, 0 hard negatives
E113 FineWeb light stress: baseline hard negatives = 2624 across 88 operators
E113 selected recycled variants: hard negatives = 0, neutral waste = 0
```

- Claim boundary:

```text
Allowed: scoped post-release Operator rank/probation evidence plus a light FineWeb-Edu stress/recycle result.
Not claimed: PermaCore, TrueGolden, final training, public API readiness, hosted SaaS,
open-domain assistant readiness, GSM8K solving, consciousness, or sentience.
```

## 2026-06-14 - E80-E85 CALC-SCRIBE scoped validation evidence

- Online source of truth advanced after the E79 release:

```text
repo: VRAXION/VRAXION
branch: main
latest_release: v5.0.0-e79.0
current_main_head: 56a9cf0305c1bfddd0e9b763b5e0d80fc9ec3bca Add E85 calc scribe mixed stream integration
latest_released_runtime_slice: a908a838a1119540ed88bc91e10cfcb0bdae92a8 Add training data curriculum readiness gate
```

- E80-E85 post-release evidence:

```text
E80 dataset-backed pocket capability scoring: promoted=3, bad_promotions=0
E81 CALC-SCRIBE v002 multiseed visible-marker training
E82 CALC-SCRIBE v003 floor-division confirmation
E83 CALC-SCRIBE v003 LocalGolden promotion/reload
E84 transfer router + negative scope: no visible marker -> NO_CALL
E85 mixed-stream integration: call only explicit visible calc traces
```

- E85 result:

```text
seeds = 16
workers = 16
case_count = 170366
checker_failure_count = 0
primary_validation_route_min = 1.000000
primary_validation_action_min = 1.000000
primary_validation_false_call_max = 0.000000
primary_validation_false_commit_max = 0.000000
primary_adversarial_action_min = 1.000000
primary_adversarial_false_commit_max = 0.000000
```

- Claim boundary:

```text
Allowed: visible calculation-trace validation in a mixed input stream.
Not claimed: GSM8K solving, natural-language word-problem solving, open-domain reasoning,
Core memory, True Golden, production readiness, hosted API, or trained weights.
```

## 2026-06-14 - E79 training data/curriculum readiness gate

- Online source of truth advanced after E78:

```text
repo: VRAXION/VRAXION
branch: main
current_release: v5.0.0-e79.0
current_main_head: 092233a61f79d304aa49467eb76f9f3357403d5d Align public release surface to E79 readiness
runtime_slice: a908a838a1119540ed88bc91e10cfcb0bdae92a8
runtime_subject: Add training data curriculum readiness gate
base: 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e Add canonical final train entrypoint
```

- E79 adds the first machine-checkable dataset/curriculum readiness gate:

```text
standalone CLI: training_data_readiness
integrated gate: final_train runs readiness before global supervisor work
fail-fast behavior: incomplete contract blocks global supervisor output
artifact root: training_data_readiness/
```

- Readiness contract coverage:

```text
lesson_count = 24
split_count = 3
family_count = 8
capability_count = 8
candidate_unique_count = 16
score_contract_complete = true
inference_contract_complete = true
curriculum_digest = 4353337191945860645
```

- Public docs/release alignment completed:

```text
latest GitHub release: v5.0.0-e79.0
repo description: E79 training data/curriculum readiness gate + Community Source license
README/BETA/VERSION/status/getting-started/changelog/Pages: aligned to E79
CI smoke: training_data_readiness + final_train with nested readiness artifacts
wiki front-door pages: aligned to E79 current runtime/release boundary
```

- Claim boundary:

```text
E79 proves the readiness contract and fail-fast runtime gate.
It does not claim final production dataset completion, trained weights, or open-ended inference readiness.
```

- Public-surface visual snapshot:

![VRAXION INSTNCT E69-E79 roadmap](vraxion-instnct-e69-e79-roadmap-2026-06-14.png)

This visual summarizes the E69-E79 Rust mainline, the continuous writeout model,
the E79 readiness gate, and the explicit non-claims recorded for this date.

## 2026-06-14 - E78 canonical final_train entrypoint and public release alignment

- Online source of truth advanced after E75:

```text
repo: VRAXION/VRAXION
branch: main
current_release: v5.0.0-e78.0
current_main_head: ecea84d7eac1836ff554ffd2e024ca4e2072df0c Align public release surface to E78 final train
runtime_slice: 5f335cec3502d6c932e2f40c5c5a3a389eb44b7e
runtime_subject: Add canonical final train entrypoint
base: 7e91aaaa8a5e1571f60d06baa0b00c56e096c5cc Add global Pocket Library merge supervisor
base-2: 3b44cfe0a246ce19677c595143877af27c381c6e Add Rust final training supervisor
base-3: 3f519732949b73d5b55ae90a740381ca81143948 Add Rust final curriculum runner
```

- E76/E77/E78 add the final-training-facing runtime surface:

```text
E76 final training supervisor: lane-level progress, heartbeat, partial summaries, guarded promotions
E77 global Pocket Library merge supervisor: dedupe, redundant-clone block, global summaries
E78 canonical final_train command: preflight + supervisor + global merge + artifact checks
```

- Public docs/release alignment completed:

```text
latest GitHub release: v5.0.0-e78.0
repo description: E78 canonical final_train entrypoint + Community Source license
README/BETA/VERSION/status/getting-started/changelog/Pages: aligned to E78
CI smoke: final_bake_preflight + canonical final_train smoke
wiki front-door pages: aligned to E78 current runtime/release boundary
```

- Local validation for the E78 release/docs head:

```text
cargo fmt --check -p vraxion-runtime                         pass
cargo clippy -p vraxion-runtime --all-targets -- -D warnings pass
cargo test -p vraxion-runtime                                50/50 pass
cargo test --workspace                                       50/50 pass
cargo run --release -p vraxion-runtime --bin final_bake_preflight -- 1000 target/ci/e78_final_bake_smoke
  passed=true
  resume_passed=true
  final_checksum_match=true
cargo run --release -p vraxion-runtime --bin final_train -- 3 8 target/ci/e78_final_train_smoke --preflight-rounds 4 --checkpoint-interval 4
  passed=true
  lanes=3
  total_rounds=24
  global_generated_pocket_count=16
  duplicate_candidates_blocked=32
  redundant_clone_block_rate=1.000000
```

- Claim boundary:

```text
E78 proves the canonical final-training entrypoint and audited lifecycle surface.
It does not claim final production training data, trained weights, or open-ended inference readiness.
```

## 2026-06-13 - E75 final curriculum runner and docs/wiki catch-up

- Online source of truth advanced after E74:

```text
repo: VRAXION/VRAXION
branch: main
current_release: v5.0.0-e75.0
current_main_head: c7efddcdaf69737e761b57216cb58694f6799b6d Record E75 release surface
runtime_slice: 3f519732949b73d5b55ae90a740381ca81143948
runtime_subject: Add Rust final curriculum runner
docs_alignment_head: 75bac550d0d0f08e6d88463d3c238a17a0095a18 Align public docs with E75 final curriculum runner
workflow_cleanup_head: 03629e06ca181983293f4b3892bbd7efac21637d Remove duplicate CodeQL workflow
ignore_cleanup_head: 41fc0af81d1aec27220a653fdfc8666f748a228f Prune legacy ignore rules
release_surface_head: c7efddcdaf69737e761b57216cb58694f6799b6d Record E75 release surface
base: 0879a2c004cf6a002bd5639d9cb7a759709a41aa Extract Rust final bake API
```

- E75 adds the first final-training-facing Rust runner:

```text
vraxion-runtime/src/final_training.rs
vraxion-runtime/src/bin/final_training_runner.rs
docs/research/E75_RUST_FINAL_CURRICULUM_POCKET_GENERATION_RUNNER_*.md
docs/research/artifact_samples/e75_rust_final_curriculum_pocket_generation_runner/
```

- Recorded E75 evidence:

```text
fresh run: 10000 queues
resume extension: 12000 queues
completed_lessons: 48000
promoted_count: 48000
generated_pocket_count: 16
bad_commit_rate: 0.000000
unsafe_promotion_rate: 0.000000
preflight_gate_passed: true
checkpoint_written: true
```

- Docs/CI validation on the E75 docs alignment head:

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

- Follow-up workflow cleanup:

```text
removed .github/workflows/codeql.yml
reason: GitHub default CodeQL setup is enabled; duplicate advanced CodeQL workflow could not upload SARIF.
default CodeQL dynamic run remains the code scanning source.
```

- Final public-surface cleanup after the E75 docs alignment:

```text
41fc0af8 Prune legacy ignore rules
  removed stale .gitignore rules for deleted instnct-core, Python, Rust, output, Linear, C-binary, and grower scratch surfaces
  verification: stale surface rg scan empty; git diff --check pass; CI/Pages/CodeQL success

c7efddcd Record E75 release surface
  records v5.0.0-e75.0 as the current GitHub release in README/BETA/VERSION/status/getting-started/changelog
  GitHub latest release: v5.0.0-e75.0
  old beta release v5.0.0-beta.3: prerelease, not latest
  repo metadata at that time: E75 Rust runtime, self-wiring, INSTNCT, and Community Source licensing
```

## 2026-06-13 - E74 Rust API extraction and repo public-surface cleanup

- Online source of truth advanced after E73:

```text
repo: VRAXION/VRAXION
branch: main
runtime_slice: 0879a2c004cf6a002bd5639d9cb7a759709a41aa
runtime_subject: Extract Rust final bake API
cleanup_head: 1459165ea4531123b5bfeb604bf48cbf9eafcc66 Reduce repo to Rust runtime surface
base: 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b Add Rust final bake preflight
```

- E74 extracted the final-bake gate into `vraxion-runtime/src/final_bake.rs`
  while preserving the `final_bake_preflight` CLI and its continuous progress,
  result, and report artifacts.
- Before deleting stale repo surfaces, the E74 online head was archived:

```text
archive/repo/pre-e74-public-surface-cleanup-2026-06-13
```

- Repo public-surface cleanup pushed to `main`:

```text
tracked files before cleanup: 2968
tracked files after cleanup: 70
removed: instnct-core, Python/, Rust/, tools/, scripts/, tracked output/data,
         stale docs/wiki mirror, stale Pages blocks/playground, product/release drafts,
         non-E73/E74 research residue
retained: vraxion-runtime, current repo docs, E73/E74 research evidence,
          legal docs, GitHub Pages front door
```

- Validation on the E74 cleanup head:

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
  artifacts: progress.jsonl, final_bake_results.json, report.md
git diff --check                                             pass
```

## 2026-06-13 - E69/E70/E71/E72/E73 Rust mainline and GitHub consolidation

- Verified online source of truth:

```text
repo: VRAXION/VRAXION
branch: main
runtime_slice: 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b
runtime_subject: Add Rust final bake preflight
date: 2026-06-13T20:44:43+02:00
base: fffc5a438078592c7ca97fd9a840fa5a7948b353 Add Rust curriculum resume preflight
base-2: c9dcad0153d92ab3c3d2e4d89b4d1db259e94200 Add Rust curriculum queue preflight
base-3: 9accc081855c6bfd960b25e8b1d85b78031fa62f Add Rust curriculum runner preflight
base-4: 8b00c352128b67fe6263258ac4a8ace7b4e082b6 Consolidate persistent pocket library in Rust
```

- E69 moved the winning line to the Rust persistent Pocket Library store:
  registry, token/artifact/ledger handling, guarded load, alias rename survival,
  tamper/token/ABI/lifecycle/stale-token blockers, concurrent stale-write block,
  safe promotion, and reload snapshot.
- E70 added the Rust curriculum runner preflight on top of the E69 Pocket
  Library base.
- E71 added the Rust curriculum queue preflight on top of the E70 runner layer.
- E72 added the Rust curriculum resume preflight on top of the E71 queue layer.
- E73 added the unified Rust final-bake preflight on top of the E72 resume layer.
- Cleanup rule locked: delete branches/pages only after explicit archive refs
  and timeline/manifest capture.
- Branch archive completed:

```text
archive prefix: archive/branches/2026-06-13/*
archived branch heads: 52
merged into main: 39
unmerged but explicitly archived: 13
deleted active non-main branches: 52
remaining active branches online: main
```

- Wiki archive completed:

```text
wiki backup tag: archive/wiki/pre-consolidation-2026-06-13
protected pages: Timeline-Archive.md, Day-to-Day-Research-Timeline.md,
                 Consolidation-Archive-2026-06-13.md
wiki cleanup batch 1: 13 stale pages deleted after sidebar/link check
wiki cleanup batch 2: Home rewritten; 12 stale pages deleted after link check
wiki cleanup batch 3: Theory-of-Thought deleted after retained link rewrite
wiki cleanup batch 4: D20 detail links rewritten; D20 page deleted
```

Next cleanup action: compress/delete stale wiki pages while keeping the
timeline record intact.

## 2026-05-03 - A-v2 AB compatibility gate

- Tested whether `A-v2-H12-GeometryPolish` can sit under the AB/B64 interface
  without breaking the canonical byte-bit B64 bus.

Confirmed result:

```text
A_V2_AB_COMPATIBILITY_PASS
eval_windows: 65,536
bridge: pinv_bit_bridge
window_exact_acc: 100%
byte_exact_acc: 100%
bit_acc: 100%
b_bit_semantic_acc: 100%
byte_margin_min: +2.0
b_collision_count: 0
random_projection_control: fails
```

Key finding:

```text
select_first8_current_b fails for A-v2.
pinv_bit_bridge passes and preserves B64 byte-bit semantics.
```

Tracked candidate artifact:

```text
tools/ab_window_codec_a_v2_candidate.json
```

Interpretation: A-v2 is no longer only a standalone byte-geometry candidate. It
has a compatible AB bridge candidate. `ab_window_codec_v1.json` remains frozen
until downstream worker regression passes.

## 2026-05-03 - A-v2 H12 native int8 geometry polish

- Ran a narrow local polish around the H12 native int8 near-miss instead of a
  broader seed sweep.
- Target:

```text
margin >= +4.000
geometry >= 0.760
copy_penalty <= 0.10
direct visible->A edges = 0
native int8_q6 only
```

- Confirmed result:

```text
A_V2_H12_INT8_GEOMETRY_POLISH_PASS
artifact: tools/a_v2_hidden_natural_int8_candidate.json
hidden_dim: 12
exact_byte_acc: 100%
byte_margin_min: +4.000
ascii_class_geometry: 0.828519
copy_penalty: 0.0
hidden_in_edges: 16
hidden_out_edges: 51
```

Interpretation: the previous tradeoff is resolved at A-block level. The new
candidate keeps StableCopy-level margin while beating the previous hidden
natural geometry candidates. `A-StableCopy16` remains shipped/default until the
next AB compatibility gate passes.

## 2026-05-03 - A-v2 native int8 seed sweep

- Implemented native `int8_q6` seed sweep for hidden-natural A candidates.
- The full 32-seed plan was rescaled after smoke timing because the full
  geometry evaluator was too slow for a same-session run.

Executed probe:

```text
hidden_dim: 8, 12, 16
seeds: 20260503..20260505
arms: current_int8_polish, hidden_bridge_restart, random_hidden_restart
steps: 160
workers: 4
```

Confirmed result:

```text
A_V2_INT8_MARGIN_STRONG_GEOMETRY_NEAR_MISS
artifact: tools/a_v2_hidden_natural_int8_candidate.json
hidden_dim: 12
exact_byte_acc: 100%
byte_margin_min: +4.000
ascii_class_geometry: 0.758
copy_penalty: 0.0
```

Interpretation: the search found StableCopy-level margin in a non-copy native
int8 A candidate, but missed the replacement geometry gate by about `0.002`.
Next A step is narrow H12 polish, not more broad seed sweep.

## 2026-05-03 - A-HiddenNatural int8 artifact

- The `A-HiddenNaturalMarginPolish` candidate was exported from float-search
  JSON into a native fixed-point artifact:

```text
artifact: tools/a_hidden_natural_margin_int8_v1.json
storage: int8_q6
scale: 64
weight: q / 64
```

- Integer verifier result:

```text
A_HIDDEN_NATURAL_INT8_ARTIFACT_PASS
exact_byte_acc: 100%
bit_acc: 100%
byte_margin_min: +3.515625
hidden_collisions: 0
hidden_in_edges: 8
hidden_out_edges: 30
```

Interpretation: the hidden-natural A candidate is no longer only a float JSON
search result. It now has a compact integer representation suitable for the next
AB compatibility check. `A-StableCopy16` remains the shipped/default A-block
until that compatibility gate passes.

## 2026-05-03 - D21K A-space utilization diagnostic

- D21K measured how current A-block candidates use the 16D A-space:

```text
active lanes
lane energy balance
rank / PCA spectrum
pairwise spread
ASCII class separation
decode margin
```

- Result:

```text
candidate              exact margin geom  active rank pca95 PR    lane_gini class_sep
---------------------- ----- ------ ----- ------ ---- ----- ----- --------- ---------
d21a_current           100%  +4.000 0.669     16    8     8  8.00     0.000     1.126
d21g_natural           100%  +2.500 0.764     15    8     8  6.83     0.348     1.249
d21i_hidden_gain       100%  +4.000 0.731     16    8     8  6.81     0.148     1.156
d21j_hidden_natural    100%  +2.500 0.777     16    8     8  6.67     0.318     1.319
legacy_c19_h24         100% +10.537 0.905     16   16     8  7.21     0.173     1.243
binary_c19_h16         100%  +0.002 0.905     16   16     8  6.99     0.258     1.152
```

Interpretation:

```text
D21A uses all 16 lanes evenly, but as redundant 8-bit copy geometry.
D21I confirms the bit-gain finding: one lane gets much more energy.
D21J uses all lanes and gives the best ASCII class separation in the A branch.
The reciprocal A candidates still have intrinsic dimension 8, because input is
8 bits. Extra A lanes are used for redundancy/weighting/geometry, not new info.
```

## 2026-05-03 - D21J hidden natural A-block search

- D21J followed D21I with a stricter anti-copy objective:

```text
visible byte bits -> hidden link neurons -> A16
no direct visible->A16 highway
effective_copy_penalty must be low
```

- Result:

```text
D21J_HIDDEN_NATURAL_A_PASS

best candidate:
  arm: factor_d21g_h8
  hidden_dim: 8
  direct_edge_count: 0
  hidden_in_edge_count: 8
  hidden_out_edge_count: 29
  effective_edge_count: 29
  exact_byte_acc: 100%
  byte_margin_min: +2.5
  ascii_class_geometry: 0.7767
  effective_copy_penalty: 0.0
```

Interpretation:

```text
Hidden neurons can carry a non-copy exact A manifold.
H8 is enough to factor the D21G-style natural sparse A map.
H16/H32 did not produce a clear extra benefit in this bounded run.
```

Practical decision:

```text
D21A = minimal shipped A-block
D21I = hidden bit-gain lead
D21J = hidden natural/non-copy A_v2 lead
```

## 2026-05-03 - D21I A-block hidden sparse sweep

- D21I tested whether the A-block improves when byte IO is fixed but extra
  hidden link-location neurons are allowed.

```text
io_only:
  visible bits -> A16

hidden_only:
  visible bits -> hidden -> A16
  no direct visible->A16 highway

overlay_locked:
  D21A highway + hidden residual paths
```

- Result:

```text
D21I_HIDDEN_BIT_GAIN_PASS

best hidden candidate:
  arm: hidden_only_h16
  exact_byte_acc: 100%
  byte_margin_min: +4.0
  ascii_class_geometry: 0.7308
  direct_edge_count: 0
  hidden_in_edge_count: 9
  hidden_out_edge_count: 17
  structural_edge_count: 26

baseline D21A:
  exact_byte_acc: 100%
  byte_margin_min: +4.0
  ascii_class_geometry: 0.6686
  direct_edge_count: 16
```

Interpretation:

```text
Extra hidden link locations can make an exact no-direct A-block.
The best result improves ASCII geometry, but mostly by copy-like bit
amplification, not by a fully natural non-copy manifold.
```

Practical decision: D21A remains the minimal shipped A-block. D21I H16 is the
best hidden-architecture lead for the next A_v2 experiment.

## 2026-05-03 - D21H A-block champion compare

- D21H compared the currently relevant byte-to-abstract A candidates:

```text
legacy_int4_c19_h24
binary_c19_h16
d21a_redundant_copy_2x
d21g_natural_sparse
```

- Result:

```text
D21H_ABLOCK_CHAMPION_CURRENT_PIPELINE

Production/default AB A-block:
  d21a_redundant_copy_2x
  exact_byte_acc: 100%
  byte_margin_min: +4.0
  edge_count: 16

Research/natural lead:
  d21g_natural_sparse
  exact_byte_acc: 100%
  byte_margin_min: +2.5
  edge_count: 28
  better ASCII geometry, but fractional/research-clean only

Legacy extra-hidden byte codec:
  legacy_int4_c19_h24
  exact_byte_acc: 100%
  byte_margin_min: +10.5368
  edge_count: 416
  strongest raw margin, but not the frozen reciprocal AB interface
```

Interpretation:

```text
A_v1 / shipped AB surface stays D21A redundant-copy.
D21G stays the natural-geometry research branch.
C19 stays a historical/reference byte codec, not the current A-block replacement.
```

## 2026-05-03 - D25 B-latent marker memory

- D25 moved from D24 stateless B64 transforms to addressed B64 memory:

```text
STORE_SLOT_A, PAYLOAD_WINDOW_A
STORE_SLOT_B, PAYLOAD_WINDOW_B
distractor windows...
QUERY_SLOT_B
  -> PAYLOAD_WINDOW_B
```

- D25 result:

```text
D25_BLATENT_MEMORY_PASS
confirm eval_sequences: 32768
slot_counts: 2,4
distractor_lengths: 1,2,4,8,16,32

2-slot:
  query_window_exact_acc: 100%
  state_dim: 128
  memory_edge_count: 128
  wrong_slot_recall_rate: 0%

4-slot:
  query_window_exact_acc: 100%
  state_dim: 256
  memory_edge_count: 256
  wrong_slot_recall_rate: 0%

controls:
  reset/time/random/marker/query shuffle exact: 0%
```

Interpretation: AB gives `8-byte window <-> B64`; D24 proves B64 stateless
transforms; D25 proves B64 addressed key-value memory.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D28 content-based C-router

- D28 added the first content-based router over the frozen AB/B64 surface.

```text
bytes -> A/B codec -> B64 -> C-router -> route label
```

- Route labels:

```text
LANG       THE CAT, HELLO
ALU        27*852, 1+888, 99-4
MEM        STORE X, QUERY A
TRANSFORM  REV ABC, ROT XYZ
UNKNOWN    ambiguous/noisy/unsupported input
```

- Confirm result:

```text
D28_CONTENT_ROUTER_PASS

train route accuracy:       100%
heldout route accuracy:     100%
adversarial route accuracy: 100%
all primary classes:        100%

shuffled/random controls:   about 19.4% to 20.3%
```

- Integration smoke:

```text
1+888    -> ALU
REV ABC  -> TRANSFORM
STORE X  -> MEM
THE CAT  -> LANG
THE+CAT  -> UNKNOWN
```

Interpretation:

```text
A = byte codec
B = B64 data bus
C = content router/controller
D = worker blocks: transform, memory, ALU
```

D28 proves route separability on the B64 bus. It is router-only; D29 should
connect the route decision to D24/D25/D27 execution.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D29 route-selected execution

- D29 connected the D28 C-router to the existing D worker probes and verified
  that inactive lanes stay empty.

```text
bytes -> A/B codec -> B64 -> C-router -> selected D worker -> output
                              |
                              '-- inactive lanes empty
```

- Confirm result:

```text
D29_ROUTE_EXECUTION_PASS

sample_count:              57,353
route_acc:                 100%
selected_output_acc:       100%
inactive_lanes_empty_acc:  100%
executable_worker_acc:     100%
policy_acc:                100%
unsupported_alu_ok:        true

wrong_route_control:       0%
random_route_controls:     about 19.8% to 20.4%
```

- Integration smoke:

```text
REV ABC  -> TRANSFORM -> CBA
ROT XYZ  -> TRANSFORM -> YZX
1+2      -> ALU       -> 3
99-4     -> ALU       -> 95
STORE X  -> MEM       -> STORED:X
QUERY X  -> MEM       -> X
THE CAT  -> LANG      -> NO_LANG_WORKER
THE+CAT  -> UNKNOWN   -> REJECT
27*852   -> ALU       -> UNSUPPORTED_ALU_OP
```

Interpretation:

```text
D28 = route selection
D29 = route-selected execution
```

D29 is the first complete ABCD switchboard proof over the current AB/B64 bus.
It is still a probe/reference system, not a learned general AI. The next step
is D30 composed command episodes.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D30A pruned op-lane ALU sandwich

- D30A split the D29 monolithic `ALU` lane into independently removable op-lanes.

```text
1+2    -> ALU_ADD -> 3
99-4   -> ALU_SUB -> 95
7*8    -> ALU_MUL -> 56
5&3    -> ALU_AND -> 1
5|3    -> ALU_OR  -> 7
5^3    -> ALU_XOR -> 6
```

- Confirm result:

```text
D30A_PRUNED_OP_LANE_ALU_PASS

eval_pairs:              65,536
ADD/SUB/MUL/AND/OR/XOR:  100%
byte_margin_min:         +2.0
inactive ALU lanes:      100% empty
wrong-op max exact:      13.35%
random-route controls:   about 19.47% to 19.73%
```

- Integration examples:

```text
1+2    -> route_family ALU -> ALU_ADD -> 3
99-4   -> route_family ALU -> ALU_SUB -> 95
7*8    -> route_family ALU -> ALU_MUL -> 56
27*852 -> route_family ALU -> ALU_MUL -> 220
5&3    -> route_family ALU -> ALU_AND -> 1
5|3    -> route_family ALU -> ALU_OR  -> 7
5^3    -> route_family ALU -> ALU_XOR -> 6
```

Interpretation:

```text
ALU is now a pruned sandwich:
  fixed op-lanes can be kept or removed independently.
```

Caveat:

```text
MUL is exact but table/reference based in D30A.
Compact multiplier or decimal output is D30B.
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D30B compact MUL lane

- D30B replaced the D30A `ALU_MUL` table/reference lane with an exact compact
  partial-product multiplier.

```text
D30B_COMPACT_MUL_PASS

D30A MUL:
  table_entries: 65,536
  estimated units: 65,552

D30B MUL:
  table_entries: 0
  estimated compact units: 256
  compression_vs_d30a_table: 256.06x
```

- Confirm result:

```text
eval_pairs: 65,536
compact_partial_product_mul exact_acc: 100%
byte_margin_min: +2.0
partial_product_count: 36
column_count: 8
max_column_width: 8
```

- Integration examples:

```text
7*8    -> ALU_MUL -> 56
27*852 -> ALU_MUL -> 220
```

Controls:

```text
carryless_xor_mul_control:
  exact_acc: 28.86%, margin -12.0

shifted_partial_shuffle_control:
  exact_acc: 1.95%, margin -16.0

random_output_controls:
  exact_acc: about 0.36% to 0.46%
```

Interpretation:

```text
ALU_MUL no longer needs a 65,536-entry table.
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D24 B-latent transform probe

- D24 tested whether the AB codec's `64D` B latent can do work, not just
  reconstruct:

```text
B64 input -> sparse transform core -> B64 output -> decoded 8-byte window
```

- D24 result:

```text
D24_BLATENT_TRANSFORM_PASS
eval_windows: 65536
control_repeats: 8

copy:         exact 100%, random control 0%
reverse:      exact 100%, random control 0%
rotate_left:  exact 100%, random control 0%
rotate_right: exact 100%, random control 0%
bit_not:      exact 100%, random control 0%

byte_margin_min: +2.0
b_output_collision_count: 0
transform_edge_count: 64
position_shuffle_control_acc: 0.0001220703125
```

Interpretation: AB gives `8-byte window <-> B64`; D24 proves `B64 -> exact
sparse transform -> B64`.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - AB Window Codec V1 prepared

- The D21-D23 A+B result was moved from scratch-only research shape into a
  stable deployment-facing codec:

```text
8 bytes -> A128 -> B64 -> A128 -> 8 bytes
```

- Tracked implementation and artifact:

```text
tools/ab_window_codec.py
tools/ab_window_codec_v1.json
docs/AB_WINDOW_CODEC_V1_CONTRACT.md
```

- Acceptance result:

```text
AB_WINDOW_CODEC_V1_PASS
eval_windows: 65536
window_exact_acc: 100%
byte_exact_acc: 100%
bit_acc: 100%
byte_margin_min: +2.0
b_collision_count: 0
a_window_dims: 128
b_window_dims: 64
b_encoder_weight_count: 64
artifact_sha256: 537ccf8b58e817b6bf7cf4e703d86f3dadc98317888715ed8d292de38a0bd926
```

Important detail: B inverse restores an A-decodable 128D surface, not the
redundant D22 copy lanes.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - D23 reciprocal B-block word/window abstraction

- D23 added the first reciprocal B-block probe above the D22 A-window surface:

```text
8 bytes
  -> D22 128D A-window code
  -> B-block latent
  -> 128D A-window code
  -> 8 bytes
```

- D23 result:

```text
D23_BBLOCK_64D_PASS
eval_windows: 65536
geometry_pairs: 200000

best candidate:
  family: B0_block_average
  latent_width: 64
  window_exact_acc: 100%
  byte_exact_acc: 100%
  bit_acc: 100%
  byte_margin_min: +2.0
  collision_count: 0
  encoder_weight_count: 64
  reciprocity_error: 0

geometry:
  one_byte_neighbor_closer_rate: 99.9845%
  prefix_neighbor_closer_rate: 99.9845%
  random_far_margin: +0.872942
```

- Width conclusion:

```text
32D / 48D: too compressed, reconstruction fails
64D: primary pass, exact and controls clean
96D: reconstructs, but random_projection_control is too high (~9.8%)
128D: full-width reference pass
```

Interpretation: D23 proves a clean reciprocal next abstraction layer:

```text
128D A-window abstract <-> 64D B-window abstract
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

### 2026-04-29 - D9/D10 basin mapping foundation

- H384 seed2042 contained real local landscape signal rather than pure random
  noise.
- Causal analysis identified edge + threshold co-adaptation as the working
  mechanism behind the best H384 basin candidates.
- The research direction moved from "find any smooth gain" to "prove gains
  survive artifact, state-shuffle, and multi-objective controls."

### 2026-04-30 - D10 release-readiness hardening

- D10r tightened the evaluation stack around artifact/null controls.
- The older beta.8 generalist checkpoint remained a real research finding, but
  failed the stricter state-identity path and was not kept as the release-track
  checkpoint.
- D10u moved D10r-v8 controls into the search loop and produced the H384
  `top_01` state-anchored candidate.

### 2026-05-01 - D13 packaged `top_01`

- D13 copied the D10u top checkpoint to a stable local release artifact path:

```text
output/releases/v5.0.0-beta.10/seed2042_top01_h384_research.ckpt
```

- Checksum:

```text
b76789c42f4349ee28c18ce97bc5f0811a89c9b138e6ecdb86fa55626f019ddb
```

- Promotion-grade prior evidence:

```text
D10U_TOP01_16K_SHARDED_PASS
eval_len=16000
fresh seeds=30
pass shards=30/30
min trusted_mo_ci_low=+0.0844932857
blocking controls=none
```

- Limitation recorded by `chain_diagnosis`:

```text
Context-dependent predictions: 0/4
```

Interpretation: `top_01` is the best trusted H384 research checkpoint, but not
yet a production language-capability checkpoint.

### 2026-05-02 - D15B high-H blocked, D16 context path opened

- D15B checked H16384 / 400k-edge high-H scout signals with candidate-level
  projection selectivity.
- Result:

```text
D15B_PROJECTION_SELECTIVITY_BLOCKED
```

- Meaning: high-H GPU exploration is feasible and reactive, but the current
  projection/readout path still produces control-compatible wins. H512/H8192/
  H16384 brute-force remains blocked for release-candidate purposes.

- D16 established the next useful release-track question:

```text
Can H384 top_01 carry real sequential context?
```

- D16 result on the packaged checkpoint:

```text
D16_CONTEXT_BLOCKED
context-dependent predictions=0/4
```

- D16b smoke added `context-climb` and showed context is locally reachable, but
  the first reachable context behavior traded off existing safety metrics:

```text
D16B_CONTEXT_TRADEOFF
accepted=0/20
context signal candidates=1
tradeoff candidates=8
artifact candidates=10
```

- D16b main is currently running:

```text
mode=context-climb
H=384
start=top_01 packaged checkpoint
mutation scope=edge,threshold
climbers=12
steps=80
eval_len=1000
eval seeds=974001..974008
```

Resolved status:

```text
D16b main: completed
verdict: D16B_CONTEXT_SIGNAL_FOUND
accepted_count=10/960
signal_count=52
tradeoff_count=727
artifact_count=181
```

- D16c added `context-margin-confirm` to distinguish real sequential context
  from fake pulse controls:

```text
context_margin =
  real sequential context gain
  - max(time_shuffle_gain, state_shuffle_gain, random_context_gain, no_network_gain)
```

- D16c main result:

```text
D16C_CONTEXT_MARGIN_WEAK_PASS
full pass count=0
weak pass count=2
best survivor=top_07
top_07 margin_mean=+0.000843794933
top_07 margin_lower95=+0.000556285184
full pass threshold=+0.001000000000
```

- Reload/context sanity:

```text
top_07: D16_PARTIAL_CONTEXT_SIGNAL, 1/4 context-dependent predictions
top_03: D16_PARTIAL_CONTEXT_SIGNAL, 2/4 context-dependent predictions
```

- Artifact/state gate:

```text
top_07: D10R_V8_STATE_IDENTITY_PASS
blocking artifact controls=none
```

Interpretation: D16c did not produce a release-grade context checkpoint, but it
did produce an artifact-clean weak context lead. The next release-relevant move
is D16d: optimize context margin directly, likely with threshold-only polish or
margin-aware local context-climb. High-H brute force remains blocked.

- D16d added `context-margin-climb` and tested the low-risk threshold-only path
  around `top_07`:

```text
D16d threshold-only main
eval_len=1000
eval seeds=974041..974048
proposals=240
accepted=0
full_pass=0
```

- D16d result:

```text
Best safe export:
  margin_mean=+0.000750
  margin_lower95=+0.000136
  fake_beat_rate=0.500
  verdict=D16C_CONTEXT_ARTIFACT_FAIL

Observed pattern:
  positive margin + safety pass -> fake/artifact dominated
  stronger margin               -> safety tradeoff
```

Interpretation: threshold-only polish did not produce a clean context-margin
gain. The simplest top_07 polish path is blocked. Next useful branch is a small
edge+threshold margin-aware fallback or context objective/readout redesign; high
H remains blocked.

- D17 added a heatmap-compatible `loss-landscape-compass` scan around `top_07`.
  This keeps the original EQ-bar / smooth output-loss signal visible, but
  scores it against fake-context and safety controls.

```text
D17 main compass
start=top_07
radii=1,2,4,8
mutation_types=threshold,edge
samples=64
eval_len=512
eval seeds=974201..974204

verdict=D17_OUTPUT_ONLY_TRAP
ready cells=0
usable compass cells=0
output-only trap cells=7
```

Interpretation: the local top_07 neighborhood has raw output-loss/smooth bumps,
but they do not separate from fake-context controls. This is useful negative
evidence: do not keep blindly mutating top_07. Next work should optimize
real-vs-fake context margin directly or redesign the context objective/readout.

- D18 added `context-margin-objective-climb`, switching the search objective to
  the actual context release target:

```text
real sequential context gain
- max(time_shuffle, state_shuffle, random_context, no_network)
+ safety retention
+ EQ-bar/smooth retention
```

```text
D18 main
starts=top_01, D16b top_03, D16b top_07
candidates=1440
accepted=14
pass_count=3
weak_count=27
output_traps=169
best_start=top_07
verdict=D18_MARGIN_CONTEXT_PASS
best_margin_lower95=+0.001016
```

The top D18 candidates were then checked with a stricter D16c-style confirm:

```text
D18 top-3 confirm
eval_len=4000
eval seeds=974321..974336
control_repeats=2

verdict=D16C_CONTEXT_MARGIN_WEAK_PASS
best_candidate=D18 top_02
margin_mean=+0.001125
margin_lower95=+0.000922
full_gate=+0.001000
safety_pass=true
strongest_fake=random_context
```

Reload and artifact gates:

```text
reload_context_gate=D16_PARTIAL_CONTEXT_SIGNAL
context_dependent_predictions=2/4

D10r artifact/state gate=D10R_V8_STATE_IDENTITY_PASS
trusted_MO=+0.066555
trusted_MO_CI_low=+0.001518
blocking_controls=none
```

Interpretation: D18 produced the first artifact-clean context-margin lead. It is
not release-grade yet because the longer confirm lower95 is just below the full
gate, but it is no longer merely an output-only/fake-pulse result.

## Current Decision Tree

```text
D18 margin-first context search
        |
        v
Artifact-clean weak context-margin lead
        |
        v
Targeted margin polish around D18 top_02
        |
        v
Run D16c/D17-style margin confirm on new candidates
        |
        |-- full context margin pass
        |      v
        |   long confirm + D10r artifact/state gate
        |
        |-- weak pass only
        |      v
        |   continue margin-aware objective, no promotion
        |
        '-- artifact/fake-context fail
               v
            redesign context objective/readout before any high-H scaling
```

## Known Blockers

- High-H brute force is not release-relevant until projection/readout controls
  stop producing control-compatible wins.
- The current best H384 checkpoint is artifact-safe, and D18 now has an
  artifact-clean weak context lead.
- D16/D17/D18 candidates are not promotable until the margin lower95 reaches the
  full pass threshold, survives D10r-v8 artifact/state controls, and then
  survives a longer confirm.

## 2026-05-02 - D20 output-anchor synthesis and D21A reciprocal A-block

- D20 deep research intake reframed the D19 blocker:

```text
not: can VRAXION carry context?
yes: D18/D19 already showed it can

blocker:
can it carry context while staying top_01-like on ordinary behavior?
```

- Recommended D20 objective:

```text
real_context_margin
- max(fake_context_gains)
- output_anchor_divergence_vs_top01
- smooth/accuracy/unigram/echo safety penalties
```

- D21A implemented the base reciprocal byte A-block:

```text
byte -> 8 visible bits -> 16D abstract code -> 8 bit logits -> byte logits
decoder = encoder.T
```

- D21A main result:

```text
D21A_RECIPROCAL_ABLOCK_PASS
candidates scanned: 29,718
gate-pass candidates: 1,618
best: 16D redundant_copy_2x, 16 reciprocal edges
exact_byte_acc: 100%
bit_acc: 100%
byte_margin_min: +4.0
single_edge_drop_mean_bit: 100%
```

- D21A crystallize result:

```text
compact gate-pass candidate: 14 reciprocal edges
exact_byte_acc: 100%
bit_acc: 100%
byte_margin_min: +2.0
single_edge_drop_mean_bit: 0.991071
```

Interpretation: the byte-to-abstract-to-byte A-block is solved at prototype
level. The next useful work is adding a context lane without breaking
zero-context reconstruction.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - D22 byte-to-word embedder

- D22 composed 8 parallel D21A A-blocks into a fixed 8-byte window surface:

```text
8 bytes -> 8 parallel A-block codes -> 128D word-ish code -> 8 bytes
```

- D22 result:

```text
D22_COMPACT_WORD_EMBEDDER_PASS
eval_windows: 65536

128D robust reference:
  window_exact_acc: 100%
  byte_margin_min: +4.0
  single_dim_drop_mean_window_exact: 100%
  int8 window vector: 128 bytes
  byte LUT: 4096 bytes

64D compact candidate:
  window_exact_acc: 100%
  byte_margin_min: +2.0
  single_dim_drop_mean_bit: 99.1972%
  int8 window vector: 64 bytes
  byte LUT: 2048 bytes

32D control:
  window_exact_acc: 0.2%
  verdict: fail
```

Interpretation: A-block is one byte IO/memory cell; D22 is an 8-byte window
embedder. Recommended width is `128D` for research and `64D` for compact exact
deployment experiments.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - D21E multi-slot memory A-block core

- D21E moved from one delayed memory slot to slot-addressed key-value memory:

```text
MARKER_A -> PAYLOAD_A
MARKER_B -> PAYLOAD_B
MARKER_C -> PAYLOAD_C
MARKER_D -> PAYLOAD_D
distractor...
QUERY_B -> PAYLOAD_B
```

- D21E result:

```text
D21E_MULTISLOT_MEMORY_PASS
oracle:
  slot_counts: 2,4
  distractor_lengths: 1,2,4,8,16
  eval_sequences: 65536
  query_payload_exact_acc: 100%
  query_shuffle_acc: 0%
  wrong_slot_recall_rate: 0%

bounded confirm:
  eval_sequences: 32768
  distractor_lengths: 1,2,4,8,16,32
  pass_count: 10 / 16
  best high-margin core: state_dim=64, slot_count=4, memory_edges=64
  query_payload_exact_acc: 100%
  query_payload_margin_min: +12.0
  reset/time/marker/query shuffle controls: 0%
  random_state_acc: ~0.19%
  wrong_slot_recall_rate: 0%
```

- Crystallize:

```text
64-edge high-margin reference -> 32-edge compact confirmed core
compact query_payload_exact_acc: 100%
compact query_payload_margin_min: +4.0
verdict: D21E_MULTISLOT_MEMORY_PASS
```

Interpretation: the A-block core can remember several named byte values, ignore
distractors, and recall the value belonging to the queried name. This is
component-level progress, not a release model or high-H unlock.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - D21D marker-memory A-block core

- D21D moved the A-block core from one-step previous-byte memory to delayed
  marker recall:

```text
input:  MARKER, PAYLOAD, distractor..., QUERY
target: PAYLOAD at QUERY
```

- D21D result:

```text
D21D_MARKER_MEMORY_PASS
fresh oracle:
  eval_sequences: 65536
  distractor_lengths: 1,2,4,8,16
  query_payload_exact_acc: 100%
  query_payload_margin_min: +12.0
  payload_state_collision_count: 0

bounded confirm:
  eval_sequences: 32768
  distractor_lengths: 1,2,4,8,16,32
  pass_count: 12 / 16
  best high-margin core: state_dim=32, memory_edges=16
  query_payload_exact_acc: 100%
  long_sequence_payload_acc: 100%
  non_query_byte_reconstruction_acc: 100%
  reset/time-shuffle/marker-shuffle controls: 0%
  random_state_acc: ~0.31%
  current_byte_cheat_rate: 0%
```

- Compact confirmed family:

```text
identity_memory, 8 edges
query_payload_exact_acc: 100%
query_payload_margin_min: +4.0
random-state control: ~0.34-0.41%
```

Interpretation: the A-block core can store a marked payload, carry it through
distractors, and recall it only on query. This is component-level progress, not
a release model or high-H unlock.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D26 AB utility benchmark

- D26 tested whether A/B is useful to a core, or only a roundtrip codec.

```text
raw64        direct 8-byte signed bit lanes
a128         D21/D22 A-window lanes
b64          AB codec latent
b64_composed D24 transform + D25 memory composed over B64
```

- D26 result:

```text
D26_AB_HAS_COMPONENT_UTILITY
eval_windows: 65,536
slot_counts: 2,4
distractor_lengths: 1,2,4,8,16,32
control_repeats: 2

memory_transform:
  raw64:        exact 100%, controls 0%, edges 192-320, state 256
  a128:         exact 100%, controls 0%, edges 384-640, state 512
  b64:          exact 100%, controls 0%, edges 192-320, state 256
  b64_composed: exact 100%, controls 0%, edges 192-320, state 256
```

Interpretation:

```text
B64 does not beat RAW64 on pure bit-level tasks.
B64 does beat A128 on width/state/edge count.
B64_composed cleanly connects D24 transform + D25 memory.
```

This is interface/component utility, not yet semantic-compression proof.

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D27 B-latent ALU/router

- D27 checked the old ALU/router idea against the current AB/B64 bus.

- Old ALU artifacts found:

```text
docs/BYTE_OPCODE_V1_CONTRACT.md
instnct-core/examples/byte_opcode_grower.rs
instnct-core/alu_integer_log.txt
instnct-core/holo_alu_log.txt
```

- D27 result:

```text
D27_B64_ALU_ROUTER_PASS
eval_windows: 65,536
control_repeats: 2

ops:
  copy_a, not_a, and, or, xor, add_mod, sub_mod, gt_mask, eq_mask

primary ops:
  exact 100%
  byte_margin_min: +2.0

random output controls:
  exact 0%
```

Interpretation:

```text
A = byte codec
B = B64 data bus
C = router/controller candidate
D = worker blocks: transform, memory, ALU
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-03 - D32 voltage-knob neuron microproof

- D32 tested the user's neuron-level "gas stove knob" idea as a deterministic primitive proof.
- Compared families:

```text
threshold_scalar
c19_scalar
hard_router
voltage_knob_binary
fixed_random_knob_control
shuffled_label_control
```

- Main verdict:

```text
D32_VOLTAGE_KNOB_PRIMITIVE_PASS
```

- What passed:

```text
mux2_bit:       voltage knob exact, no inactive-lane leak
lane_select_4:  voltage knob exact, no inactive-lane leak
tiny_op_route:  voltage knob exact, no inactive-lane leak
controls:       fixed-random/shuffled controls did not solve cleanly
```

Interpretation: this is not production integration yet. It is a component-level
finding that a sparse voltage-divider neuron is worth testing next as a C-router
primitive over B64 route lanes. The next phase is D33, not immediate A/B/C/D
replacement.

## 2026-05-03 - D32B angle-knob activation microproof

- D32B tested the stronger "universal activation" version: active inputs vote
  for a `uint8` wheel angle, and output lanes receive voltage by angular
  closeness.
- Main verdict:

```text
D32B_ANGLE_KNOB_ACTIVATION_PASS
```

- Key outcome:

```text
angle_knob_hard: exact on mux2_bit, lane_select_4, tiny_op_route; leak=0
angle_knob_soft: exact on the same tasks; leak=0
angle_knob_top2: leaked inactive lanes, so not a safe default
C19/ReLU/Swish/threshold scalar: failed lane routing by broadcasting
random/shuffled angle controls: failed
```

Interpretation: the useful primitive is not "soft top-k everywhere"; it is a
directional activation with a clean hard or narrowly-soft output gate. Next
candidate phase is D33: use angle-knob neurons inside the B64 C-router.

## 2026-05-03 - D32C universal angle-knob stress test

- D32C tested whether the angle-knob is a universal activation candidate, not
  only a routing primitive.
- Main + confirm verdict:

```text
D32C_ANGLE_KNOB_ROUTING_ONLY
```

- Group outcome:

```text
scalar:  C19/ReLU/Swish/threshold exact; angle did not become best
logic:   hard-router and C19 beat angle on XOR/mux aggregate
routing: angle_minimal/angle_bias exact with leak=0 and smaller than hard-router
state:   scalar/hard-router beat angle on tiny state tasks
```

Interpretation: angle-knob remains a strong candidate for lane routing and
C-router style dispatch, but not yet a universal C19/ReLU/Swish replacement.
The next safe path is D33 B64 C-router with angle-knob lanes, not global
activation replacement.

## 2026-05-02 - D21C tiny recurrent A-block core

- D21C attached a tiny recurrent/state core behind the D21A/D21B A-block shell.

```text
input sequence: [A, B]
target output:  A when B arrives
```

- D21C result:

```text
D21C_PREV_BYTE_CORE_PASS
best high-margin core: state_dim=16, core_edges=16
prev_byte_exact_acc: 100%
long_sequence_exact_acc: 100%
prev_byte_margin_min: +12.0
reset_each_token_acc: 0.3906%
time_shuffle_state_acc: 0.4105%
random_state_acc: 0.3967%
current_byte_cheat_rate: 0%
zero_context_byte_reconstruction_acc: 100%
```

- D21C compact crystallized core:

```text
state_dim=16
core_edges=8
prev_byte_exact_acc: 100%
long_sequence_exact_acc: 100%
prev_byte_margin_min: +4.0
```

Interpretation: the A-block path now has a complete validated micro-loop:

```text
byte input -> fixed byte lane -> tiny recurrent state -> context lane -> output byte
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.

## 2026-05-02 - D21B context-extended A-block

- D21B added a sparse context lane on top of the fixed D21A byte lane.

```text
zero context => D21A behavior remains exact
real context => can steer output byte
fake/shuffled/random context => should not match real context
```

- D21B result:

```text
D21B_CONTEXT_PASS
best confirmed context_dim: 16
context_edges: 16
context_target_count: 256
context_capacity_bits: 8.0
zero_exact_byte_acc: 100%
zero_bit_acc: 100%
real_context_success: 100%
fake_context_success: 0.4718%
context_selectivity: 0.995282
real_context_margin_min: +12.0
```

Interpretation: D21B gives the A-block a clean context write channel while
preserving byte reconstruction. This is still component-level progress, not a
release checkpoint. The next step is D21C:

```text
A-block byte IO + context lane + tiny recurrent/core block
```

See: D20 output-anchor and D21 A-block legacy detail archived in `archive/wiki/pre-consolidation-2026-06-13`; this timeline keeps the compact result trail.
