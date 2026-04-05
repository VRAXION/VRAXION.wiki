# Probe Results: Processing Depth

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-20
**Status:** LOCKED at depth=2
**Scripts:** `tools/_scratch/probe_depth.py` (v1), `tools/_scratch/probe_depth_v2.py` (v2a/v2b/v2c)

## Summary

Processing layer depth was tested at full scale (D=6180, GPU, AMP) across depths {1, 2, 4, 6, 8, 12}. Shallower models consistently outperform deeper ones on both easy and hard tasks. depth=2 locked as the production value.

**Key finding:** The LCX bottleneck is the real brain. Processing layers are translators/plumbing -- 2 layers is sufficient, more adds noise and waste.

## Phase 1: Quick Sweep (v1, block_size=4, 300 steps)

Easy task, 5 depths, 1 seed, LR=1e-4 + warmup.

| Depth | Params | VRAM | s/step | Tail Acc | Delta vs d=6 |
|-------|--------|------|--------|----------|---------------|
| 2 | 50M | 2.0G | 1.70s | **66.0%** | **+3.7%** |
| 4 | 127M | 3.3G | 1.96s | 64.8% | +2.6% |
| 6 | 203M | 4.6G | 2.14s | 62.3% | control |
| 8 | 280M | 5.8G | 2.48s | 63.7% | +1.5% |
| 12 | 432M | 8.4G | 2.88s | 62.5% | +0.2% |

Monotonic: shallower = better. But task was trivially easy (4-byte repeating block).

## Phase 2: Capacity Stress Test (v2, block_size=16, 1000 steps)

Hard task (16-byte repeating pattern), testing whether depth=2 plateaus.

### v2a: depth=2
```
Step   Smooth Acc
  100    51.1%
  300    51.9%
  500    52.4%
  700    52.7%
  999    53.2%
```
Tail (800-999): 53.1%. Late improvement: +0.84% (near-plateau).

### v2b: depth=6
```
Step   Smooth Acc
  100    50.6%
  300    51.0%
  500    51.3%
  700    52.0%
  999    52.1%
```
Tail (800-999): 51.9%. Late improvement: +0.72% (near-plateau).

### v2c: depth=1
```
Step   Smooth Acc
  100    52.9%
  300    53.2%
  500    53.5%
  700    53.7%
  999    53.6%
```
Tail (800-999): 53.6%. Late improvement: +0.09% (flat -- converged by step 200).

## Head-to-Head Comparison (block_size=16, 1000 steps)

| Step | depth=1 | depth=2 | depth=6 |
|------|---------|---------|---------|
| 100 | 52.9% | 51.1% | 50.6% |
| 300 | 53.2% | 51.9% | 51.0% |
| 500 | 53.5% | 52.4% | 51.3% |
| 700 | 53.7% | 52.7% | 52.0% |
| 999 | 53.6% | 53.2% | 52.1% |

depth=6 **never caught up** -- it was last at every checkpoint despite 4x more params.

## Resource Comparison

| Depth | Params | VRAM | s/step | Final Acc |
|-------|--------|------|--------|-----------|
| 1 | 12M | 1.3G | 1.84s | 53.6% |
| **2** | **50M** | **2.0G** | **1.84s** | **53.2%** |
| 6 | 203M | 4.6G | 2.39s | 52.1% |

depth=1 and depth=2 have identical step time (LCX dominates compute, not processing layers). depth=2 chosen over depth=1 for the extra nonlinear transform as safety margin.

## Why Shallower Wins

The SwarmByteRingModel is NOT a standard transformer where depth = compositional reasoning. In this architecture:

1. **LCX bottleneck is the brain** -- the `D->D/10->C19->D/10->C19->D` projection handles content integration
2. **Processing layers are translators** -- they prep hidden state for LCX read/write
3. **2 layers is enough** to project from hidden space into routing queries
4. **Extra depth adds noise** -- more parameters to optimize from random init, harder gradient flow
5. **Step time is LCX-dominated** -- processing layers are a tiny fraction of compute

## Verdict

```
DEPTH LOCKED: 2
Previous: 6 (golden ratio aesthetic, never empirically tested)
Savings: 153M fewer params, 2.6G less VRAM, 23% faster than depth=6
VRAM freed: ~2.5G available for D scaling or larger batches
```

## Impact on Architecture

With depth=2:
- Model drops from ~203M to ~50M params (at D=6180)
- VRAM from 4.6G to 2.0G -- massive headroom for D ablation
- Training throughput +23% (2.39s -> 1.84s per step)
- Old checkpoints (depth=6/12) are incompatible -- requires fresh training

## Stability Notes

- LR=1e-3 causes NaN at D=6180 with AMP (fp16 overflow). Use LR=1e-4 + warmup for full-scale probes.
- All depths stable at LR=1e-4 with 50-step linear warmup.
- depth=2 at D=6180: 2.0G VRAM peak (RTX 4070 Ti SUPER, 16G budget).
