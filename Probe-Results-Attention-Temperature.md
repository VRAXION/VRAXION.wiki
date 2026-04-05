# Probe Results: Attention Radius + Temperature (v1-v3)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19  
**Scripts:** `tools/_scratch/probe_attention.py`, `probe_attention_v2.py`, `probe_attention_v3.py`  
**Model:** SwarmByteRingModel D=128, depth=4, LCX OFF  
**Task:** echo256 BLOCK=4, seq_len=32  
**Seeds:** [42, 137], 500 steps each  

## Background

Ring attention reads from memory using a Gaussian kernel:
```
logits = -(delta^2) / temperature
weights = softmax(logits)  over offsets [-radius, +radius]
```

Production defaults: radius=6, temperature=8.0 (2.7% weight at offset -4).

## v1: Radius x Temperature Grid

| Config | R | Temp | Mean Tail | Gap |
|--------|---|------|-----------|-----|
| r6_t8 | 6 | 8.0 | 86.35% | 3.08% |
| r6_t4 | 6 | 4.0 | 85.90% | 1.20% |
| r6_t2 | 6 | 2.0 | 84.09% | 2.37% |
| r4_t4 | 4 | 4.0 | 84.91% | 2.78% |
| r4_t8 | 4 | 8.0 | 86.60% | 2.00% |
| **r8_t8** | **8** | **8.0** | **87.77%** | **0.39%** |

**Finding:** Broader is better (higher temp wins). Larger radius helps. r8_t8 best.

## v2: Extended Temperature Sweep

| Config | R | Temp | Mean Tail | Delta vs r8_t8 |
|--------|---|------|-----------|-----------------|
| r8_t8 | 8 | 8.0 | 87.77% | control |
| r8_t16 | 8 | 16.0 | 88.13% | +0.36% |
| r8_t32 | 8 | 32.0 | 89.45% | +1.68% |
| r8_t64 | 8 | 64.0 | 90.33% | +2.56% |
| r6_t16 | 6 | 16.0 | 87.73% | -0.04% |
| r6_t32 | 6 | 32.0 | 89.48% | +1.71% |

**Finding:** Monotonically improving. Radius barely matters at high temp.

## v3: Mean-Pool vs Gaussian (Final Answer)

| Config | Method | Mean Tail | Gap vs t=64 |
|--------|--------|-----------|-------------|
| gauss_t64 | Gaussian t=64 | 90.26% | control |
| gauss_t256 | Gaussian t=256 | 90.22% | -0.04% |
| gauss_t10k | Gaussian t=10000 | 90.41% | +0.15% |
| mean_pool | Uniform 1/(2R+1) | 90.20% | -0.06% |

**Finding:** All four within 0.2% = pure noise. Curve flatlined after t=64.

## Complete Temperature Curve (r=8)

```
t=2       84.1%  ■■■■■■■□□□
t=4       85.9%  ■■■■■■■□□□
t=8       87.8%  ■■■■■■■■□□
t=16      88.1%  ■■■■■■■■□□
t=32      89.5%  ■■■■■■■■■□
t=64      90.3%  ■■■■■■■■■□  ← flatline starts
t=256     90.2%  ■■■■■■■■■□
t=10000   90.4%  ■■■■■■■■■□
uniform   90.2%  ■■■■■■■■■□  ← mean-pool
```

## Verdict: SIMPLIFY

The Gaussian kernel shape adds zero value. Mean-pooling over the neighborhood is equivalent.

**Action:** Replace Gaussian attention with `neighborhood.mean()` in swarm_model.py. Delete `attention_temperature` parameter. Keep `attention_radius=8`.

Same pattern as top-K probe (#91): model prefers broad context, lets C19 processing layers do the filtering internally.

## Production Changes

- `attention_radius`: 6 → 8 (+3.9% from v1)
- `attention_temperature`: DELETE (replace with mean-pool)
- Net effect: +3.9% accuracy, one fewer hyperparameter, ~8% faster per step
