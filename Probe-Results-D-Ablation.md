# Probe Results: D (Embedding Dimension) Ablation

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-20
**Status:** COMPLETE — **D_CLEARED** (spread 0.3%, keep D=6180 golden ratio)
**Scripts:** `tools/_scratch/probe_d_ablation.py` (v1, underpowered), `tools/_scratch/probe_d_stressed.py` (v2, stressed bottleneck)

## Summary

D (embedding_dim) controls the model's hidden state width and, critically, the LCX bottleneck width (D/10). Tested D={2048, 4096, 6180, 8192} in a two-phase design that stresses the bottleneck with high num_bits.

**Key findings:**
1. 8-bit I/O cannot differentiate D values (all flat at ~53%)
2. 200-bit I/O reveals the bottleneck: D=2048 (ratio 1.0:1) is choked at 50.4%
3. D=4096 and D=6180 reach similar tails (~50.6%) but via **different trajectories**
4. D=6180 learns faster mid-game but plateaus; D=4096 learns slower but accelerates late
5. Larger D may need higher LR to compensate for gradient dilution across more params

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

#### D=4096 (BN ratio 2.0:1) -- LATE ACCELERATOR
```
Phase 1 (num_bits=8):  smooth_acc=0.5182 at step 199
Phase 2 (num_bits=200): slow start, accelerating late

Step   Smooth Acc  Phase
  199    51.82%     P1
  200    50.18%     P2  (expansion shock)
  300    50.12%     P2
  500    50.26%     P2
  700    50.39%     P2
  850    50.62%     P2
  999    50.79%     P2

Phase 2 tail (800-999): 50.63%
```
VRAM: 1.15 GB. Time: 29.7 min. **+0.24% over D=2048.** Still accelerating at step 999.

#### D=6180 (BN ratio 3.1:1) -- EARLY LEADER, LATE PLATEAU
```
Phase 1 (num_bits=8):  smooth_acc=0.5180 at step 199
Phase 2 (num_bits=200): fast mid-game, plateaus late

Step   Smooth Acc  Phase
  199    51.80%     P1
  200    50.65%     P2  (expansion shock)
  300    50.15%     P2
  500    50.33%     P2
  700    50.43%     P2
  850    50.62%     P2
  999    50.62%     P2

Phase 2 tail (800-999): 50.60%
```
VRAM: 2.04 GB. Time: 29.8 min. **+0.21% over D=2048.**

#### D=8192 (BN ratio 4.1:1) -- LATE ACCELERATOR
```
Phase 1 (num_bits=8):  smooth_acc=0.5161 at step 199
Phase 2 (num_bits=200): slow start, accelerating late (like D=4096)

Step   Smooth Acc  Phase
  199    51.61%     P1
  200    49.85%     P2  (expansion shock)
  300    50.14%     P2
  500    50.31%     P2
  700    50.44%     P2
  850    50.60%     P2
  999    50.81%     P2

Phase 2 tail (800-999): 50.67%
```
VRAM: 3.07 GB. Time: 30.6 min. **+0.28% over D=2048.** Still accelerating at step 999.

### Trajectory Analysis

Tail numbers are nearly flat across D≥4096 (spread 0.07%). But the **learning curves tell a different story:**

| Step | D=2048 | D=4096 | D=6180 | D=8192 | Leader |
|------|--------|--------|--------|--------|--------|
| 350 | 50.13% | 50.19% | 50.19% | 50.13% | tie |
| 450 | 50.17% | 50.23% | **50.30%** | 50.26% | D=6180 |
| 550 | 50.27% | 50.31% | **50.44%** | 50.41% | D=6180 |
| 700 | 50.33% | 50.39% | **50.43%** | 50.44% | D=8192 |
| 850 | 50.41% | 50.62% | 50.62% | 50.60% | tie |
| 999 | 50.45% | **50.79%** | 50.62% | 50.81% | D=8192 |

**Late-game velocity (step 700 → 999):**
- D=2048: +0.12% (crawling)
- D=6180: +0.19% (decelerating)
- D=8192: **+0.37%** (accelerating)
- D=4096: **+0.40%** (accelerating)

**Two behavioral groups emerge:**
1. **Plateauers:** D=2048 (choked), D=6180 (mid-game leader, decelerates)
2. **Late accelerators:** D=4096, D=8192 (slow start, still climbing at step 999)

