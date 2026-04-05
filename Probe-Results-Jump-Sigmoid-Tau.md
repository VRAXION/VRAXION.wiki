# Probe Results: JUMP_SIGMOID_TAU (v1-v2)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19  
**Scripts:** `tools/_scratch/probe_jump_tau.py`, `probe_jump_tau_v2.py`  
**Model:** SwarmByteRingModel D=128, depth=4, LCX OFF, mean-pool attention, r=8  
**Task:** echo256 BLOCK=4, seq_len=32  
**Seeds:** [42, 137], 500 steps each  

## Background

`JUMP_SIGMOID_TAU` controls how decisively the pointer jumps vs walks through ring memory:

```
jump_prob = sigmoid(jump_logits / TAU)
new_pos = jump_prob * jump_target + (1 - jump_prob) * (current_pos + 1)
```

- Low TAU = sharp, near-binary decisions (jump OR walk)
- High TAU = soft blending (always goes to a mix of both)
- Production default: TAU=2.0 (never tested)

## v1: Full TAU Sweep

| Config | TAU | Mean Tail | Gap | Delta vs 2.0 |
|--------|-----|-----------|-----|---------------|
| tau_0.5 | 0.5 | 91.11% | 0.73% | **+0.92%** |
| tau_1.0 | 1.0 | 90.75% | 0.78% | +0.55% |
| tau_2.0 | 2.0 | 90.20% | 1.54% | control |
| tau_4.0 | 4.0 | 89.86% | 1.64% | -0.34% |
| tau_8.0 | 8.0 | 89.49% | 3.00% | -0.71% |

**Finding:** Monotonic — sharper decisions = better. Opposite of the attention probe (where broader/softer won).

## v2: Find the Floor

| Config | TAU | Mean Tail | Delta vs 0.5 |
|--------|-----|-----------|---------------|
| tau_0.1 | 0.1 | 90.60% | -0.51% |
| tau_0.25 | 0.25 | 91.09% | -0.02% |
| tau_0.5 | 0.5 | 91.11% | control |
| tau_1.0 | 1.0 | 90.75% | -0.37% |

**Finding:** Plateau at TAU=0.25-0.5. Going to 0.1 hurts (gradient starvation). TAU=0.5 is the sweet spot.

## Complete TAU Curve

```
TAU=0.1    90.6%  ■■■■■■■■■□  too sharp
TAU=0.25   91.1%  ■■■■■■■■■□  plateau
TAU=0.5    91.1%  ■■■■■■■■■□  ← LOCKED
TAU=1.0    90.8%  ■■■■■■■■■□
TAU=2.0    90.2%  ■■■■■■■■■□  old production
TAU=4.0    89.9%  ■■■■■■■■■□
TAU=8.0    89.5%  ■■■■■■■■□□
```

## Interpretation

The model wants **sharp navigation + broad reading**:
- **Pointer (JUMP_SIGMOID_TAU):** Needs decisive jump/walk decisions → lower TAU = better
- **Attention (temperature):** Once looking at a window, read everything → mean-pool = better

"Navigate decisively, read broadly."

## Verdict: LOCK TAU=0.5

- +0.9% accuracy over production TAU=2.0
- Plateau confirmed at 0.25-0.5 (going lower hurts)
- Applied to `swarm_model.py` line 19
- Zero cost (same compute, just a constant change)
