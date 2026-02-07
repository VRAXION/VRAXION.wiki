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

## Disconfirmed / parked hypotheses

- Keep rejected hypotheses here with reason + evidence link (do not delete historical failures).
- Current parked item: `TOT-H004` (awaiting bounded E1 probe plan).

## Promotion criteria (to Workbench/Theory)

Promote to Workbench only when hypothesis entries are complete (prediction + falsifier + artifacts + tracker + status).  
Promote to Theory only when claims are stable, self-contained, reproducible, and non-time-sensitive.

## Change log (brief)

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
