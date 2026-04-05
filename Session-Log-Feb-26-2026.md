# Session Log — Feb 26, 2026

> **Hidden raw archive page.** The canon chronology now lives on [Timeline & Archive](Timeline-Archive). This page remains only as a retained day log for the v4 precompute and hidden/slot split sprint.

## v4 Architecture Sprint: Precompute + Hidden/Slot Split

**Summary:** Analyzed Training Run #1 (echo, D=256, N=6, 650 steps, 45.5% peak accuracy). Identified 6 GPU bottlenecks in the forward loop. Implemented two major optimizations: precompute attention weights (40% speedup) and hidden_dim/slot_dim split (128x VRAM reduction on ring clones). All 82 tests pass. New config ready for first split-architecture training run.

---

## Training Run #1 Analysis

First sustained training of INSTNCT v4 on echo task (byte prediction, embed_mode=true).

| Metric | Value |
|---|---|
| Config | D=256, M=256, N=6, R=2, S=0.05 |
| Params | 528,134 |
| GPU | RTX 4070 Ti SUPER 16GB |
| Steps | 630 of 10,000 (stopped early — plateau visible) |
| Wall time | 29 minutes |
| Best loss | 2.108 |
| Best accuracy | **45.5%** at step 380 |
| Final accuracy | 38.5% at step 630 |

Key observations:
1. Rapid learning during warmup (0-200 steps): 0% → 30% accuracy
2. Peak at step 380 (45.5%), then oscillation — likely LR too high or batch_size=16 too noisy
3. Not VRAM-limited (574MB used). Bottleneck is sequential T×N Python loop
4. Random baseline = 0.39%, so 45.5% = 116x above chance

---

## Bottleneck Analysis

6 GPU bottlenecks identified in `instnct.py` forward loop:

| # | Bottleneck | Impact | Fix |
|---|---|---|---|
| 1 | Kernel weight recomputation inside T×N loop | ~40% wasted compute | **Precompute (done)** |
| 2 | Sequential Python loop (T×N iterations) | Cannot use GPU parallelism | Future: batched matmuls |
| 3 | Ring clone per write (T×N copies for backprop) | VRAM scaling with D | **Slot split (done)** |
| 4 | Per-expert Linear layers (N separate matmuls) | N×overhead | Future: batched experts |
| 5 | CPU-GPU sync on pointer updates | Latency per iteration | Future: pure-tensor pointers |
| 6 | Unbatched attention indexing | Suboptimal memory access | Future: gather optimization |

---

## Optimization 1: Precompute Attention Weights

Moved kernel weight computation (vshape/gaussian/uniform) from inside the T×N loop to before it. Weights only depend on `R_param`, not on pointer position or ring content.

- **Result:** 40% speedup on forward pass
- **Verification:** Bit-identical outputs across all 3 kernel modes
- **Tests:** 19 adversarial tests in `test_precompute.py`
- **Gradient:** Preserved through `R_param` → sigmoid → kernel → normalize chain

---

## Optimization 2: Hidden/Slot Split

Split `embed_dim` into two independent dimensions:

```
hidden_dim = 4096   (expert brain width — capacity)
slot_dim   = 32     (ring cell width — VRAM)
```

New projections:
- `write_proj[i]: Linear(hidden_dim → slot_dim)` — compress before ring write
- `read_proj[i]: Linear(slot_dim → hidden_dim)` — decompress after ring read

| Config | Params | Ring VRAM |
|---|---|---|
| Old: D=768 | 1.57M | ~12.5 GB |
| New: hidden=4096, slot=32 | ~2.6M | ~0.1 GB |

**128x VRAM reduction**, 1.7x more parameters, backward compatible via `embed_dim` alias.

---

## Validated Config for Next Run

| Param | Value | Status |
|---|---|---|
| hidden_dim | 4096 | NEW — expert brain width |
| slot_dim | 32 | NEW — ring cell width |
| N (experts) | 2 | LOCKED — nearly same loss as N=6, 3x faster |
| M (ring slots) | 256 | LOCKED — covers seq_len≤128 |
| R (attn radius) | 2 | LOCKED — narrow beats wide |
| S (context scale) | 0.05 | WATCH — tuned at D=256, may need bump at hidden=4096 |
| batch_size | 32 | SET — up from 16 for better gradient estimates |
| seq_len | 128 | SET |
| lr | 1e-3 | SET |
| warmup | 200 | SET |
| steps | 10,000 | SET |

---

## Dashboard Enhancement

Added inline field descriptions to the DearPyGui dashboard config panel. Each setting now shows a dim-gray "what it is + tip" line below the widget, covering all 23 configurable fields across MODEL, DATA, and TRAINING sections.

---

## Actions Taken

1. Precompute attention weights — `instnct.py` forward loop refactored
2. Hidden/slot split — `instnct.py` __init__ + forward, `vraxion_config.yaml`, `test_precompute.py`, `test_model.py`
3. Dashboard field descriptions — `dashboard.py`
4. Training Run #1 data harvested to GitHub Issue #107
5. Architecture changes documented in GitHub Issue #108

---

## GitHub Issues Created

- **#107** — [DATA] v4 Training Run #1: Echo Baseline (D=256, N=6, 650/10000 steps)
- **#108** — [ARCH] v4 Precompute Optimization + Hidden/Slot Split

---

## Open Questions

- Will S=0.05 work with hidden_dim=4096? (tuned at D=256, may need 0.10-0.15)
- Is slot_dim=32 enough compression, or will slot_dim=64 be needed?
- Will the wider hidden state (4096 vs 256) actually improve echo accuracy beyond 45.5%?
- Does the write_proj compression introduce information bottleneck that hurts learning?

---

**Version:** v4 (pre-split: 528K params, post-split: ~2.6M params)
**GPU:** RTX 4070 Ti SUPER 16GB
**Tests:** 82/82 passing
**Wiki:** [[Wiki-Graph]] | [[Research-Intake---v4-Parameter-Sweeps-2026-02-24]]
