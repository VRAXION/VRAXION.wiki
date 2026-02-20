# Probe Results: D (Embedding Dimension) Ablation

**Date:** 2026-02-20
**Status:** IN PROGRESS (D=6180 running, D=8192 pending)
**Scripts:** `tools/_scratch/probe_d_ablation.py` (v1, underpowered), `tools/_scratch/probe_d_stressed.py` (v2, stressed bottleneck)

## Summary

D (embedding_dim) controls the model's hidden state width and, critically, the LCX bottleneck width (D/10). Tested D={2048, 4096, 6180, 8192} in a two-phase design that stresses the bottleneck with high num_bits.

**Key finding:** 8-bit I/O cannot differentiate D values (all flat at ~53%). Expanding to 200-bit I/O reveals the bottleneck: D=2048 (ratio 1.0:1) is completely choked, D=4096 (ratio 2.0:1) shows marginal improvement.

## Phase 1: Underpowered Sweep (v1, num_bits=8)

Tested D={2048, 4096, 6180, 8192} with echo task (block=16), 1000 steps, depth=2.

D=2048 completed at 53.6% tail accuracy -- matching D=6180's 53.2% from the depth probe. D=4096 was tracking identically when killed. **All D values equivalent at 8-bit I/O** -- the 204-dim bottleneck (D=2048) is absurdly large for 8-bit patterns.

Verdict: **D_FLAT** -- task too easy, can't differentiate D. Probe killed, redesigned.

## Phase 2: Stressed Bottleneck (v2, two-phase design)

### Design

User-proposed innovation: train at num_bits=8 first (learn routing), then expand to num_bits=200 (stress the bottleneck).

- **Phase 1:** 200 steps at num_bits=8 (warm up routing, plateau confirmed at ~step 200)
- **Phase 2:** 800 steps at num_bits=200 (stress test -- 200 bits through D/10 bottleneck)
- Expansion: copy old projection weights, randomly init new rows
- depth=2, block=16, LR=1e-4, batch=16, LCX=ON (2000 slots, hash, top_k=2)

### Bottleneck stress ratios

| D | BN dim (D/10) | Ratio (BN:bits) | Stress level |
|---|---|---|---|
| 2048 | 204 | 1.0:1 | FULL (choke point) |
| 4096 | 409 | 2.0:1 | OK |
| 6180 | 618 | 3.1:1 | ROOMY |
| 8192 | 819 | 4.1:1 | ROOMY |

### What D controls (confounds)

D is not a clean single variable. Increasing D simultaneously changes:
1. **Bottleneck width** (D/10) -- the LCX read pipe
2. **Total params** (~D², from weight matrices)
3. **LCX value richness** (each slot stores D floats)
4. **LCX key precision** (key_dim = D/10)
5. **Hidden state capacity** (brain width)

This probe tests the combined effect, not bottleneck width in isolation.

| D | Params (P2) | LCX total memory | BN ratio |
|---|---|---|---|
| 2048 | 6.3M | 4.1M floats (16 MB) | 1.0:1 |
| 4096 | 23.7M | 8.2M floats (33 MB) | 2.0:1 |
| 6180 | 52.6M | 12.4M floats (49 MB) | 3.1:1 |
| 8192 | ~90M | 16.4M floats (65 MB) | 4.1:1 |

### Results

#### D=2048 (BN ratio 1.0:1) -- CHOKED
```
Phase 1 (num_bits=8):  smooth_acc=0.5258 at step 199
Phase 2 (num_bits=200): 800 steps, essentially zero learning

Step   Smooth Acc  Phase
  199    52.58%     P1
  200    49.77%     P2  (expansion shock)
  300    50.13%     P2
  500    50.24%     P2
  700    50.33%     P2
  999    50.45%     P2

Phase 2 tail (800-999): 50.39%
```
VRAM: 0.49 GB. Time: 29.9 min. **DEAD** -- 204 dims cannot carry 200 bits.

#### D=4096 (BN ratio 2.0:1) -- MARGINAL
```
Phase 1 (num_bits=8):  smooth_acc=0.5182 at step 199
Phase 2 (num_bits=200): slight upward trend, still near random

Step   Smooth Acc  Phase
  199    51.82%     P1
  200    50.18%     P2  (expansion shock)
  300    50.12%     P2
  500    50.26%     P2
  700    50.39%     P2
  999    50.79%     P2

Phase 2 tail (800-999): 50.63%
```
VRAM: 1.15 GB. Time: 29.7 min. **+0.24% over D=2048.** Still climbing at step 999 (not plateaued).

#### D=6180 (BN ratio 3.1:1) -- IN PROGRESS
```
Phase 1 (num_bits=8):  smooth_acc=0.5180 at step 199
Phase 2 (num_bits=200): running, step ~350

Step   Smooth Acc  Phase
  199    51.80%     P1
  200    50.65%     P2  (expansion shock)
  250    50.06%     P2
  350    50.19%     P2
```
VRAM: 2.01 GB. 52.6M params. Results pending.

#### D=8192 (BN ratio 4.1:1) -- PENDING

### Preliminary Analysis

Phase 1 (8-bit) converges to ~52% for all D values -- confirming the v1 finding that 8-bit I/O can't differentiate D.

Phase 2 (200-bit) shows a clear gradient:
- D=2048 (1.0:1): **flatline at 50.4%** -- pipe completely choked
- D=4096 (2.0:1): **50.6% and climbing** -- marginal headroom
- D=6180 (3.1:1): too early to tell
- D=8192 (4.1:1): pending

The gap between D=2048 and D=4096 is small (0.24%) but consistent -- D=4096 was above D=2048 at every checkpoint after step 400, and was still rising at step 999.

## Gemini Cross-Check

Gemini (2026-02-20) correctly predicted the v1 probe would flatline: "204-dim space is massive for 16 addresses -- orthogonality makes all D values equivalent." Prediction confirmed.

Gemini recommended pivoting to swarm cardinality testing -- this was rejected because beings=1 is architecturally locked and the bottleneck stress test (v2) was the right next step.

## Methodology Notes

- Two-phase design proposed by user: "take this already semi-trained network and expand num_bits to stress the bottleneck"
- Phase 1 duration (200 steps) chosen from D=2048 v1 data showing plateau at step ~200
- num_bits=200 chosen to create ratio 1.0:1 at D=2048 (maximum stress)
- `expand_model_bits()` copies matching weights from Phase 1 model, randomly initializes new projection rows
- All configs: same seeds, same LCX (2000 slots, hash), same depth=2, same LR=1e-4
