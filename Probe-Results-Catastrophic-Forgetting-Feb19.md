# Probe Results: Catastrophic Forgetting during Curriculum Transition

**Date:** 2026-02-19
**Issues:** [#101](https://github.com/VRAXION/VRAXION/issues/101) (bug), [#102](https://github.com/VRAXION/VRAXION/issues/102) (TOT-H020), [#103](https://github.com/VRAXION/VRAXION/issues/103) (TOT-H021), [#104](https://github.com/VRAXION/VRAXION/issues/104) (text baseline)
**Status:** ACTIVE — root cause investigation in progress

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

### Kimi — Strongest on Distillation

**Key insights:**
- Recommended knowledge distillation from golden checkpoint: `L = L_task + alpha * KL(p_student || p_teacher)`
- Progressive mixing schedule: start 80:20 old:new, end 20:80 over 500 steps
- EWC-style parameter importance weighting for critical weights
- Noted LR=3e-4 is too high for curriculum transition (should be 1e-5 to 3e-5)

**Strengths:** Most practical implementation details for distillation. Correct LR diagnosis.

**Weaknesses:** Focused on curriculum-level fixes without questioning whether the target task is learnable at all. Assumed the architecture can learn echo256 if training is configured correctly.

### Common Ground (all three agreed)

1. **50:50 replay ratio** (not 10%) — minimum viable retention
2. **Lower LR for transition** — 1e-5 to 3e-5, not 3e-4
3. **Distillation from golden checkpoint** — soft-label teacher forcing
4. **Test echo256 learnability in isolation first** — before debugging curriculum

### Unique Contributions

| AI | Unique insight | Value |
|---|---|---|
| GPT Pro | Offset selectivity as architectural root cause | **Critical** — may explain all echo-family failures |
| Grok | Gradient conflict cosine metric | High — cheap diagnostic to add |
| Kimi | Progressive mixing schedule (80:20 → 20:80) | Medium — practical but assumes task is learnable |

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
- [[Probe-Results-lcx-bootstrap]] — Previous probe establishing binary bits + copy_echo256 harness
- [[Theory-of-Thought]] — TOT-H019 (task curriculum), TOT-H020 (offset selectivity), TOT-H021 (anti-forgetting)
