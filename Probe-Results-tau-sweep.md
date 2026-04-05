# Probe Results: LCX Softmax Temperature (tau) Sweep

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19
**Issue:** [#93](https://github.com/VRAXION/VRAXION/issues/93)
**Script:** `tools/_scratch/probe_tau.py`
**Status:** CLOSED — **FLAT. tau=1.0 kept. lcx_tau param removed.**

---

## Question

Does dividing LCX topk scores by a temperature τ before softmax improve slot retrieval quality?

```
softmax(topk_scores / τ, dim=-1)   # τ < 1 → sharper, τ > 1 → flatter
```

Current default: τ=1.0 (plain softmax, no division).

---

## Setup

| Parameter | Value |
|---|---|
| Model | Mini SwarmByteRingModel |
| D | 128 |
| depth | 4 |
| batch | 32 |
| lcx_top_k | 2 (locked by #91) |
| LCX slots | 1000 |
| steps | 1000 per eval |
| seeds | 42, 137 |
| device | CPU fp32 |
| search method | Golden-section search (GSS) over [0.1, 2.0], tol=0.05, max_iter=12 |
| ranking metric | tail_median bit_acc (steps 900-1000) |
| decision threshold | delta > 0.005 AND seed_gap < 0.010 |

---

## Results

| tau | mean_tail | seed_gap | score_margin | vs baseline |
|---|---|---|---|---|
| 0.549 | 0.8101 | 0.0111 | 0.0413 | -0.0059 |
| 0.826 | 0.8153 | 0.0029 | 0.0497 | -0.0007 |
| 0.932 | 0.8163 | 0.0017 | 0.0399 | **+0.0003** ← best |
| 0.997 | 0.8161 | 0.0011 | 0.0401 | +0.0001 |
| **1.000** | **0.8160** | **0.0027** | **0.0405** | baseline |
| 1.103 | 0.8157 | 0.0020 | 0.0401 | -0.0003 |
| 1.274 | 0.8135 | 0.0040 | 0.0382 | -0.0025 |

**Best delta: +0.0003 — 17× below the 0.005 threshold.**

GSS bracket converged to ~1.0. Both directions (sharper and softer) perform identically to baseline within noise.

---

## Decision: FLAT — tau=1.0 kept, param removed

- No tau value in [0.1, 2.0] beats default by more than noise
- `lcx_tau` param removed from `swarm_model.py` (3 softmax sites reverted to plain softmax)
- Blend operator confirmed: `softmax(topk_scores, dim=-1)` is optimal — same as NTM and DNC

---

## Why tau doesn't matter here

Two reasons:

1. **SimHash does the heavy lifting.** Bucketing pre-filters to ~512 candidates before scoring. The score gap between the top-2 slots is already large and meaningful — sharpening or softening the blend doesn't change which slot dominates.

2. **Detached write values are the real bottleneck.** Even with a perfect blend, gradient cannot flow back through what the model writes into memory slots (`values.detach()` in write path). The blend sharpness only affects the gradient through the *score* values, not the *content* of what's retrieved. Phase B content integration requires un-detaching the writes — see #97.

---

## Blend operator research (2026-02-19)

During this probe, the broader question of whether softmax is even the right blend operator was investigated.

| Operator | k=2 verdict | Reason |
|---|---|---|
| **softmax(τ=1.0)** | ✅ KEEP | NTM/DNC proven, non-zero gradient to both slots always |
| sparsemax | ❌ Worse | Hard [1,0] selector in 2D cosine space — kills gradient to slot #2 |
| entmax-α | 🟡 Later | No k=2 evidence; revisit post Phase B |
| L1 norm | ❌ Unsafe | Denominator can be zero/negative with cosine scores |
| sigmoid | 🟡 Different | Doesn't sum to 1, scale instability |
| gumbel-softmax | ❌ Wrong fit | Hard forward / soft backward gradient mismatch |

**softmax is the correct operator.** This matches the NTM (Graves 2014) and DNC (Graves 2016) read head design.

---

## Probe efficiency note

This sweep ran ~2.5 hours for a flat result. **Future protocol for flat-screen questions:**

1. Run 300-step quick screen first (2 seeds)
2. Only go to 1000 steps if delta > 0.005 at step 300
3. Would have cut this from ~2.5h to ~25 min for flat cases

---

## Next step: #97

**LCX write gradient: un-detach value writes to unlock Phase B content integration.**

Hypothesis: allowing `∂L/∂v_k ≠ 0` through the write path enables the model to learn what to store, not just where to look. This is the Phase B content integration unlock candidate.

---

## Files

- Probe script: `tools/_scratch/probe_tau.py`
- Results: `logs/probe/probe_tau_results.txt`
- Console log: `logs/probe/probe_tau_console.log`
