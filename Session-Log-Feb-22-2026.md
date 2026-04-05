# Session Log — Feb 22, 2026

> **Hidden raw archive page.** The canon chronology now lives on [Timeline & Archive](Timeline-Archive). This page remains only as a retained day log for the plateau probe campaign and related hypotheses.

## Plateau Investigation & Probe Session

**Summary:** GPU training plateaued at ~79% eval bit_acc (step 2210). Ran extensive eval probes to understand why D=2000 longrun (NO LCX) reached 84.4% while both GPU (D=6180) and CPU Beta (D=618) plateau at ~79%.

---

## Probe Results

| Probe | Config | Result | Verdict |
|---|---|---|---|
| Radius sweep | r={4,6,8,12,16,24,32} on CPU Beta | 78.9%-79.4% (0.5% spread) | NOT the bottleneck |
| seq_len sweep | s={128,192,256,384} on CPU Beta | 79.1%->76.7% (longer=worse) | NOT the bottleneck |
| LCX toggle | ON vs OFF on CPU Beta | 79.1% vs 57.5% | CRITICAL (bit2: 97%->5%) |
| Combo (r=16, s=256) | CPU Beta with wider config | 78.8% LCX ON, 53.2% OFF | No improvement |
| tt=2 probe | 500 steps from CPU Beta | Plateau at 75.3% | WORSE than tt=1 (79.1%) |
| beings=2 probe | 500 steps, Being 1 random | Step 25: 74.7% (-4.4% vs beings=1) | Early negative, still running |

---

## Key Insights

### 1. Eval-time probes answered the WRONG question
Changing radius/seq_len at inference on a model trained with different values doesn't test the training-time effect. The model learned internal representations calibrated to its training hyperparameters. Eval-time sweeps only test generalization to different inference configs, not whether different training configs would have produced a better model.

### 2. LCX delegation discovered
The model delegated bit2 (character class byte) ENTIRELY to LCX memory. Turning LCX off at eval time drops bit2 accuracy from 97% to 5%. This proves deep co-adaptation between brain and memory — the brain has learned to RELY on LCX for specific information rather than redundantly encoding it. This is a feature, not a bug: it demonstrates genuine division of labor between brain weights and external memory.

### 3. D=2000 superiority remains unexplained
The D=2000 longrun (NO LCX) reached 84.4% eval bit_acc, while both GPU (D=6180, with LCX) and CPU Beta (D=618, with LCX) plateau at ~79%. Possible explanations:
- Model capacity (D) matters more than LCX at current training scale
- D=6180 has too many parameters for the current data/step budget (underfitting the optimizer, not the data)
- LCX noise at early training stages may slow convergence even after zoom gate fix
- The D=2000 run had different hyperparameters (no LCX overhead, possibly different LR dynamics)

### 4. tt=2 hurts from trained checkpoint
Consistent with prior findings (TOT-H001, mini-model proof): adding think ticks to a model trained at tt=1 degrades performance. The model's internal representations are calibrated for single-pass LCX interaction. Multi-pass reading amplifies any noise in LCX content.

### 5. beings=2 early negative
Adding a second being with random initialization to a trained single-being model causes immediate accuracy drop (-4.4% at step 25). The random being interferes with the trained being's learned representations. Still running — may recover as Being 1 learns to compensate.

---

## Actions Taken

1. **GPU process killed** — training stopped at step 2210 for analysis
2. **Checkpoints cleaned:** 32 GB -> 3 GB (kept best GPU, CPU Beta, CPU Alpha, goldilocks_v4)
3. **Sleep cycle snapshots cleaned** during checkpoint cleanup. 6 cycles ran successfully before GPU pause.
4. **beings=2 CPU probe** still running at session end

---

## Open Questions

- Why does D=2000 (no LCX) outperform D=6180 (with LCX)?
- Is the 79% plateau a property of the data (fineweb_edu) or the architecture?
- Would training from scratch at D=2000 WITH LCX exceed 84.4%?
- Does the LCX delegation pattern (bit2 -> memory) generalize to other bits as training continues?

---

## Connection to Prior Work

- **TOT-H001** (recursive verification loops): tt=2 probe confirms think ticks are a learned computation mode, not an inference-time boost
- **TOT-H012/PF-006** (two-phase learning): LCX delegation proves Phase B (content integration) is working — the model uses LCX content for specific bits
- **TOT-H022** (double-buffer): Sleep cycle snapshots cleaned during checkpoint cleanup; mechanism validated across 6 cycles before pause
- **TOT-H023** (zoom gate fix): Zoom gate fix enabled stable Beta training up to step 2210; plateau is not a stability issue but a capacity/optimization question

---

**Version:** v3.4.000
**GPU:** RTX 4070 Ti SUPER
**Wiki:** [[Wiki-Graph]] | [[Theory-of-Thought]] | [[Proven-Findings]]
