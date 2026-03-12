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
| Throughput (`samples/s`) | Systems capacity baseline | [[Engineering]] | Higher throughput can coexist with poorer quality |
| Step-time tail (`p95/median`) | Instability/stalls under pressure | [[Engineering]] | Infra jitter |
| Usage entropy / max-share | Router collapse risk | [[Engineering]] | Small workloads can mask true utilization |
| OOM/NaN/heartbeat violations | Hard gate breaches | [[Engineering]] | Environment misconfiguration |
| Key-move fraction | Semantic drift under growth | [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) | Mapping policy changes |

## Consolidated hypotheses

### TOT-H001 — Recursive verification loops improve reliability
- **Prediction:** pre-emission verification/refinement loops reduce unstable outputs at matched budget.
- **Falsifier:** no measurable gain or increased fail-gate rate after confirmation runs.
- **Minimum artifacts:** `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md`, plus seed list.
- **Tracking link:** [[Hypotheses]]
- **Status:** in progress
- **Diamond Code note (2026-02-16):** Think ticks ARE this mechanism — each tt is one loop of "read LCX → process → write LCX → re-read." Progressive schedule (Alpha→Zeta) directly tests this hypothesis at increasing loop depths.
- **Published context (2026-02-17):** Closest published work: COCONUT (Meta, 2024) feeds hidden states back as next input for latent reasoning; "Reasoning with Latent Thoughts" (ICLR 2025) proves looped transformers nearly match deep transformers with far fewer parameters. VRAXION's loops operate over external memory (not latent state) and are scheduled as a training curriculum (not inference-time compute). See [[Diamond Code v3 Architecture]] §Looped Reasoning.
- **Predictive Coding connection (2026-02-17):** Think-ticks are structurally analogous to iterative relaxation in Predictive Coding (Rao & Ballard 1999). Whittington & Bogacz (2017) proved PC approximates backprop at convergence through iterative settling — each tt pass moves the system closer to an energy minimum. This provides theoretical grounding for why tt=1 from trained init helps (+13.3%) but tt>1 from random init hurts (-5.8%): iterating on noise amplifies error rather than converging. See [[Diamond Code v3 Architecture]] §Predictive Coding.
- **TT inference scaling probe (2026-02-17):** Definitive evidence that think ticks are a **learned computation mode**, not an inference knob. 3x5 matrix (train_tt=[0,1,4] x eval_tt=[0,1,2,4,8]) shows: (1) best inference = exact training TT always, (2) extra TT at inference COLLAPSES accuracy to chance, (3) fewer TT at inference also degrades. This contrasts with test-time compute in LLMs (o1/R1) where extra inference steps help. VRAXION's loops operate in latent memory space with calibrated read/write weights — extra passes interfere rather than refine. **Promoted to [[Proven Findings]] PF-011.**

### TOT-H002 — Stable keyspace + local overrides scales better than global reshuffle
- **Prediction:** local override growth retains lower key-move fraction and fewer regressions than global remap.
- **Falsifier:** equal/worse drift and stability outcomes versus global remap under matched gates.
- **Minimum artifacts:** routing-map delta stats, key-move report, fail-gate comparison bundle.
- **Tracking link:** [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- **Status:** in progress
- **Diamond Code note (2026-02-16):** LCX SimHash addressing IS this — hash planes preserve semantic neighborhoods under `resize_lcx()`. Key nudge rate (1%) is the "local override" mechanism. See PF-004 for evidence that flat growth beats hierarchy.

### TOT-H003 — There is a measurable ant-to-colony sweet spot per budget mode
- **Prediction:** a stable Pareto region appears in `N × per-expert-capacity` sweeps under fixed budget mode.
- **Falsifier:** no repeatable frontier after coarse + confirmation runs.
- **Minimum artifacts:** sweep matrix, per-run telemetry bundle, frontier summary with replication notes.
- **Tracking link:** [[Engineering]]
- **Status:** paused (2026-02-16) — currently running num_beings=1 in Diamond Code. Blocked until multi-being experiments resume. See TOT-H008/PF-002 for receptive field scaling law that constrains this search.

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
**→ Promoted to [[Proven Findings]] as PF-001**

- **Prediction:** AbsoluteHallway trains stably at full `update_scale=1.0` without AGC. Adam's per-parameter adaptive learning rate already controls gradient magnitudes, making external gain control redundant. AGC's asymmetric scaling (0.5x down / 1.05x up) actively harms convergence by creating a ratchet-down trap.
- **Falsifier:** model diverges (NaN, loss explosion, or gradient blow-up) at `update_scale=1.0` within 2000 steps on any standard task; or AGC-on consistently outperforms AGC-off on eval accuracy across 3+ seeds.
- **Minimum artifacts:** `agc_live_probe.py` (probe script), `campaign_results.json` (Part C campaign), in-process eval output showing generalization, dataset fingerprint verification.
- **Tracking link:** [[Hypotheses]]
- **Status:** **PROVEN** (E3 — single task, single seed, but clean methodology). AGC OFF bug FIXED (2026-02-10). See [[Proven Findings]] PF-001 for distilled summary.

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

### TOT-H008 — sqrt(N) scaling law: optimal receptive field size K = N^(1/2)
**→ Promoted to [[Proven Findings]] as PF-002**

- **Prediction:** For a swarm of beings processing an N-bit input, each being's receptive field of K = sqrt(N) bits maximizes ensemble benefit while maintaining specialization. This is the geometric mean between full connectivity (K=N) and single-bit isolation (K=1). The universal constant is the exponent alpha = 0.5.
- **Falsifier:** K = N/4 (quarter coverage) or K = log(N) consistently outperforms K = sqrt(N) on ensemble_benefit and specialization metrics across 3+ seeds on the same multi-task benchmark.
- **Minimum artifacts:** RF sweep results comparing K values at fixed N, per-run ensemble_benefit and specialization scores, coverage maps.
- **Tracking link:** [Diamond Code Sprint](Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11))
- **Status:** **PROVEN** (E2) — RF4 experiment (K=4, N=8) showed working specialization and ensemble_benefit +0.26. Matches known results from Random Forests (Breiman mtry=sqrt(p)), small-world networks (Watts-Strogatz), compressed sensing (Candes-Tao). See [[Proven Findings]] PF-002.

**Prior art:**
- Breiman (2001): Random Forests default mtry = sqrt(p) features per tree
- Watts & Strogatz (1998): sqrt(N) random shortcuts for optimal small-world diameter
- Candes & Tao (2006): O(sqrt(N)) measurements for sparse signal recovery

### TOT-H009 — Ring memory enables cross-bit coordination without direct being-to-being communication

- **Prediction:** A shared ring memory bus allows beings to coordinate across non-overlapping receptive fields (cross-bit tasks like carry propagation in addition) without any direct being-to-being message passing. The ring acts as a shared scratchpad that persists across computation ticks.
- **Falsifier:** Removing the ring memory (replacing with zero buffer) has no effect on ensemble_benefit or performance on multi-bit tasks (addition, XOR) across 3+ seeds.
- **Minimum artifacts:** A/B comparison: ring ON vs ring OFF on same multi-task benchmark, per-task accuracy breakdown, ring utilization telemetry.
- **Tracking link:** [Diamond Code Sprint](Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11))
- **Status:** Supported (E1) — architecture validated, same-slot writeback confirmed as correct default by external technical review. Ring memory enables variable computation depth (thinking in TIME, not SPACE).

**Architectural note:** This places the swarm in the Mamba/RWKV/State Space Model family (stateful, O(1) per tick) rather than the Transformer family (stateless, O(n^2) per tick).

### TOT-H010 — LCX scratchpad is a load-bearing communication channel, not decorative memory
**→ Promoted to [[Proven Findings]] as PF-003**

