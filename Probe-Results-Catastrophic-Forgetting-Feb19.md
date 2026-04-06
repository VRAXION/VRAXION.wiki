# Probe Results: Catastrophic Forgetting during Curriculum Transition

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19
**Issues:** [#101](https://github.com/VRAXION/VRAXION/issues/101) (bug), [#102](https://github.com/VRAXION/VRAXION/issues/102) (TOT-H020), [#103](https://github.com/VRAXION/VRAXION/issues/103) (TOT-H021), [#104](https://github.com/VRAXION/VRAXION/issues/104) (text baseline)
**Status:** ~~ROOT CAUSE CONFIRMED~~ ~~**REVISED**~~ **ROOT CAUSE IDENTIFIED** — Three-factor stack confirmed: LR too low (-19.9%), LCX noise from random init (-12.8%), architecture overhead (-6.4%). Total explained ~39%.

---

## Question

Why does sequential curriculum training cause catastrophic forgetting? Specifically: transitioning from copy_echo256 (mastered at 100%) to echo256 (90:10 mix) causes copy_echo256 to collapse below random chance (47.5%) while echo256 shows zero learning (50.9%).

---

## Setup

- **Model:** D=128, depth=4, num_beings=1, binary bits mode (8 bits/byte)
- **Golden save:** Step 600, trained on copy_echo256 to 100% bit_acc
- **Transition config:**
  - 450 steps on echo256 (90% echo256, 10% copy_echo256 replay)
  - LR: ramped from 1e-4 to 3e-4 during transition
  - AGC: clamping to ~1% passthrough (overly aggressive)
  - LCX: ON, 50 slots, tt=1
- **Eval script:** `eval_all_datasets.py` (regex bug fixed during session — `\bstep\b` missed `step_600`, changed to `step\s+`)
- **Datasets evaluated:** copy_echo256, echo256, not256

---

## Results

| Dataset | Step 600 (golden) | Step 1050 (after 450 steps echo256 mix) | Delta |
|---|---|---|---|
| copy_echo256 | **100.0%** | **47.5%** | **-52.5%** (below chance!) |
| echo256 | 50.9% | 50.9% | 0.0% (no learning) |
| not256 | 50.0% | 50.0% | 0.0% (no learning) |

---

## Key Findings

### 1. Below-chance on task A = negative transfer, not just forgetting

Standard catastrophic forgetting would show accuracy dropping toward 50% (random chance for binary prediction). The model went to **47.5%** — actively anti-predicting. This means the echo256 gradient is pushing representations in a direction that is **worse than random** for copy_echo256. The model learned to predict the opposite of what copy_echo256 requires.

### 2. Zero learning on task B after 450 steps

450 steps with 90% echo256 produced exactly 0.0% improvement. This is not a learning rate issue or a sample efficiency issue — the model fundamentally cannot learn echo256. This points to an architectural limitation, not a curriculum problem.

### 3. 10% replay is catastrophically insufficient

Multi-AI consensus: 10% replay ratio is far below the minimum required for catastrophic forgetting mitigation. CLEAR (Rolnick et al., NeurIPS 2019) recommends 30-50% coreset replay. However, even perfect replay would not help if the model cannot learn task B at all.

### 4. AGC at 1% passthrough is a gradient bottleneck

AGC was clamping to ~1% gradient passthrough during the transition. This means 99% of the learning signal was being suppressed. While AGC has been shown unnecessary for single-task training (TOT-H007/PF-001), its interaction with curriculum transitions is unknown.

---

## Multi-AI Consultation

Three frontier AI models were consulted to analyze the catastrophic forgetting event. Each was given identical context: the eval results, model architecture summary, training setup, and the 97% spike observation (accuracy spikes occur only inside repeat blocks where all neighbors have the same value).

### GPT Pro — Deepest Analysis

**Key insight: Offset selectivity hypothesis (TOT-H020)**

GPT Pro identified the root cause as architectural, not curricular. The ring attention mechanism has no learnable per-offset signal — it weights neighbors by content similarity but cannot learn positional relationships like "copy from position t-1" vs "copy from position t-4".

This explains the entire pattern:
- **copy_echo256 works** because every position in the attention window has the same value (128x byte repeat). Offset selectivity is irrelevant.
- **echo256 fails** because the correct answer is at a specific offset (t-16 for block repeat). Without position-dependent attention, the model cannot select that offset.
- **97% spikes** occur only inside repeat blocks where all neighbors have the same value — confirming the model succeeds exactly when offset doesn't matter.

**Recommendations:**
1. Test echo256 learnability with LCX OFF (isolate brain)
2. Add learnable `position_bias[2*attention_radius+1]` to ring attention
3. Parametric curriculum: echo(k) with k=1,2,4,8,16 offset distance

**Strengths:** Identified the deepest architectural root cause. Correctly prioritized isolation experiments over curriculum fixes.

### Grok — Strongest on Replay/Curriculum

**Key insights:**
- Cited CLEAR framework (NeurIPS 2019) for replay ratios: 30-50% minimum
- Flagged AGC 1% passthrough as a major gradient bottleneck
- Recommended measuring cosine similarity between task A and task B gradients (gradient conflict metric)
- Suggested LCX cognitive replay: use LCX memory of task A as a replay buffer

**Strengths:** Best understanding of continual learning literature. Practical gradient conflict diagnostics.

**Weaknesses:** LCX cognitive replay is creative but wrong for our architecture — LCX read values are detached (no gradient), so replaying through LCX cannot preserve learned representations. The suggestion reveals a misunderstanding of our LCX detach architecture.

### Kimi k2 — Strongest on Distillation

**Key insights (round 1):**
- Recommended knowledge distillation from golden checkpoint: `L = L_task + alpha * KL(p_student || p_teacher)`
- Progressive mixing schedule: start 80:20 old:new, end 20:80 over 500 steps
- EWC-style parameter importance weighting for critical weights
- Noted LR=3e-4 is too high for curriculum transition (should be 1e-5 to 3e-5)

**Additional insights (round 2, 2026-02-20):**
- Replay weight 40%+ minimum (aligned with GPT/Grok consensus)
- LwF (Learning without Forgetting) with CPU-hosted teacher model + joint loss
- Layer-specific learning rates — **unique suggestion**, not raised by GPT or Grok
- Synthetic data = infinite replay: reframes forgetting from a storage problem into a generation problem (good framing, already how traindat works)

**Strengths:** Most practical implementation details for distillation. Correct LR diagnosis. Layer-specific LR is a genuinely novel suggestion for future investigation.

**Weaknesses:** Focused on curriculum-level fixes without questioning whether the target task is learnable at all. All suggestions (LwF, EWC, replay ratios) targeted the wrong root cause — probes later showed the failure was a 3-factor optimization stack (LR too low, LCX noise, architecture overhead), not classical catastrophic forgetting.

### Common Ground (all three agreed)

1. **50:50 replay ratio** (not 10%) — minimum viable retention
2. **Lower LR for transition** — 1e-5 to 3e-5, not 3e-4
3. **Distillation from golden checkpoint** — soft-label teacher forcing
4. **Test echo256 learnability in isolation first** — before debugging curriculum

### Unique Contributions

| AI | Unique insight | Value | Post-probe status |
|---|---|---|---|
| GPT Pro | Offset selectivity as architectural root cause | **Critical** — led to key probes | **Disproven** (E4) — architecture CAN learn echo256 |
| Grok | Gradient conflict cosine metric | High — cheap diagnostic to add | Untested — still valid for future curriculum work |
| Kimi | Progressive mixing schedule (80:20 → 20:80) | Medium — practical but assumes task is learnable | **Superseded** — root cause was optimization, not curriculum |
| Kimi (r2) | Layer-specific learning rates | Medium — novel, untested | **Open** — worth testing if layers converge at different speeds |
| Kimi (r2) | Synthetic data = infinite replay (reframing) | Low — already how traindat works | **Absorbed** — good framing, no action needed |

---

## GPT Pro's Critical Insight: Offset Selectivity (TOT-H020)

This deserves special attention because it reframes the entire problem.

**Current ring attention mechanism:**
```
For each position t:
  neighbors = [t-radius, ..., t-1, t, t+1, ..., t+radius]
  scores = dot(query[t], key[neighbors])  # content-based only
  attended = softmax(scores) @ value[neighbors]
```

**What's missing:**
```
position_bias = learnable_parameter[2*radius+1]  # e.g., [13] for radius=6
scores = dot(query[t], key[neighbors]) + position_bias  # content + position
```

Without `position_bias`, the model can learn "attend to neighbors that look similar" but NOT "attend to the neighbor 1 step behind me." For copy_echo256, all neighbors look the same, so content-based attention works. For echo256, the correct neighbor is at a specific offset, requiring position-based attention.

**Evidence chain:**
1. copy_echo256 (no offset needed) = 100%
2. echo256 (offset needed) = 50%
3. 97% spikes = only inside repeat blocks where offset is irrelevant
4. not256 (offset needed: t-1 then negate) = 50%

This is strong circumstantial evidence (E1) for the hypothesis.

---

## Experiment Plan

Ranked by information value. Each experiment gates the next.

| # | Experiment | What it tests | If passes | If fails |
|---|---|---|---|---|
| **Exp 1** | echo256 from scratch, LCX OFF, AGC OFF | Brain learnability | Proceed to Exp 3 (brain can learn, curriculum is the issue) | Proceed to Exp 2 (brain cannot learn, need position bias) |
| **Exp 2** | Add position_bias to ring attention | Offset selectivity (TOT-H020) | Confirms TOT-H020, retrain with position bias | Root cause is elsewhere (deeper investigation needed) |
| **Exp 3** | 50:50 replay + reset optimizer from golden | Replay ratio + stale moments | Curriculum issue solved | Proceed to Exp 4 |
| **Exp 4** | Distillation from golden teacher | Knowledge preservation | Multi-mechanism solution found | Proceed to Exp 5 |
| **Exp 5** | PCGrad/GEM for gradient conflict | Gradient interference | Full anti-forgetting stack identified | Fundamental architecture change needed |

---

## Text Prediction Baseline (fineweb_edu)

As a difficulty calibration, a fresh 203M param model was trained on `fineweb_edu.traindat` (100MB FineWeb-Edu text):

| Metric | Value |
|---|---|
| Steps | 89 |
| Samples seen | 890 (~55KB) |
| Loss | 2.1 → 0.97 (gradients flow) |
| bit_acc | **0.0%** throughout |

Text prediction is final-boss difficulty. The model needs to master synthetic byte-level tasks first. This establishes a baseline: any future text accuracy > 0% will be a milestone.

See [#104](https://github.com/VRAXION/VRAXION/issues/104).

---

## Code Inspection: Position Encoding Analysis (2026-02-19)

A thorough code inspection of `swarm_model.py` confirms TOT-H020 (offset selectivity) as proven architectural gap. The model has **zero** mechanisms for position-dependent behavior.

### FINDING 1: ZERO explicit position encoding

Variable `t` (timestep) is **NEVER** injected into the model's computation. The only use of `t` is dormancy checking:

- `swarm_model.py:1307`: `tick_active = (t % self.tick_periods) == 0`

No sinusoidal position embeddings. No learned position embeddings. No timestep tokens.

### FINDING 2: Phase embedding is per-BEING, not per-POSITION

- `swarm_model.py:483`: `phase = being_id * PHI`

Fixed identity signal differentiating beings — same value at every timestep. Provides **zero positional information**.

### FINDING 3: Phi-EMA has NO learned gating

- `swarm_model.py:1414`: `state_update = 0.618 * self.state_norm(hidden_states) + 0.382 * combined`

Fixed 0.618/0.382 mixing ratio (unlike LSTM/GRU with learned forget gates). Signal decay:

| Steps back | Signal remaining |
|---|---|
| t-1 | 23.6% |
| t-4 | **5.6%** |
| t-10 | **0.3%** |

Formula: `0.618^n * 0.382`. Signal from t-4 (echo256 BLOCK=4 target) is at 5.6% — buried in noise.

### FINDING 4: Ring attention gives only 2.7% weight to echo target

- `swarm_model.py:1049`: `logits = -(delta**2) / temperature` (Gaussian kernel, temperature=8.0, radius=6)

Normalized attention weights (fixed Gaussian, **NOT learnable**):

| Offset | Weight |
|---|---|
| 0 (self) | 20.0% |
| -1 | 17.6% |
| -2 | 12.1% |
| -3 | 6.5% |
| **-4 (echo target)** | **2.7%** |
| -5 | 0.9% |
| -6 | 0.2% |

The model **CANNOT** shift the peak from offset 0 to offset -4. 97.3% of the ring read is irrelevant data.

### FINDING 5: Explains copy_echo vs echo asymmetry

- **copy_echo256** (BLOCK=128, seq_len=62): Entire sequence within one block. ALL ring positions have same content. Attention weights irrelevant → **100%**
- **echo256** (BLOCK=4): Answer at offset -4 gets only 2.7% of ring read. 97.3% is irrelevant data → **50% (random)**

### FINDING 6: Chicken-and-egg with pointer jumps

Pointer CAN jump (`jump_gate` at line 1530), but to know **WHEN** to jump back, model needs position info — which doesn't exist.

### Comparison Table

| Signal | Standard RNN | LSTM/GRU | VRAXION |
|---|---|---|---|
| Explicit position embed | optional | optional | **ABSENT** |
| Learned forget gate | no | **yes** (sigmoid) | **ABSENT** (fixed 0.618) |
| Learnable attention offset | n/a | n/a | **ABSENT** (fixed Gaussian) |

### Conclusion

echo256 at BLOCK=4 is **architecturally unlearnable**. The model has no way to distinguish "output the byte from 4 steps ago" from "output the byte from 1 step ago."

**This reframes the catastrophic forgetting event:** echo256 was never learnable in the first place. Training on an impossible task simply corrupted the copy_echo256 weights with harmful gradients. The below-chance accuracy (47.5%) is gradient damage from an impossible optimization target, not classical catastrophic forgetting.

**TOT-H020 status upgraded to Confirmed (E4).** See [#102 comment](https://github.com/VRAXION/VRAXION/issues/102#issuecomment-3928950655).

### Updated Next Steps (after code inspection — now SUPERSEDED)

1. ~~Exp 1: echo256 from scratch, LCX OFF~~ — **MOOT** (code inspection proves unlearnability without position encoding)
2. ~~**Exp 2: Add `position_bias[2*attention_radius+1]` to ring attention**~~ — **MOOT** (TOT-H020 disproven, PE not needed)
3. Exp 3-5 (replay, distillation, PCGrad) — valid for FUTURE curriculum transitions after position encoding added

---

## Position Encoding Probe: UNEXPECTED Result (2026-02-19 late)

**MAJOR REVISION: TOT-H020 is DISPROVEN.** The phi-EMA + C19 processing layers CAN learn echo256 without position encoding.

### Probe Setup

- **Script:** `tools/_scratch/probe_pos_encoding.py`
- **Model:** MiniPhiRNN, 52,744 params, D=128, depth=4, phi-EMA + C19 processing layers (3 residual blocks)
- **Task:** echo256 BLOCK=4 (4-byte block repeated), seq_len=32
- **Theoretical ceiling:** 95.3% bit_acc (positions 0-2 unpredictable = 50%, positions 3-31 predictable = 100%)
- **Config:** LCX OFF, AGC OFF, ring memory OFF, CPU, 500 steps, 2 seeds

### Results

| Config | Position Encoding | Seed 42 | Seed 137 | Mean Tail | Gap |
|--------|------------------|---------|----------|-----------|-----|
| no_pe | OFF | 92.70% | 92.77% | 92.74% | 0.07% |
| sin_pe | Sinusoidal | 92.55% | 92.65% | 92.60% | 0.10% |

**Delta: -0.13% (PE makes NO difference)**

Both configs learned echo256 to ~92.7% in 500 steps — approaching the 95.3% theoretical ceiling.

### Analysis Revision

The code inspection findings from earlier on this page (FINDING 1-6) are all **correct as facts**:
- Zero explicit position encoding (TRUE)
- Fixed phi-EMA ratio 0.618/0.382 with no learned gating (TRUE)
- Fixed Gaussian ring attention giving 2.7% weight at offset -4 (TRUE)

But the **conclusion** ("echo256 is architecturally unlearnable") was **WRONG**. The 3 residual C19 processing layers provide enough nonlinear capacity to implicitly learn position-within-block from the recurrence dynamics alone. The phi-EMA decay pattern, when combined with C19's periodic activation function across 3 layers + residual connections, creates enough signal for the model to distinguish temporal positions.

The "fixed 0.618/0.382 ratio = architecturally unlearnable" analysis was a reductionist error — it analyzed the EMA in isolation without accounting for the processing layers' ability to compensate.

### Mini Probe vs Real Training — Root Cause Shifts

| Dimension | Mini Probe (SUCCESS) | Real Training (FAILURE) |
|-----------|---------------------|------------------------|
| Params | 52K | 203M |
| LR | 1e-3 | 1e-4 |
| AGC | OFF | ON (1% passthrough) |
| Ring memory | OFF | ON (Gaussian blurred reads) |
| LCX | OFF | ON (50 slots, routing noise) |
| bit_acc | **92.7%** | **50.9%** |

**The architecture IS capable.** Something in the training setup prevents learning.

### New Suspects (Optimization, Not Architecture)

1. **LR 10x too low** — mini probe used 1e-3, real training used 1e-4. The positional signal may need higher LR to extract from recurrence.
2. **AGC crushing gradients** — 1% passthrough may kill the learning signal before it reaches the phi-EMA layers.
3. **Ring memory noise** — fixed Gaussian-weighted blurred reads inject irrelevant neighbor data, diluting the positional recurrence signal.
4. **LCX routing noise** — random LCX reads from untrained memory slots interfere with learning before convergence.

### Revised Next Steps (2026-02-19 late)

Previous experiment plan (Exp 1-5 from multi-AI consultation) is **SUPERSEDED**. New plan: **ablation to find which component kills echo256 learning**.

| Step | Config | Result | What It Tests |
|------|--------|--------|---------------|
| A | phi-EMA only (MiniPhiRNN) | **92.7%** (done) | Baseline — architecture works |
| B | + ring memory | ??? | Does ring noise kill learning? |
| C | + ring + LCX | ??? | Does LCX routing noise compound the problem? |
| D | SwarmByteRingModel D=128, LCX OFF | ??? | Does the full model architecture still work? |
| E | same as D but LR=1e-4 | ??? | Is LR the sole culprit? |

Each step adds ONE variable. The first step that drops below 80% bit_acc identifies the killer component.

**Position encoding is NOT needed.** The fix is in optimization/training setup, not architecture.

---

## LR Ablation Probe (2026-02-19 late)

**Script:** `tools/_scratch/probe_lr_ablation.py`
**Model:** MiniPhiRNN (52,744 params, D=128, depth=4, phi-EMA + C19) — same model as position encoding probe
**Task:** echo256 BLOCK=4, seq_len=32, CPU, 500 steps, 2 seeds each

### Results

| Config | LR | Seed 42 | Seed 137 | Mean Tail | Gap |
|--------|-----|---------|----------|-----------|-----|
| lr_1e3 | 1e-3 | 92.70% | 92.77% | 92.74% | 0.07% |
| lr_1e4 | 1e-4 | 73.00% | 72.66% | 72.83% | 0.34% |

**Delta: -19.91% (LR=1e-4 is 19.9% worse at 500 steps)**

### Key Finding

**LR=1e-4 is a contributing factor but NOT the killer.** The model IS learning at LR=1e-4 — it reached 72.8% and was still climbing (not plateaued). Given more steps (2000-5000) it would likely approach the ~90% ceiling.

But the real SwarmByteRingModel training only reached 50.9% after 450 steps. That leaves a **~22% gap** between the mini model at LR=1e-4 (72.8%) and real training (50.9%). Something else is compounding on top of the slower LR.

### Gap Analysis

| Model | LR | bit_acc | Notes |
|-------|-----|---------|-------|
| MiniPhiRNN | 1e-3 | 92.7% | Baseline — architecture works, fast LR |
| MiniPhiRNN | 1e-4 | 72.8% | LR penalty: -19.9%, still climbing |
| SwarmByteRingModel | 1e-4 | 50.9% | Real training — additional -21.9% gap |

The -19.9% from LR and the additional -21.9% from "everything else" are roughly equal contributors. The remaining gap must come from one or more of: ring memory noise, LCX routing noise, AGC gradient crushing, or scale effects.

### Updated Suspect Ranking

1. **LR=1e-4:** CONTRIBUTING (-19.9% at 500 steps, but still learning — not fatal)
2. **Ring memory:** UNTESTED (Gaussian reads inject blurred noise into hidden states)
3. **LCX:** UNTESTED (routing noise before convergence adds irrelevant slot content)
4. **AGC:** UNTESTED (1% gradient passthrough confirmed — 99% of learning signal suppressed)
5. **Scale (203M vs 52K):** UNTESTED (larger model may need more steps to show learning)

### Next Experiment

SwarmByteRingModel at D=128, echo256, LCX OFF, LR=1e-3 — tests the full architecture (ring + beings + pointers) at the known-good LR to isolate whether ring memory is interfering.

See [#102 comment](https://github.com/VRAXION/VRAXION/issues/102#issuecomment-3929158036).

---

## Probe #3: Real SwarmByteRingModel Ablation

**Date:** 2026-02-19 | **Script:** `tools/_scratch/probe_real_model.py`

Tests the full SwarmByteRingModel (ring, beings, pointers, Gaussian attention) at D=128 vs MiniPhiRNN control. All at LR=1e-3, echo256 BLOCK=4, seq_len=32, 500 steps, 2 seeds.

| Config | Params | Tail Acc | vs Control | Verdict |
|--------|--------|----------|------------|---------|
| **mini** (phi-EMA + C19) | 52K | **92.7%** | — | Control |
| **real** (no LCX) | 55K | **86.4%** | -6.4% | CLEARED |
| **real_lcx** (LCX ON, tt=1) | 77K | **73.6%** | -19.2% | Interference |

**Finding:** Architecture CLEARED. The full model learns echo256 at 86.4%. LCX adds -12.8% noise from random init.

### Cumulative Root Cause Stack

| Factor | Impact | Source |
|--------|--------|--------|
| LR=1e-4 (too low) | -19.9% | Probe #2 |
| LCX noise from random init | -12.8% | Probe #3 |
| Architecture overhead | -6.4% | Probe #3 |
| **Total explained** | **~39%** | Combined |

---

## Probe #4: Weight Decay Ablation

**Date:** 2026-02-19 | **Script:** `tools/_scratch/probe_weight_decay.py`

Tests Adam(WD=0) vs AdamW(WD=0.01/0.001/0.1) on MiniPhiRNN echo256.

| Config | WD | Tail Acc | Delta |
|--------|-----|----------|-------|
| adam_nowd | 0 | 92.74% | — |
| adamw_0.01 | 0.01 | 92.80% | +0.06% |
| adamw_0.001 | 0.001 | 92.58% | -0.16% |
| adamw_0.1 | 0.1 | 92.86% | +0.12% |

**VERDICT: WD CLEARED.** Spread 0.28% = noise. Weight decay is irrelevant for echo256.

---

## Files

- Eval script: `tools/eval_all_datasets.py` (regex bug fixed: `\bstep\b` → `step\s+`)
- Training config: `logs/swarm/controls.json`
- Data manifest: `logs/swarm/manifest.json`
- Golden checkpoint: step 600 save
- Wiki: [[Theory-of-Thought]] (TOT-H020, TOT-H021)

---

## Related

- [#101](https://github.com/VRAXION/VRAXION/issues/101) — Catastrophic forgetting bug report
- [#102](https://github.com/VRAXION/VRAXION/issues/102) — TOT-H020: Offset selectivity hypothesis
- [#103](https://github.com/VRAXION/VRAXION/issues/103) — TOT-H021: Anti-forgetting mechanisms
- [#104](https://github.com/VRAXION/VRAXION/issues/104) — Text prediction baseline
- [#94](https://github.com/VRAXION/VRAXION/issues/94) — Curriculum research
- [Timeline & Archive](Timeline-Archive) — Previous LCX bootstrap probe establishing the binary-bits + copy_echo256 harness
- [[Theory-of-Thought]] — TOT-H019 (task curriculum), TOT-H020 (offset selectivity), TOT-H021 (anti-forgetting)
