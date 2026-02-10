# Theory of Thought

![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![HYPOTHESIS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/hypothesis.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg) ![DRAFT](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/draft.svg)

**Stage:** Hypotheses  
This page consolidates the “thought model” into one testable record set (not a Theory-stage doctrine page yet).

## TLDR

VRAXION treats “thought” as a looped internal procedure hypothesis: candidate reasoning is generated, internally checked, then refined before emission.  
Claims here stay provisional until they survive reproducible artifact-backed tests.

## Epistemic boundary

- Metaphors are explanatory only unless tied to measurable observables.
- Status belongs in [[Chapter 11 - Roadmap]] / [[Release Notes]]; this page is for structured hypotheses.
- Unsupported claims must remain explicitly labeled as hypothesis.

## Postulates (working assumptions)

- Internal recurrence can improve reliability if loop behavior is stable and measurable.
- Stable keyspace semantics + local refinement is safer than global remap growth.
- Capacity gains are meaningful only when routing utilization is healthy (no hidden collapse).
- “Thought quality” must map to observables and falsifiers, not narrative claims.

## Operational model (looped reasoning hypothesis)

1. Construct candidate internal procedure.
2. Run internal verification constraints.
3. Refine if checks fail; emit only after stop conditions.
4. Log telemetry and fail-gate outcomes for reproducibility.

## Observables (what we can actually measure)

| Signal | Indicates | Where logged | Confounds |
|---|---|---|---|
| Throughput (`samples/s`) | Systems capacity baseline | [[Chapter 09 - Evaluation (Measurement Doctrine)]] | Higher throughput can coexist with poorer quality |
| Step-time tail (`p95/median`) | Instability/stalls under pressure | [[Chapter 08 - Telemetry (Mitosis Logs)]] | Infra jitter |
| Usage entropy / max-share | Router collapse risk | [[Chapter 09 - Evaluation (Measurement Doctrine)]] | Small workloads can mask true utilization |
| OOM/NaN/heartbeat violations | Hard gate breaches | [[Chapter 10 - Failure Modes (Ghost Block)]] | Environment misconfiguration |
| Key-move fraction | Semantic drift under growth | [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) | Mapping policy changes |

## Consolidated hypotheses

### TOT-H001 — Recursive verification loops improve reliability
- **Prediction:** pre-emission verification/refinement loops reduce unstable outputs at matched budget.
- **Falsifier:** no measurable gain or increased fail-gate rate after confirmation runs.
- **Minimum artifacts:** `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md`, plus seed list.
- **Tracking link:** [[Hypotheses]]
- **Status:** in progress

### TOT-H002 — Stable keyspace + local overrides scales better than global reshuffle
- **Prediction:** local override growth retains lower key-move fraction and fewer regressions than global remap.
- **Falsifier:** equal/worse drift and stability outcomes versus global remap under matched gates.
- **Minimum artifacts:** routing-map delta stats, key-move report, fail-gate comparison bundle.
- **Tracking link:** [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- **Status:** in progress

### TOT-H003 — There is a measurable ant-to-colony sweet spot per budget mode
- **Prediction:** a stable Pareto region appears in `N × per-expert-capacity` sweeps under fixed budget mode.
- **Falsifier:** no repeatable frontier after coarse + confirmation runs.
- **Minimum artifacts:** sweep matrix, per-run telemetry bundle, frontier summary with replication notes.
- **Tracking link:** [[Chapter 09 - Evaluation (Measurement Doctrine)]]
- **Status:** in progress

### TOT-H004 — Deterministic consistency + controlled noise anneal improves early stability
- **Prediction:** deterministic consistency targets + bounded anneal reduce early instability without objective collapse.
- **Falsifier:** fail-gate rate rises or no reproducible benefit in controlled A/B probes.
- **Minimum artifacts:** paired A/B run bundles, anneal schedule config, gate summary.
- **Tracking link:** [Research Intake - VRA-43 Deep Web Research (2026-02-05)](Research-Intake---VRA-43-Deep-Web-Research-2026-02-05)
- **Status:** parked

### TOT-H005 — Systems frontier and intelligence frontier diverge
- **Prediction:** configs that maximize tokens/s at fixed VRAM are not reliably the best configs on quality metrics under the same declared budget.
- **Falsifier:** top systems configs are consistently top quality configs across seeds under unchanged budgets and gates.
- **Minimum artifacts:** matched (same budgets/gates) sweep packets + eval-suite reports + seed list + summary table with replication notes.
- **Tracking link:** https://github.com/VRAXION/VRAXION/issues/70
- **Status:** in progress

### TOT-H006 — Under iso-VRAM, there is a repeatable ant-size Pareto band
- **Prediction:** a stable Pareto region appears in (ant_body_cells, expert_heads, batch) when quality is measured with an eval ladder under iso-VRAM (not a single extreme).
- **Falsifier:** no repeatable frontier after coarse + confirmation runs, or results collapse to noise across seeds.
- **Minimum artifacts:** coarse sweep bundle + confirmation bundle (3-5 seeds) with unchanged budget mode, unchanged task configs, and full artifacts.
- **Tracking link:** https://github.com/VRAXION/VRAXION/issues/74
- **Status:** in progress

### TOT-H007 — AGC is unnecessary; Adam self-regulates gradient magnitudes

- **Prediction:** AbsoluteHallway trains stably at full `update_scale=1.0` without AGC. Adam's per-parameter adaptive learning rate already controls gradient magnitudes, making external gain control redundant. AGC's asymmetric scaling (0.5x down / 1.05x up) actively harms convergence by creating a ratchet-down trap.
- **Falsifier:** model diverges (NaN, loss explosion, or gradient blow-up) at `update_scale=1.0` within 2000 steps on any standard task; or AGC-on consistently outperforms AGC-off on eval accuracy across 3+ seeds.
- **Minimum artifacts:** `agc_live_probe.py` (probe script), `campaign_results.json` (Part C campaign), in-process eval output showing generalization, dataset fingerprint verification.
- **Tracking link:** [[Hypotheses]]
- **Status:** supported (E3 — single task, single seed, but clean methodology). AGC OFF bug FIXED (2026-02-10).

**Evidence summary (2026-02-09, updated 2026-02-10):**

1. *Fullscale probe (2000 steps, `assoc_clean`, AGC off, `scale=1.0`):* loss decreased 86% from initial, no divergence, no NaN, gradients self-settled from 5.17→0.03 via Adam alone.
2. *Clean eval (500 steps, current arch, in-process):* 64.8% accuracy on both training data and unseen data (vs 50% random chance). Dataset fingerprints verified different (`a1bf40bd` vs `bc51a15d`). Model generalizes, does not memorize.
3. *AGC OFF bug discovered and FIXED (2026-02-10):* the `VRX_AGC_ENABLED=0` switch did not bypass AGC — warmup floor clamp still ran, locking `update_scale` at `scale_min` (default 0.01). This confounded all prior "AGC off" experiments (Part C campaign). **Fix:** warmup floor init, step-0 override, and floor clamp are now gated behind `params.enabled`. When disabled, only safety clamp `[scale_min, capval]` applies. Test: `test_disabled_agc_preserves_scale_during_warmup`.
4. *Data pipeline seeding gap FIXED (2026-02-10):* `random.seed(SEED)` was missing from synthetic data paths (`get_seq_mnist_loader`, `build_synth_pair_loaders`), making assoc_clean/assoc_byte/assoc_mix non-deterministic. Now seeded. Test: `test_assoc_clean_deterministic_across_calls`.
5. *AGC warmup causes loss spikes:* Part C `clean_agc_on` showed loss trajectory 1.55→3.57→0.87→0.72 — the spike at step 100 coincides with warmup completion (scale jump from 0.109→1.0).
6. *Asymmetric ratchet:* `scale_down=0.5` vs `scale_up=1.05` means one bad gradient step requires ~14 clean steps to recover. Over time, scale trends to floor.

**Open confounds:**
- Tested on easy task only (2-class `assoc_clean`). Harder tasks (256-class `assoc_byte`) untested at full scale.
- Single-being only. Swarm dynamics may differ.
- Current architecture (2,820 params with `think_proj`) is smaller than previous (7,759 params with `gru`). Capacity effects unknown.

**Related:** TOT-H004 (deterministic consistency + controlled noise anneal — parked). This finding suggests the "controlled noise" approach may be unnecessary if the optimizer already self-regulates.

## Disconfirmed / parked hypotheses

- Keep rejected hypotheses here with reason + evidence link (do not delete historical failures).
- Current parked item: `TOT-H004` (awaiting bounded E1 probe plan).

## Promotion criteria (to Workbench/Theory)

Promote to Workbench only when hypothesis entries are complete (prediction + falsifier + artifacts + tracker + status).  
Promote to Theory only when claims are stable, self-contained, reproducible, and non-time-sensitive.

## Change log (brief)

- 2026-02-10: Updated TOT-H007 — AGC OFF bug FIXED, data pipeline seeding gap FIXED. Evidence items 3-4 added.
- 2026-02-09: Added TOT-H007 (AGC unnecessary) with E3 evidence from fullscale probe + clean eval.
- 2026-02-06: Consolidated into single structured page with `TOT-H###` record format.

<details>
<summary>References</summary>

Internal:
- [[Chapter 02 - Architecture Overview]]
- [[Chapter 03 - Static Keyspace and router_map]]
- [[Chapter 08 - Telemetry (Mitosis Logs)]]
- [[Chapter 09 - Evaluation (Measurement Doctrine)]]
- [[Chapter 10 - Failure Modes (Ghost Block)]]
- [[Hypotheses]]

External anchors:
- Jump Consistent Hash (Lamping & Veach, 2014)
- Rendezvous/HRW hashing (Thaler & Ravishankar, 1998)
- CRUSH placement (Weil et al., 2006)

</details>