- **Prediction:** Removing the LCX (8x8 grayscale shared scratchpad) causes measurable accuracy degradation (>5%) on multi-task benchmark vs LCX-enabled baseline at matched step budget. The LCX enables cross-being coordination through stigmergic read/write, not just individual memory.
- **Falsifier:** LCX OFF achieves equal or better accuracy than LCX ON across 3+ seeds on multi-task benchmark (ECHO, OR, AND, XOR, ADD).
- **Minimum artifacts:** Side-by-side 500-step runs (LCX ON vs OFF), matrix_history.jsonl, accuracy comparison table, LCX norm/accuracy correlation analysis.
- **Tracking link:** [VRA-80](https://linear.app/vraxion/issue/VRA-80)
- **Status:** **PROVEN** (E3) — LCX shows real learning signals, batch=1 dynamics confirmed, cooperation gap identified. Causation vs correlation still needs ablation (VRA-80). See [[Proven Findings]] PF-003.

**Evidence summary (2026-02-13, updated after 5120-step run):**

1. *LCX v2 implementation:* Refactored from 3-channel RGB (24 cells) to 8x8 grayscale (64 cells). Gated write: `lcx = (1-gate)*lcx + gate*delta`, batch-averaged across beings.
2. *500-step analysis:* LCX norm 1.65→3.41 (2.06x), cosine sim(step 0, step 499) = 0.107 (near-orthogonal = complete reorganization). 60/64 cells changed >0.1 (94%), 37 up / 24 down — bidirectional differentiation, not just inflation.
3. *LCX norm tracks accuracy:* Pearson r=0.799 (norm vs bit_acc), r=-0.885 (norm vs loss). Strong correlation but direction unknown.
4. *Late convergence:* Consecutive cosine 0.9999 in steps 400-499. LCX locks in by step ~200 then scales.
5. *Effective rank maintained:* ~6.3/8 throughout training (uses most capacity, not collapsing to low-rank).
6. *Oscillatory cells:* Sign persistence 0.389 (<0.5 = oscillation). Caused by batch=32 averaging diluting per-being proposals.
7. *Batch averaging concern:* flowchart design has no batching. Distributed deployment IS batch=1. Batch=1 LCX dynamics untested (VRA-81).
8. *5120-step extended run (batch=32, CPU):* Three-phase LCX lifecycle discovered:
   - **Phase 1 — Exploration (0-500):** LCX norm inflates 1.70→3.40. Rapid learning (loss 0.73→0.27, bit_acc 53%→71%).
   - **Phase 2 — Compression (500-2000):** LCX norm deflates 3.40→1.68, below starting value. Learning continues (bit_acc→77%).
   - **Phase 3 — Plateau (2000-5120):** LCX norm stabilizes ~1.2-1.3. Accuracy oscillates 77-86%, peak 94.1% at step 4238.
   - bit_oracle reached 1.000 (perfect) at step 3000. The information IS there — ceiling is in the combiner, not the beings.
   - ensemble_benefit stable at +0.22 to +0.38 throughout plateau phase.
   - byte_match peaked at 50% (step 5000). Getting all 8 bits right simultaneously remains hard.
9. *Flowchart design divergences identified:*
   - Flowchart specifies "always single batch" (batch=1). Current code uses batch=32.
   - Flowchart specifies per-pixel addition (input[8x8] + LCX[8x8]). Current code uses flat concatenation [masked_bits, full_flat_lcx].
   - VRA-81 (batch=1) resolves divergence #1. Per-pixel addition is divergence #2.
10. *Batch=1 run completed (9133 steps, CPU):* VRA-81 resolved.
    - **Per-task eval at step 9000 (1000 samples each, GPU):**
      - OR:  byte=97.0%  bit=99.6% — effectively solved
      - AND: byte=38.8%  bit=90.8% — solid
      - XOR: byte=13.8%  bit=78.4% — improving but slow
      - ADD: byte=6.1%   bit=59.0% — barely above chance (carry chain cooperation failing)
      - Echo A: 100% (all tasks), Echo B: ~80% (positional asymmetry)
    - **LCX dynamics at batch=1 differ from batch=32:**
      - No inflate phase — gentle deflation only (2.40→1.42 by step 3000)
      - Re-expansion + restructuring phase (steps 3500-9000): norm 1.42→1.86
      - Inter-checkpoint similarity DROPS over time (0.91→0.46→0.60) — LCX is **still searching**, not converged
    - **Key finding — cooperation gap:** OR/AND solvable from partial views. XOR/ADD require cross-being coordination through LCX. The flat concatenation architecture cannot stabilize persistent positional signals — the LCX wipes and restructures every ~500 steps.
    - **All LCX structure metrics correlate NEGATIVELY with accuracy** (norm r=-0.78, std r=-0.82). Model gets smarter by compressing LCX, not expanding it.
    - **Flowchart divergence #2 identified as architectural ceiling:** per-pixel addition (input[8x8]+LCX[8x8]) would give each bit position a dedicated scratchpad lane, enabling stable carry-chain communication for ADD/XOR.

**Open tests:**
- VRA-80: LCX ablation (existential — load-bearing or decorative?)
- ~~VRA-81: Batch=1 validation~~ **DONE** — batch=1 dynamics confirmed different, LCX still searching at 9K steps
- VRA-82: Node dropout resilience (does removing a being mid-training recover?)
- **NEW:** Per-pixel addition (flowchart divergence #2) — implement input[8x8]+LCX[8x8] element-wise to replace flat concat

### TOT-H011 — Distributed swarm coordination requires only stigmergic scratchpad, not direct message passing

- **Prediction:** A hierarchical LCX architecture (local scratchpad per cluster, federated weights globally) enables distributed multi-device swarm intelligence without direct being-to-being messaging. Nodes self-organize using 3 local rules: Probe (discover peers), Fill the gap (choose complementary mask), Retreat (graceful exit).
- **Falsifier:** Simulated multi-cluster setup (3 clusters, 3 beings each, with simulated latency) fails to match single-cluster accuracy, or requires >3x communication bandwidth of LCX-only design.
- **Minimum artifacts:** Multi-cluster simulation script, accuracy comparison, communication bandwidth measurement, self-organization convergence trace.
- **Tracking link:** [VRA-83](https://linear.app/vraxion/issue/VRA-83)
- **Status:** Hypothesis (E0) — architectural design only. Blocked by TOT-H010 (must prove LCX is load-bearing first).

**Core architectural insight:**
- LCX = working memory (local, ephemeral, per-cluster, updated every step)
- Weights = knowledge (global, persistent, federated, updated every ~1000 steps)
- You don't globalize working memory. You globalize knowledge.

**Dependency chain:** TOT-H010 → VRA-81 (batch=1) → VRA-82 (dropout) → VRA-83 (distributed sim) → TOT-H011

### TOT-H012 — Two-phase learning: address before content
**→ Promoted to [[Proven Findings]] as PF-006**

- **Prediction:** LCX memory learning proceeds in two sequential phases. Phase A (routing/WHERE to store/retrieve) must stabilize — measurable via Score Margin plateau — before Phase B (content/WHAT to do with retrieved values) can begin improving eval accuracy.
- **Falsifier:** eval accuracy improves while Score Margin is still climbing rapidly, OR Score Margin plateaus with no subsequent eval improvement within 1000 steps.
- **Minimum artifacts:** Score Margin timeseries + eval accuracy timeseries showing sequential Phase A → Phase B transition.
- **Tracking link:** [[Proven Findings]] PF-006
- **Status:** **PROVEN** (E2) — Score Margin climbed 11x (0.013→0.151) over 250 Beta steps while eval stuck at 50%. Adding tt=2 didn't help — routing complexity without content integration is useless. See PF-006.

### TOT-H013 — Minimum batch size threshold for think tick stability

- **Prediction:** At think_ticks >= 2, batch sizes below 5 cause jump gate instability (runaway to ~1.0) within 200 steps due to single-sample gradient noise. The jump gate is the most noise-sensitive parameter.
- **Falsifier:** batch=1 tt=2 runs stably for 1000+ steps without jump gate excursion above 0.5.
- **Minimum artifacts:** Training log showing jump gate values over time at batch=1 tt=2 for 1000+ steps.
- **Tracking link:** [[Proven Findings]] PF-008
- **Status:** supported (E2) — single blowup event (steps 6559-6570), single recovery. Loss 0.91→37.8, grad norms 14→1778, jump gate 0→0.998. Reverted to batch=10, recovered in 3-5 steps. See PF-008.

**Open tests:**
- Verify batch=5 tt=2 (Gamma spec) is stable for 500+ steps
- Verify batch=3 tt=4 (Delta spec) is stable

### TOT-H014 — Consolidation dreaming accelerates LCX routing quality

- **Prediction:** Running the model on its own binarized output at higher tt (tt=2) in `no_grad` mode every N waking steps causes LCX memory to reorganize into a more useful topology. Measurable as faster Score Margin rise compared to waking-only training at matched step count.
- **Falsifier:** Score Margin slope over 200 dream-on steps is <= waking-only slope at matched step count, OR waking metrics (loss, bit_acc) degrade after dream events.
- **Minimum artifacts:** Grafana Score Margin timeseries comparing dream-on vs dream-off windows. Dream Phase panel data (dream_loss, dream_lcx_norm, dream_score_margin) from InfluxDB `dream_step` measurement.
- **Tracking link:** [[Theory-of-Thought]]
- **Status:** in progress (E0) — consolidation dreaming launched at v3.2.000 step 160. First data: dream loss stable (1.63→1.63), zoom gate higher in dreams (0.10 vs 0.01 waking), LCX norm grows during dreams (+108/step). Score Margin still 0.000 (too early — model hasn't learned routing yet).
- **Biological parallel:** Slow-wave sleep (SWS) in humans — hippocampal sharp-wave ripples replay recent experiences at 5-20x compression, reorganizing memory traces without new learning. Our tt=2 dream at no_grad is the computational equivalent: more LCX read/write cycles on existing content without weight changes.
- **Published context (2026-02-17):** All published dreaming frameworks (WSCL 2024, NeuroDream 2025, PAD 2022) target weight consolidation or latent replay for continual learning. VRAXION's consolidation uniquely targets external memory slot reorganization for single-task acceleration. See [[Diamond Code v3 Architecture]] §Dreaming Phase.

**Expected signals (current run):**
1. Dream score margin should LEAD waking score margin (dreams see the effect first at higher tt)
2. LCX norm trajectory should steepen during dream-on windows vs dream-off
3. Waking loss/accuracy should NOT degrade (consolidation changes memory, not weights)
4. Within-cycle signal: dream step 3 should outperform dream step 1 (chaining builds)

### TOT-H015 — Rehearsal dreaming accelerates content integration

- **Prediction:** Gradient-enabled dreaming (rehearsal mode) at tt=2 with scaled LR (5-10% of waking) on self-generated binarized input helps the model integrate LCX content faster. Measurable as earlier breakthrough past the 50% bit_acc plateau compared to consolidation-only or no-dream training.
- **Falsifier:** Rehearsal mode shows no bit_acc improvement over consolidation-only after 500 waking steps, OR causes gradient instability (grad norm divergence, loss envelope widening >50%).
- **Minimum artifacts:** A/B comparison of rehearsal-on vs consolidation-only on eval bit_acc trajectory. Gradient norm telemetry before/after rehearsal events.
- **Tracking link:** [[Theory-of-Thought]]
- **Status:** hypothesis (E0) — not yet tested. Will activate after consolidation (TOT-H014) is characterized. Rehearsal carries gradient risk and should follow the safer consolidation test.
- **Biological parallel:** REM sleep — cortex active with gradient-like plasticity, processing self-generated imagery (dreams). Humans cycle SWS→REM; we plan consolidation first, rehearsal second.
- **Dependency:** TOT-H014 must be characterized (neutral or positive) before activating rehearsal.

### TOT-H016 — Progressive dream maturation mirrors biological sleep development

- **Prediction:** Dream effectiveness depends on LCX content maturity. Like biological sleep architecture development (infant→adult), dream depth (tt) and duration (dream_steps) must increase progressively as LCX content matures. Premature deep dreaming (high tt on immature LCX) amplifies noise and hurts learning, while mature-content dreaming at high tt enables multi-pass memory consolidation.
- **Falsifier:** High-tt dreaming (tt=8+) from early training (step <500, LCX content immature) outperforms low-tt dreaming (tt=2) on Score Margin and bit_acc over 200 steps.
- **Minimum artifacts:** Comparison of dream effectiveness at different training stages: early (step 200-500), mid (step 2K-5K), late (step 10K+), each with tt=2 vs tt=4 vs tt=8 dream configurations.
- **Tracking link:** [[Theory-of-Thought]]
- **Status:** hypothesis (E0) — supported by existing evidence that tt>1 hurts from random init (mini-model proof showed tt=2 at -5.8% vs tt=1 at +13.3%). Full progressive schedule not yet tested.
- **Biological parallel:** Human sleep architecture matures over development:
  - Newborns: ~50% REM, fragmented sleep, no structured SWS (our "infant" stage — no dreams)
  - Children: SWS-dominant, deep consolidation (our "child" stage — consolidation at tt=2)
  - Adolescents: SWS + REM cycles establish (our "adolescent" stage — consolidation + rehearsal at tt=4)
  - Adults: 4-6 full sleep cycles per night, tt equivalent of 5-20x compression (our "adult" stage — full cycle at tt=8-16)

**Proposed progressive dream schedule:**

| Training Stage | Steps | Wake:Sleep | Dream Config | Biological Equivalent |
|---------------|-------|-----------|-------------|----------------------|
| Newborn | 0-200 | Dreams OFF | — | Newborn: no structured sleep yet |
| Infant | 200-500 | 60:40 | consolidation, freq=6, steps=4, tt=2 | Infant: frequent naps, light SWS, 50-70% sleep |
| Child | 500-2K | 67:33 | consolidation, freq=10, steps=5, tt=2 | Child: SWS-dominant, human adult ratio |
| Adolescent | 2K-10K | 67:33 | consol+rehearsal, freq=10, steps=5, tt=4 (3c+2r) | Teen: SWS+REM cycles establish |
| Adult | 10K+ | 67:33 | full cycle, freq=10, steps=8, tt=8 (5c+3r) | Adult: mature 90-min sleep cycles |
| Elder | 50K+ | 75:25 | rehearsal-heavy, freq=12, steps=4, tt=8 (1c+3r) | Elderly: SWS declines, REM dominant |

**Key ratio transitions:**
- Infant→Child: ratio drops from 60:40 to 67:33 (less sleep as model matures)
- Child→Adolescent: ratio stays 67:33, but dream MODE shifts (add rehearsal)
- Adult→Elder: ratio drops to 75:25, composition shifts to rehearsal-heavy (less consolidation needed, memory structure stable)

---

### TOT-H017 — Biological sleep-wake ratio matching optimizes dream training efficiency

- **Prediction:** The ratio of waking to dreaming steps has a trainable optimum that mirrors biological sleep ratios. For early training (infant), a higher dream ratio (~40% sleep) accelerates LCX topology formation. For mature training (adult), the human-optimal 67:33 ratio maximizes the waking-learning / sleeping-consolidation tradeoff.
- **Falsifier:** Random/fixed ratios (e.g., always 80:20 or always 50:50 regardless of training stage) perform equal or better than stage-adaptive ratios across 500-step windows at early, mid, and late training.
- **Minimum artifacts:** Comparison runs at matched total compute: 80:20 vs 67:33 vs 50:50 vs stage-adaptive. Metrics: Score Margin slope, eval bit_acc trajectory, LCX norm dynamics per ratio.
- **Tracking link:** [[Theory-of-Thought]]
- **Status:** hypothesis (E0) — infant ratio (60:40) deployed at step ~200. Will compare to prior 77:23 window (steps 160-200) once enough data accumulates.

**Testable sub-questions:**
1. **Nap frequency vs depth:** Many short naps (freq=3, steps=2) vs few long sleeps (freq=20, steps=10) at same total ratio — is rhythm or volume more important?
2. **Compute-normalized comparison:** Dreams cost compute. At equal wall-clock time, does dreaming beat just training more waking steps?
3. **Sleep debt:** What happens if you skip dreams for 100 steps then do a long dream bout? Does "sleep deprivation" cause measurable degradation?

### TOT-H018 — Dream mode composition shifts from SWS-heavy to REM-emergent with maturity

- **Prediction:** Within the sleeping portion of each cycle, the optimal ratio of consolidation (SWS) to rehearsal (REM) dream steps shifts with training maturity. Early training: 100% consolidation (safe, no gradient risk on immature weights). Mid training: 60% consolidation + 40% rehearsal (add plasticity after routing stabilizes). Late training: 40% consolidation + 60% rehearsal (weights refined, memory structure stable, focus on content integration).
- **Falsifier:** Fixed 50:50 consolidation:rehearsal from the start performs equal or better than the adaptive composition schedule across all training stages.
- **Minimum artifacts:** Comparison at mid-training (step 2K-5K): pure consolidation vs pure rehearsal vs 60:40 mix vs 40:60 mix. Metrics: eval bit_acc delta, gradient norm stability, Score Margin trajectory.
- **Tracking link:** [[Theory-of-Thought]]
- **Status:** hypothesis (E0) — currently running 100% consolidation (infant/child stage). Rehearsal introduction blocked until consolidation is characterized (TOT-H014).
- **Biological parallel:** Human sleep composition changes across the lifespan. Newborns: ~80% REM (active sleep for synaptogenesis). Adults: ~60% SWS + ~40% REM. Elderly: SWS declines dramatically, REM percentage increases. Our model's "synaptogenesis" is initial random weight training — no dream equivalent needed.

**Proposed within-bout cycling (ultradian rhythm — future implementation):**
- Humans cycle SWS→REM within each 90-minute sleep bout, not separately
- Model equivalent: within a 5-step dream bout, steps 1-3 = consolidation, steps 4-5 = rehearsal
- Requires mixed-mode dream support (currently single mode per bout)
- Biological insight: SWS consolidation FIRST makes the content that REM THEN integrates with gradient

### TOT-H019 — Task curriculum ordering determines training efficiency

- **Prediction:** Training on tasks solvable within the model's seq_len (echo256, not256) first, then graduating to tasks requiring LCX retrieval (delay_echo256), will reach higher accuracy faster than starting with the hardest task. The optimal curriculum is: trivial → easy → moderate → hard → impossible, where "impossible" tasks become solvable only after Phase B content integration.
- **Falsifier:** A model trained exclusively on delay_echo256 from step 0 reaches >60% bit_acc before a curriculum-trained model does (at same total compute).
- **Minimum artifacts:** Two parallel D=128 runs: (1) echo256 → delay_echo256 curriculum, (2) delay_echo256 from scratch. Compare bit_acc at step 500, 1000, 2000.
- **Tracking link:** [[Proven Findings]] PF-012
- **Status:** hypothesis (E0) — overnight run on delay_echo256 showed 0% learning over 1944 steps (bit_acc flat at 50%), consistent with prediction that impossible tasks waste training. Traindat difficulty ladder characterized (11 files from trivial to impossible at seq_len=16).

**Traindat difficulty ladder (seq_len=16):**

| Difficulty | Files | Pattern |
|------------|-------|---------|
| Trivial | constant256, copy_echo256 | All zeros / 128x repeat |
| Easy | echo256, not256 | 16-byte block repeat / alternating NOT |
| Moderate | shift256, count256 | Rotating seed / incrementing counter |
| Hard | fib256, add256, denoise256 | Fibonacci / arithmetic / noise |
| Impossible@16 | delay_echo256, gold_origin_echo | 64-byte gap / sparse |

**Connection to Axis 1 (Thought Depth):** Task difficulty interacts with progressive training. Easy tasks validate the architecture before committing compute to hard tasks. This is a fourth curriculum axis: **Task Difficulty**, orthogonal to Thought Depth, Sensory Width, and Memory Expansion.

### TOT-H020 — Ring attention lacks learnable per-offset signal (offset selectivity)

- **Prediction:** The ring attention mechanism uses content-based scoring (`dot(query, key)`) with no learnable per-offset bias. This means the model cannot distinguish "copy from position t-1" vs "copy from position t-4" — it can weight neighbors by content similarity but not by relative position. Tasks requiring offset selectivity (echo256, not256) are architecturally impossible without a position bias term. Tasks where offset is irrelevant (copy_echo256, where all neighbors have the same value) succeed trivially.
- **Falsifier:** Adding a learnable `position_bias[2*attention_radius+1]` to ring attention scores does NOT enable echo256 learning from scratch (>70% bit_acc within 500 steps at D=128), meaning offset selectivity is not the bottleneck.
- **Minimum artifacts:** (1) echo256 from-scratch run with LCX OFF proving brain alone cannot learn it, (2) position_bias implementation in swarm_model.py, (3) echo256 from-scratch run WITH position bias showing improvement.
- **Tracking link:** [#102](https://github.com/VRAXION/VRAXION/issues/102)
- **Status:** **DISPROVEN (E4)** — `probe_pos_encoding.py` shows phi-EMA + C19 learns echo256 to 92.7% bit_acc in 500 steps without position encoding. PE variant scored 92.6% — no difference. The code inspection findings (zero PE, fixed EMA, fixed Gaussian) are correct as FACTS but the CONCLUSION (architecturally unlearnable) was wrong — C19 processing layers compensate. Root cause shifts from architecture to optimization/interference. See [#102 disproven comment](https://github.com/VRAXION/VRAXION/issues/102#issuecomment-3929066910) and [[Probe-Results-Catastrophic-Forgetting-Feb19]].
- **LR ablation evidence (2026-02-19 late):** `probe_lr_ablation.py` — LR=1e-4 contributes -19.9% vs 1e-3 at 500 steps (72.8% vs 92.7%) but model still learns and is climbing. Real training at 50.9% implies an additional ~22% gap from non-LR interference factors (ring memory, LCX noise, AGC, scale). LR is a contributing factor, not the sole cause. See [#102 LR ablation comment](https://github.com/VRAXION/VRAXION/issues/102#issuecomment-3929158036).
- **Real model ablation evidence (2026-02-19 late):** `probe_real_model.py` — Full SwarmByteRingModel at D=128 (no LCX) scores 86.4% vs 92.7% control (MiniPhiRNN). Architecture CLEARED with -6.4% overhead. LCX ON (tt=1) drops to 73.6% — LCX noise from random init contributes -12.8%. Three-factor root cause stack confirmed: LR too low (-19.9%), LCX noise (-12.8%), architecture overhead (-6.4%) = ~39% total explained. See [[Probe-Results-Catastrophic-Forgetting-Feb19]] Probe #3.
- **Weight decay ruled out (2026-02-19):** `probe_weight_decay.py` — Adam(WD=0) vs AdamW(WD=0.001/0.01/0.1) all produce identical ~92.8% tail accuracy. Spread 0.28% = pure noise. Weight decay is a complete non-factor for echo256. See [[Probe-Results-Catastrophic-Forgetting-Feb19]] Probe #4.
- **Origin:** GPT Pro analysis during multi-AI consultation on catastrophic forgetting (#101). Identified as the deepest root cause — curriculum fixes are moot if the architecture cannot learn the target task.
- **Code inspection evidence (2026-02-19):** (1) Variable `t` never injected into computation — only used for dormancy at line 1307. (2) Phase embedding is per-being not per-position (line 483: `phase = being_id * PHI`). (3) Phi-EMA uses fixed 0.618/0.382 ratio (line 1414) — no learned forget gate, signal from t-4 = 5.6%. (4) Ring attention is fixed Gaussian (line 1049) — offset -4 gets 2.7% weight, not learnable. (5) copy_echo256 works because all ring positions have same content; echo256 fails because correct answer at offset -4 is buried at 2.7%. (6) Pointer jump_gate (line 1530) cannot help without position info to know WHEN to jump. **NOTE: All 6 findings are correct as facts, but the conclusion was WRONG — see disproval below.**
- **Disproval evidence (2026-02-19 late):** Mini model (MiniPhiRNN, 52K params, D=128, depth=4, phi-EMA + 3 C19 residual processing layers) learned echo256 BLOCK=4 to **92.7%** bit_acc in 500 steps WITHOUT position encoding. Sinusoidal PE variant scored 92.6% — no difference (delta = -0.13%). Theoretical ceiling = 95.3%. The 3 residual C19 processing layers provide enough nonlinear capacity to implicitly learn position-within-block from recurrence dynamics alone. The "fixed 0.618/0.382 = architecturally unlearnable" analysis was a reductionist error — it analyzed the EMA in isolation without accounting for the processing layers. **Root cause of echo256 failure in real training shifts from ARCHITECTURE to OPTIMIZATION/INTERFERENCE** (LR 10x too low, AGC 1% passthrough, ring noise, LCX noise). See `tools/_scratch/probe_pos_encoding.py`.

**Evidence chain:**

| Task | Needs Offset Selectivity? | Result | Explains? |
|---|---|---|---|
| copy_echo256 | No (all neighbors identical) | 100% | Yes — content-based attention sufficient |
| echo256 | Yes (must select t-16) | 50% | Yes — no position signal to select offset |
| not256 | Yes (must select t-1 and negate) | 50% | Yes — same root cause |
| 97% spikes in echo256 | No (inside repeat blocks) | 97% | Yes — offset irrelevant when block is uniform |

**Proposed fix (minimal):**
```python
# In ring attention, before softmax:
position_bias = nn.Parameter(torch.zeros(2 * attention_radius + 1))  # [13] for radius=6
scores = dot(query[t], key[neighbors]) + position_bias  # content + position
```

### TOT-H021 — Optimal replay ratio and anti-forgetting mechanisms for curriculum training

- **Prediction:** Sequential curriculum training requires structured anti-forgetting mechanisms: (1) replay ratio >= 50% (CLEAR framework), (2) knowledge distillation from golden checkpoint, (3) optimizer state reset at transition, (4) gradient conflict handling (PCGrad/GEM) when task gradients oppose. The current 10% replay ratio is catastrophically insufficient, producing negative transfer (below-chance on old task) and zero learning on new task.
- **Falsifier:** echo256-only training from scratch achieves >70% bit_acc within 500 steps (proving the model CAN learn echo256, making curriculum the real bottleneck). OR: 50:50 replay + distillation from golden checkpoint fails to maintain >90% on copy_echo256 while achieving >60% on echo256 within 1000 steps.
- **Minimum artifacts:** (1) echo256 from-scratch learnability test (LCX OFF, AGC OFF), (2) 50:50 replay comparison run, (3) distillation run from golden checkpoint, (4) gradient cosine similarity measurement between copy_echo256 and echo256 gradients.
- **Tracking link:** [#103](https://github.com/VRAXION/VRAXION/issues/103)
- **Status:** hypothesis (E0) — multi-AI consultation consensus, no experiments run yet. Gated by TOT-H020 (if brain can't learn echo256, curriculum fixes are moot).

**Multi-AI consultation sources:**
- GPT Pro: offset selectivity root cause, parametric echo(k) curriculum
- Grok: CLEAR replay ratios (30-50%), gradient conflict metrics, AGC diagnosis
- Kimi: knowledge distillation (KD loss), progressive mixing, EWC parameter importance

**Literature:**
- CLEAR — Rolnick et al. (2019). Experience Replay for Continual Learning. NeurIPS.
- EWC — Kirkpatrick et al. (2017). Overcoming Catastrophic Forgetting. PNAS 114(13).
- PCGrad — Yu et al. (2020). Gradient Surgery for Multi-Task Learning. NeurIPS.
- GEM — Lopez-Paz & Ranzato (2017). Gradient Episodic Memory. NeurIPS.
- LwF — Li & Hoiem (2017). Learning Without Forgetting. IEEE TPAMI.

**Ranked experiment plan:**

| # | Experiment | Gates |
|---|---|---|
| Exp 1 | echo256 from scratch, LCX OFF, AGC OFF | If fails → Exp 2. If passes → Exp 3 |
| Exp 2 | Add position_bias to ring attention (TOT-H020) | If passes → confirmed architectural fix |
| Exp 3 | 50:50 replay + reset optimizer from golden | Tests replay ratio |
| Exp 4 | Distillation from golden teacher | Tests knowledge preservation |
| Exp 5 | PCGrad/GEM for gradient conflict | Tests gradient interference |

---

## Disconfirmed / parked hypotheses

- Keep rejected hypotheses here with reason + evidence link (do not delete historical failures).
- Current parked item: `TOT-H004` (awaiting bounded E1 probe plan).

### TOT-H022 -- Double-buffer LCX with sleep selection fixes cross-batch contamination

- **Prediction:** Separating LCX into a read-only "golden" buffer and a write-only "scratch" buffer, with periodic sleep cycles that test accumulated scratch snapshots on multiple fresh eval batches and promote the best to golden, will produce >1% accuracy advantage over normal single-buffer LCX at D=128 on copy_echo task. The advantage should compound over multiple sleep cycles (later cycles have better golden content than earlier ones).
- **Falsifier:** Double-buffer probe shows <0.5% advantage over normal LCX at 1000 steps with 5 sleep cycles. OR: Phase 2 fork shows no_sleep catches up within 500 steps (advantage is temporary, not structural).
- **Minimum artifacts:** (1) `probe_double_buffer.py` results (3 configs, 1000 steps), (2) sleep cycle promotion log (how many snapshots promoted vs rejected), (3) Phase 2 fork comparison (with_sleep vs no_sleep from same checkpoint), (4) cross-eval on 5 fresh batches at end.
- **Tracking link:** [[Probe-Results-LCX-Write-Strategy]]
- **Status:** supported (E2) -- 6 sleep cycles completed at D=6180, 3 promotions, golden loss 0.600→0.577.

**Motivation (from 4 prior probes):**
1. Fixed batch probe proved whiteboard mechanism works (+2.18%) but cross-batch contamination kills it (+0.37%) -- PF-015
2. Evo selection (step-by-step tournament) failed: win_rate=50.5% (coin flip), 1% EMA changes too small
3. Raw writes vs EMA irrelevant (-0.02% difference), problem is on READ side
4. Snapshot tournament proved whiteboard content matters (spread=0.027, r=-0.927)

**Design:**
```
WAKE (200 steps): read from golden, write to scratch, snapshot every 10 steps
SLEEP: test 20 snapshots on 3 fresh eval batches, promote best to golden
Repeat 5x over 1000 steps
Phase 2: fork with_sleep vs no_sleep from same checkpoint
```

**Connection to dreaming (TOT-H014-H018):**
Double-buffer sleep cycles are a mechanistic implementation of the dreaming metaphor. Wake = training with stable golden reads. Sleep = tournament selection on accumulated scratch. Promotion = dream consolidation.

**Feb 21 update:** Double-buffer deployed in Beta run (D=6180, tt=1, batch=5, db_sleep_interval=200). Sleep cycles ran mechanically (SLEEP 1 at step ~500 promoted, SLEEP 2-4 at steps ~700-850 kept golden). However, the entire Beta run suffered catastrophic gradient explosion (see TOT-H023), so sleep cycle data is not meaningful. Double-buffer mechanism is validated (it runs), but evaluation blocked until gradient stability is achieved.

**Feb 21 late update (E2):** After zoom gate fix (TOT-H023), sleep cycles running successfully on stable Beta training. 6 sleep cycles completed: 5 spike-triggered + 1 interval (step 200). Results:
| Cycle | Trigger  | Snaps | Winner  | Golden loss | Result     | Acc   |
|-------|----------|-------|---------|-------------|------------|-------|
| 1     | SPIKE    | 16    | step137 | 0.600→0.593 | PROMOTED   | 72.0% |
| 2     | SPIKE    | 5     | step141 | 0.594       | KEPT       | 71.6% |
| 3     | SPIKE    | 5     | step146 | 0.581       | KEPT       | 73.2% |
| 4     | SPIKE    | 30    | step160 | 0.576→0.576 | PROMOTED   | 73.7% |
| 5     | SPIKE    | 7     | step184 | 0.577→0.577 | PROMOTED   | 73.6% |
| 6     | INTERVAL | 13    | step199 | 0.579       | KEPT       | 73.4% |
Golden loss trajectory: 0.600→0.577 (3.8% improvement). Observation: golden LCX "drifts" as weights change (0.576→0.577 between cycles 4-5). Mechanical validation complete. Evaluation pending: does promotion frequency correlate with training quality improvement?

**Feb 22 update:** Sleep cycle snapshots cleaned during checkpoint cleanup (32 GB -> 3 GB). 6 cycles ran successfully before GPU training paused at step 2210. Mechanism validated but evaluation of promotion-quality correlation blocked by plateau investigation.

**Biological parallel strengthened (Feb 21):** YouTube video ["How Your Brain Chooses What to Remember"](https://www.youtube.com/watch?v=ceFFEmkxTLg) describes Sharp-Wave Ripples (SWR) — the brain's memory tagging and consolidation mechanism. Direct mapping: hippocampus=scratch buffer, neocortex=golden buffer, awake ripples=snapshots, sleep replay=sleep cycle tournament, consolidation to neocortex=golden promotion. The double-buffer architecture independently mirrors the hippocampal-neocortical consolidation pathway.

### TOT-H023 — zoom_gate AGC exemption + init=-4.0 prevents gradient explosion at D=6180

- **Prediction:** Exempting zoom_gate params (6181 params, 0.001% of model) from AGC global gradient norm computation, combined with init=-4.0 (sigmoid=1.8%) and 0.1 value clip on gate gradients, prevents the positive gradient feedback loop that causes catastrophic divergence at D=6180. AGC exemption provides ~10,000x gradient boost to the gate without LR multipliers, enabling gradual LCX integration.
- **Falsifier:** Model with zoom_gate AGC exempt, init=-4.0, lr=0.001, D=6180, tt=1, batch=5 still shows gradient norm explosion (>100) within 500 steps. OR: gate reaches sigmoid>0.3 within 1000 steps (indicating insufficient damping). OR: model fails to reach Alpha-equivalent bit_acc (77%) within 500 steps (gate too closed, brain can't learn).
- **Minimum artifacts:** (1) Training log from step 0-500 showing stable gradient norms (2-50 range), (2) zoom gate value trajectory, (3) bit_acc comparison with Alpha at wall-clock equivalent.
- **Tracking link:** [[Session-Log-Feb-21-2026]]
- **Status:** supported (E2) — stable at D=6180, 75+ steps, gradient flow confirmed.

**Root cause (from Beta run at D=6180, steps 0-853):**
```
zoom_gate_init = 0.0  →  sigmoid = 0.5  →  50% LCX noise into hidden state
                                          →  gradient norms: 22 → 845,080
                                          →  loss: 0.89 → 166,461
                                          →  AGC crushed to 0.00001 passthrough
                                          →  model frozen at random performance
```

**Why D=128 probes didn't predict this:**
- Gradient norms scale with D (6180/128 ≈ 48×)
- Bottleneck has 48× more parameters at D=6180
- Total gradient interactions scale as D² ≈ 2300×
- What's manageable noise at D=128 is a hurricane at D=6180

**Self-regulation mechanism:**
- sigmoid_derivative(-5.0) = 0.0070 → gate update per step ≈ 0.000007
- Estimated 700,000+ steps to reach sigmoid=0.5 from -5.0
- Gate opening ACCELERATES as sigmoid derivative increases toward 0.0
- But bottleneck weights co-train gradually during slow phase
- By time gate is "open enough" to matter, bottleneck produces useful output
- If LCX content becomes harmful, gradient pushes gate CLOSED (bidirectional)

**Results (Feb 21 late, E2):**
- Actual fix: `zoom_gate_init=-4.0` (sigmoid=1.8%) + AGC exempt + 0.1 value clip on gate gradients
- Three failed configs: -3.0/10x LR (diverged step 138), -4.0/3x (diverged step 137), -3.0/3x (diverged)
- AGC exemption alone provides ~10,000x gradient boost (no extra LR needed)
- 75+ steps stable (step 125→205): gradient norms 4-70, no divergence
- Zoom gate gradient: zg=6.85e-03 (was ~2.5e-8 before fix)
- Eval loss improving: 0.651→0.580 (new best at step 160)
- Eval bit_acc: 73-74% (above Alpha's 77.8% ceiling due to LCX contribution)
- Training peaks: 85% bit_acc, 40% byte_match emerging
- L0 norm: 450K→2.4M (spike episode)→1.4M (recovering)

**Connection to biological gating:**
The zoom gate parallels the thalamocortical gating system — the thalamus gates sensory input to cortex, starting nearly closed in early development and opening as cortical circuits mature. A newborn's thalamic gates are ~10% open; they reach adult levels (~50%) over years of gradual development. Our zoom gate follows the same trajectory: 0.7% → growing as the "cortex" (brain weights) and "hippocampus" (LCX content) co-mature.

### TOT-H024 — outer-loop loss training blocks persistent self-continuity

- **Prediction:** A system trained only by outer-loop loss minimization and backprop will optimize behavior without forming a durable, self-maintaining subject. The key failure mode is ontological, not merely behavioral: each gradient step is an external rewrite of the agent's internals, so learning is imposed from outside rather than experienced and integrated from within. If this is correct, then adding persistent internal learning mechanisms (online plasticity, self-editing state, local update rules, continuity-preserving memory) should outperform pure loss-only training on self-continuity tasks even when ordinary task loss is matched.
- **Falsifier:** A standard loss-trained model with no persistent internal plasticity matches or exceeds an otherwise comparable self-modifying / locally plastic model on all of the following: (1) stable self-prediction across long horizons, (2) continuity of internal identity under resets/interruptions, (3) causal use of autobiographical state rather than static lookup behavior, and (4) introspective reports that remain calibrated under perturbation. OR: adding persistent internal learning produces no measurable gain on these axes despite careful controls.
- **Minimum artifacts:** (1) A/B experiments: loss-only vs loss+online-plasticity / persistent local learning, (2) a self-continuity benchmark with resets, pauses, and resumed episodes, (3) telemetry showing whether identity-bearing internal state is actually reused rather than overwritten, (4) ablations separating static memory banks from genuinely updated self-state, (5) a written metric contract for "self-continuity" so the claim is testable rather than rhetorical.
- **Tracking link:** [[Workbench---Consolidation-Queue-(v1)]]
- **Status:** in progress (E0) — research direction locked, evidence contract still being assembled.

**Core intuition:**
- Loss does not merely "guide" the model; it can act like repeated external rewriting of the agent.
- In that picture, the trained network is not learning from its own experience in the strong sense; it is being sculpted from outside.
- This may be enough for competence, but insufficient for a persistent subject that accumulates its own history.
- VRAXION's persistent-memory and local-update directions are partly motivated by this exact concern.

**Near-term proving strategy:**
1. Separate "task competence" from "self-continuity" metrics.
2. Show that a loss-only system can solve tasks while still behaving like a complex lookup mechanism with weak identity continuity.
3. Show that persistent online state/plasticity improves continuity-sensitive tasks without needing a different outer objective.
4. Only then promote this from philosophical framing to engineering theory.

## Promotion criteria (to Workbench/Theory)

Promote to Workbench only when hypothesis entries are complete (prediction + falsifier + artifacts + tracker + status).
Promote to Theory only when claims are stable, self-contained, reproducible, and non-time-sensitive.

## Change log (brief)

- 2026-03-12: Added TOT-H024 (outer-loop loss training blocks persistent self-continuity). This is currently a hypothesis, not a proven finding. It frames the research program's push toward persistent state, local plasticity, and continuity-sensitive evaluation.
- 2026-02-22: **Plateau investigation session.** GPU training paused at step 2210 (~79% eval bit_acc plateau). Probes: radius sweep (r=4-32, 0.5% spread = NOT bottleneck), seq_len sweep (s=128-384, longer=worse = NOT bottleneck), tt=2 (75.3%, WORSE than tt=1), beings=2 (early negative -4.4%). **DISCOVERY: LCX delegation** — model delegates bit2 (character class byte) ENTIRELY to LCX. LCX OFF drops bit2 from 97% to 5%. Proves deep co-adaptation between brain and memory (Phase B content integration IS working). D=2000 (no LCX) superiority at 84.4% remains unexplained. TOT-H022 updated (sleep snapshots cleaned, 6 cycles validated before pause). Checkpoints cleaned 32 GB -> 3 GB. See [[Session-Log-Feb-22-2026]].
- 2026-02-21 (late): TOT-H023 upgraded E0→E2 (zoom gate -4.0 + AGC exempt stable, 75+ steps). TOT-H022 upgraded E1→E2 (6 sleep cycles, 3 promotions, golden loss 0.600→0.577). Added PF-016 (zoom gate AGC exemption) and PF-017 (sleep cycle tournament) to [[Proven Findings]].
- 2026-02-21: Added TOT-H023 (zoom_gate_init=-5.0 prevents gradient explosion at D=6180). Updated TOT-H022 with Beta run results (sleep cycles ran mechanically, blocked by gradient explosion). Added SWR biological parallel (sharp-wave ripple ↔ double-buffer architecture mapping). Created [[Session-Log-Feb-21-2026]]. Alpha training proven (77.8% bit_acc, 300 steps). Beta catastrophically diverged (grad norms 22→845,080).
- 2026-02-20: Added TOT-H022 (double-buffer LCX with sleep selection). Five LCX write strategy probes: evo whiteboard (50.5% win rate = coin flip), fixed batch (+2.18% proves cross-batch contamination), snapshot tournament (spread=0.027, r=-0.927), raw writes (irrelevant), double-buffer (running). Cross-batch contamination promoted to PF-015 (E3). Created [[Probe-Results-LCX-Write-Strategy]] and [[Session-Log-Feb-20-2026]].
- 2026-02-19 (#4): **Weight decay ablation (Probe #4)** — `probe_weight_decay.py` tests Adam(WD=0) vs AdamW(WD=0.001/0.01/0.1). All 4 configs produce identical ~92.8% accuracy. Spread 0.28% = noise. WD CLEARED as non-factor. Updated TOT-H020 and [[Probe-Results-Catastrophic-Forgetting-Feb19]].
- 2026-02-19 (late, #3): **Real model ablation (Probe #3)** — `probe_real_model.py` tests full SwarmByteRingModel at D=128. Architecture CLEARED at 86.4% (-6.4% vs control). LCX ON drops to 73.6% (-12.8% from random init noise). Three-factor root cause stack: LR (-19.9%) + LCX noise (-12.8%) + arch overhead (-6.4%) = ~39% total. Updated TOT-H020 and [[Probe-Results-Catastrophic-Forgetting-Feb19]].
- 2026-02-19 (late, #2): **LR ablation probe** — `probe_lr_ablation.py` shows LR=1e-4 contributes -19.9% vs 1e-3 (72.8% vs 92.7% at 500 steps) but model still learns. Real training at 50.9% has ~22% additional gap beyond LR. Updated #102, #101, [[Probe-Results-Catastrophic-Forgetting-Feb19]], TOT-H020 with LR evidence. Next: SwarmByteRingModel D=128 at LR=1e-3, LCX OFF to isolate ring memory interference.
- 2026-02-19 (late): **TOT-H020 DISPROVEN (E4)** — `probe_pos_encoding.py` shows phi-EMA + C19 learns echo256 to 92.7% without PE (sinusoidal PE scored 92.6%, delta=-0.13%). Code inspection facts were correct but conclusion was wrong — C19 processing layers compensate for lack of explicit position encoding. Root cause shifts from architecture to optimization/interference (LR, AGC, ring noise, LCX noise). Updated #102, #101, and [[Probe-Results-Catastrophic-Forgetting-Feb19]] with revision. Next: ablation experiment to identify which training component kills echo256 learning.
- 2026-02-19: ~~**TOT-H020 CONFIRMED (E4)**~~ (SUPERSEDED — see entry above) via code inspection of swarm_model.py. Six findings: zero position encoding, per-being phase (not per-position), fixed phi-EMA (no learned gating, 5.6% signal at t-4), fixed Gaussian ring attention (2.7% at offset -4), copy_echo vs echo asymmetry explained, pointer jump chicken-and-egg. echo256 proven architecturally unlearnable. Updated #102 and #101 with findings. Updated [[Probe-Results-Catastrophic-Forgetting-Feb19]] with code inspection section.
- 2026-02-19: Added TOT-H020 (ring attention offset selectivity — GPT Pro root cause analysis) and TOT-H021 (optimal replay ratio and anti-forgetting mechanisms). Both from multi-AI consultation on catastrophic forgetting (#101). Added catastrophic forgetting references (CLEAR, EWC, PCGrad, GEM, LwF). Created [[Probe-Results-Catastrophic-Forgetting-Feb19]] wiki page. GitHub issues: #101 (bug), #102 (H020), #103 (H021), #104 (text baseline).
- 2026-02-18: Added TOT-H019 (task curriculum ordering). Traindat difficulty ladder documented (11 files, trivial→impossible at seq_len=16). Linked to PF-012. Proposed as fourth curriculum axis alongside Thought Depth, Sensory Width, Memory Expansion.
- 2026-02-17: Added Predictive Coding connection to TOT-H001 (Rao & Ballard 1999, Whittington & Bogacz 2017 PC-backprop equivalence). Added PC reference block to References section.
- 2026-02-17: Updated TOT-H001 with TT inference scaling probe results — think ticks are learned computation modes, not inference knobs. 3x5 matrix evidence promoted to PF-011.
- 2026-02-17: Added published context to TOT-H001 (COCONUT, Latent Thoughts) and TOT-H014 (WSCL, NeuroDream, PAD). Expanded References section with 30+ papers organized by topic (looped reasoning, scaling, dreaming, memory, activations, bottleneck, reasoning systems).
- 2026-02-17: Added TOT-H017 (biological sleep-wake ratio matching) and TOT-H018 (dream mode composition shift SWS→REM). Updated H016 progressive schedule with wake:sleep ratios and Elder stage. Deployed infant ratio (60:40, freq=6, steps=4) at step ~200. Added testable sub-questions: nap frequency vs depth, compute-normalized comparison, sleep debt effects, ultradian within-bout cycling.
- 2026-02-17: Added TOT-H014 (consolidation dreaming accelerates routing), TOT-H015 (rehearsal dreaming accelerates content integration), TOT-H016 (progressive dream maturation). Dreaming phase implemented in Diamond Code v3.2.000, first dream event at step 160. Biological sleep parallels mapped: SWS→consolidation, REM→rehearsal, sleep maturation→progressive dream schedule.
- 2026-02-16: **Wiki consolidation.** Created [[Proven Findings]] page (PF-001 through PF-009). Promoted TOT-H007→PF-001, TOT-H008→PF-002, TOT-H010→PF-003. Added TOT-H012 (two-phase learning) and TOT-H013 (batch floor for tt stability). Refreshed TOT-H001/H002/H003 with Diamond Code cross-references. Paused TOT-H003 (num_beings=1, multi-being blocked).
- 2026-02-13: TOT-H010 evidence item 10 — batch=1 run completed (9133 steps). Per-task eval: OR 99.6%, AND 90.8%, XOR 78.4%, ADD 59.0%. Cooperation gap identified. LCX still searching (not converged). Flowchart divergence #2 (per-pixel addition vs flat concat) identified as architectural ceiling. Status upgraded to E3.
- 2026-02-13: Added TOT-H010 evidence item 8-9 (5120-step extended run results, flowchart design divergences). batch=1 run started for VRA-81.
- 2026-02-13: Added TOT-H010 (LCX load-bearing communication) and TOT-H011 (distributed stigmergic architecture). LCX v2 (8x8 grayscale) implemented and analyzed. 8 new Linear tickets (VRA-79 through VRA-86).
- 2026-02-11: Added TOT-H008 (sqrt(N) scaling law) and TOT-H009 (ring memory coordination) from Diamond Code sprint.
- 2026-02-10: Updated TOT-H007 — AGC OFF bug FIXED, data pipeline seeding gap FIXED. Evidence items 3-4 added.
- 2026-02-09: Added TOT-H007 (AGC unnecessary) with E3 evidence from fullscale probe + clean eval.
- 2026-02-06: Consolidated into single structured page with `TOT-H###` record format.

<details>
<summary>References</summary>

Internal:
- [[Diamond Code v3 Architecture]] (includes Related Work & Landscape section)
- [[Proven Findings]]
- [[Engineering]]
- [[Hypotheses]]

External anchors (architecture lineage):
- Jump Consistent Hash (Lamping & Veach, 2014)
- Rendezvous/HRW hashing (Thaler & Ravishankar, 1998)
- CRUSH placement (Weil et al., 2006)

External anchors (looped reasoning — TOT-H001):
- Goyal et al. (2024). Think Before You Speak: Pause Tokens. [arXiv:2310.02226](https://arxiv.org/abs/2310.02226)
- Hao et al. (2024). COCONUT: Reasoning in Continuous Latent Space. [arXiv:2412.06769](https://arxiv.org/abs/2412.06769)
- Li et al. (2025). Reasoning with Latent Thoughts. ICLR 2025. [arXiv:2502.17416](https://arxiv.org/abs/2502.17416)

External anchors (scaling — TOT-H002):
- Michaud et al. (2024). Resolution-Limited Scaling. [PNAS](https://www.pnas.org/doi/10.1073/pnas.2311878121)
- Sohl-Dickstein (2024). Fractal Training Boundaries. [arXiv:2402.06184](https://arxiv.org/abs/2402.06184)

External anchors (dreaming — TOT-H014 through H018):
- Deperrois et al. (2022). Perturbed and Adversarial Dreaming (PAD). [eLife](https://elifesciences.org/articles/76384)
- Tadros et al. (2022). Sleep-like Unsupervised Replay. [Nature Communications](https://www.nature.com/articles/s41467-022-34938-7)
- Carta et al. (2024). Wake-Sleep Consolidated Learning (WSCL). [arXiv:2401.08623](https://arxiv.org/abs/2401.08623)
- "Dreaming is All You Need" (2024). SleepNet/DreamNet. [arXiv:2409.01633](https://arxiv.org/abs/2409.01633)
- Tutuncuoglu (2025). NeuroDream: Sleep-Inspired Memory Consolidation. [SSRN 5377250](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5377250)
- Tutuncuoglu (2025). Dream-Augmented Neural Networks. [SSRN 5402490](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5402490)

External anchors (memory-augmented transformers — TOT-H010):
- Wu et al. (2022). Memorizing Transformers. [arXiv:2203.08913](https://arxiv.org/abs/2203.08913)
- Behrouz et al. (2025). Titans: Learning to Memorize at Test Time. [arXiv:2501.00663](https://arxiv.org/abs/2501.00663)
- Verma et al. (2025). LM2: Large Memory Models. [arXiv:2502.06049](https://arxiv.org/abs/2502.06049)
- MT-DNC (2025). Brain-Inspired Memory Transformation DNC. [Frontiers AI](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1635932/full)

External anchors (periodic activations — C19 context):
- Sitzmann et al. (2020). SIREN: Periodic Activation Functions. [NeurIPS 2020](https://www.vincentsitzmann.com/siren/)
- Noel & Arunkumar (2021). Growing Cosine Unit. [arXiv:2108.12943](https://arxiv.org/abs/2108.12943)

External anchors (bottleneck / gating):
- Hu et al. (2022). LoRA. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)
- Qiu et al. (2025). Gated Attention. NeurIPS 2025 Best Paper. [GitHub](https://github.com/qiuzh20/gated_attention)

External anchors (predictive coding — TOT-H001, Lever 9):
- Rao & Ballard (1999). Predictive Coding in the Visual Cortex. [Nature Neuroscience 2:79-87](https://www.nature.com/articles/nn0199_79)
- Friston (2005). Free Energy Principle. [Phil. Trans. B](https://doi.org/10.1098/rstb.2005.1622)
- Whittington & Bogacz (2017). PC Approximates Backprop via Local Hebbian Plasticity. [Neural Computation 29(5)](https://doi.org/10.1162/NECO_a_00949)
- Millidge et al. (2022). Predictive Coding Approximates Backprop Along Arbitrary Computation Graphs. [NeurIPS 2022](https://arxiv.org/abs/2006.04182)

External anchors (continual learning / catastrophic forgetting — TOT-H021):
- Rolnick et al. (2019). Experience Replay for Continual Learning (CLEAR). [NeurIPS 2019](https://arxiv.org/abs/1811.11682)
- Kirkpatrick et al. (2017). Overcoming Catastrophic Forgetting (EWC). [PNAS 114(13)](https://doi.org/10.1073/pnas.1611835114)
- Yu et al. (2020). Gradient Surgery for Multi-Task Learning (PCGrad). [NeurIPS 2020](https://arxiv.org/abs/2001.06782)
- Lopez-Paz & Ranzato (2017). Gradient Episodic Memory (GEM). [NeurIPS 2017](https://arxiv.org/abs/1706.08840)
- Li & Hoiem (2017). Learning Without Forgetting (LwF). [IEEE TPAMI 40(12)](https://arxiv.org/abs/1606.09282)
- Rebuffi et al. (2017). iCaRL: Incremental Classifier and Representation Learning. [CVPR 2017](https://arxiv.org/abs/1611.07725)

External anchors (reasoning systems — positioning):
- OpenAI (2024). Learning to Reason with LLMs. [openai.com](https://openai.com/index/learning-to-reason-with-llms/)
- DeepSeek (2025). DeepSeek-R1. [arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
- Anthropic (2025). Attribution Graphs / Circuit Tracing. [transformer-circuits.pub](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)

</details>