**Interpretation:** D=6180 has 52M params vs D=4096's 24M. At the same LR (1e-4) and batch size (16), the gradient gets diluted across 2x more weights. D=6180's wider bottleneck gives it a faster start (more capacity available immediately), but D=4096's stronger per-parameter gradient signal lets it learn more efficiently in the long run. D=8192 (91M params) follows the late-accelerator pattern because its 4.1:1 bottleneck ratio provides enough bandwidth to compensate for maximum gradient dilution.

**Implication:** D=6180 may need a higher LR to compensate for gradient dilution. The bottleneck ratio (3.1:1 vs 2.0:1) is NOT the limiting factor once ratio > ~2:1. The optimization dynamics (gradient per param) become the bottleneck instead.

### Statistical Significance

At 200 bits, batch=16, 16 echo positions: **51,200 bit predictions per step.**
Tail average over 200 steps: **10.2M predictions.** Standard error: **0.016%.**

| Comparison | Gap | Standard errors | Significant? |
|---|---|---|---|
| D=2048 vs 50% | +0.39% | 24σ | Yes |
| D=4096 vs 50% | +0.63% | 39σ | Yes |
| D=6180 vs 50% | +0.60% | 37σ | Yes |
| D=8192 vs 50% | +0.67% | 42σ | Yes |
| D=4096 vs D=2048 | +0.24% | 15σ | Yes |
| D=6180 vs D=2048 | +0.21% | 13σ | Yes |
| D=8192 vs D=2048 | +0.28% | 17σ | Yes |
| D=8192 vs D=4096 | +0.04% | 2.5σ | No (noise) |
| D=4096 vs D=6180 | +0.03% | 2σ | No (noise) |
| D=8192 vs D=6180 | +0.07% | 4σ | Marginal |

All configs are statistically above random. D≥4096 significantly beats D=2048. D=4096, D=6180, D=8192 are statistically indistinguishable (spread 0.07%).

## Verdict

**D_CLEARED** — D does not matter once bottleneck ratio exceeds ~2:1.

| D | Tail | VRAM | Params | Verdict |
|---|---|---|---|---|
| 2048 | 50.39% | 0.5 GB | 6.3M | **CHOKED** (ratio 1.0:1) |
| 4096 | 50.63% | 1.1 GB | 23.7M | OK — late accelerator |
| 6180 | 50.60% | 2.0 GB | 52.6M | OK — mid-game leader |
| 8192 | 50.67% | 3.1 GB | 91.3M | OK — late accelerator |

**Decision: Keep D=6180 (golden ratio).** Reasons:
1. Performance is identical to D=4096 and D=8192 (within noise)
2. Golden ratio fractal alignment (Scale 4: φ × 10000 = 6180)
3. Future-proofed for num_bits=618 expansion (BN ratio 1.0:1 at D=6180)
4. Moderate VRAM (2.0 GB) — leaves room for higher tt and batch
5. If gradient dilution is an issue at scale, increase LR rather than shrink D

## Gemini Cross-Check

Gemini (2026-02-20) correctly predicted the v1 probe would flatline: "204-dim space is massive for 16 addresses -- orthogonality makes all D values equivalent." Prediction confirmed.

Gemini recommended pivoting to swarm cardinality testing -- this was rejected because beings=1 is architecturally locked and the bottleneck stress test (v2) was the right next step.

## Methodology Notes

- Two-phase design proposed by user: "take this already semi-trained network and expand num_bits to stress the bottleneck"
- Phase 1 duration (200 steps) chosen from D=2048 v1 data showing plateau at step ~200
- num_bits=200 chosen to create ratio 1.0:1 at D=2048 (maximum stress)
- `expand_model_bits()` copies matching weights from Phase 1 model, randomly initializes new projection rows
- All configs: same seeds, same LCX (2000 slots, hash), same depth=2, same LR=1e-4

---

## Related Probes

| Probe | Connection |
|---|---|
| [[BN Width Series\|Probe-Results-BN-Width]] | **Direct follow-up.** Isolates bottleneck width as the cause of D=2048's choke. Giving D=2048 a BN=409 pipe (matching D=4096's native pipe) recovered D=4096's accuracy at 1/3 the params. Proves the choke was pipe width, not brain size. |
| [[top-k sweep\|Probe-Results-top-k-sweep]] | Both probe LCX read path efficiency from different angles (retrieval count vs pipe width). |
| [[Depth Ablation\|Probe-Results-Depth-Ablation]] | Depth probe held D=2048 constant while varying depth. BN width probe held D=2048 constant while varying BN dim. Together they isolate depth vs width contributions. |
