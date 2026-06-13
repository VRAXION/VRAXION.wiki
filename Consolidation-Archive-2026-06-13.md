# VRAXION Consolidation Archive - 2026-06-13

Status: branch cleanup complete; wiki public surface reduced; E73 runtime slice recorded.

This page records the non-destructive archive layer for the June 13, 2026 GitHub cleanup. The goal is to reduce the public repo and wiki to the current winning line while preserving historical branch heads and wiki content under explicit refs before deletion.

## Source Of Truth

| Surface | Verified state |
|---|---|
| Main repo | `VRAXION/VRAXION` |
| Default branch | `main` |
| Current runtime slice commit | `51cd82a11d8f1d2b98ee3e49538c7c26afdb767b` |
| Runtime slice subject | `Add Rust final bake preflight` |
| Commit date | `2026-06-13T20:44:43+02:00` |
| E72 base commit | `fffc5a438078592c7ca97fd9a840fa5a7948b353` (`Add Rust curriculum resume preflight`) |
| E71 base commit | `c9dcad0153d92ab3c3d2e4d89b4d1db259e94200` (`Add Rust curriculum queue preflight`) |
| E70 base commit | `9accc081855c6bfd960b25e8b1d85b78031fa62f` (`Add Rust curriculum runner preflight`) |
| E69 base commit | `8b00c352128b67fe6263258ac4a8ace7b4e082b6` (`Consolidate persistent pocket library in Rust`) |
| Wiki branch | `master` |
| Wiki pre-cleanup tag | `archive/wiki/pre-consolidation-2026-06-13` |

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
current runtime slice: 51cd82a11d8f1d2b98ee3e49538c7c26afdb767b
archive branch-head tags retained: 52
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

## Next Actions

1. Review whether timeline-referenced media should stay in the wiki root or move to repo docs.
2. Audit remaining main-repo docs and public release surfaces for stale beta/byte-pipeline claims.
3. Cut a new release only after the E73+ surface is verified and intentionally packaged.
