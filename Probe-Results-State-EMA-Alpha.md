# Probe Results: STATE_EMA_ALPHA (v1-v2)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19
**Scripts:** `tools/_scratch/probe_ema_alpha.py`, `probe_ema_alpha_v2.py`
**Model:** SwarmByteRingModel D=128, depth=4, LCX OFF, mean-pool attention, r=8
**Task:** echo256 BLOCK=4, seq_len=32
**Seeds:** [42, 137], 500 steps each

## Background

The state update formula blends old hidden state with new input:
```python
state_update = ALPHA * norm(hidden) + (1 - ALPHA) * combined_input
```

`ALPHA` controls **momentum vs reactivity**:
- High ALPHA = strong memory (old state dominant, slow adaptation)
- Low ALPHA = fast input integration (new input dominant, reactive)
- ALPHA=0 = no memory (state is purely new input each step)

Previously hardcoded as `0.618` (golden ratio inverse, φ⁻¹) at 5 inline sites. Never empirically tested.

## Results

### v1 — Wide sweep (0.3 to 0.9)

| Config | ALPHA | Old:New | Mean Tail | Delta vs 0.618 |
|--------|-------|---------|-----------|-----------------|
| alpha_0.3 | 0.300 | 30:70 | **92.31%** | **+1.20%** |
| alpha_0.5 | 0.500 | 50:50 | 91.86% | +0.74% |
| alpha_0.618 | 0.618 | 62:38 | 91.11% | (control) |
| alpha_0.7 | 0.700 | 70:30 | 83.95% | -7.17% |
| alpha_0.9 | 0.900 | 90:10 | 61.32% | -29.80% |

**v1 Verdict:** Monotonic — lower alpha = better. Massive spread (31%). Model wants fast input integration.

### v2 — Push lower to find the floor

| Config | ALPHA | Old:New | Mean Tail | Delta vs 0.3 |
|--------|-------|---------|-----------|---------------|
| alpha_0.05 | 0.050 | 5:95 | 71.45% | -20.86% |
| alpha_0.1 | 0.100 | 10:90 | 90.31% | -2.00% |
| alpha_0.2 | 0.200 | 20:80 | **92.54%** | **+0.23%** |
| alpha_0.3 | 0.300 | 30:70 | 92.31% | (control) |

**v2 Verdict:** Plateau at 0.2-0.3. Below 0.1 collapses (memory starvation).

## Complete Curve

```
ALPHA   Acc     Bar                      Source
0.05    71.5%   [======>............]     v2 (memory starvation)
0.10    90.3%   [===============>...]     v2
0.20    92.5%   [=================>]     v2 ← PEAK
0.30    92.3%   [=================>]     v1+v2 (plateau)
0.50    91.9%   [================>..]    v1
0.618   91.1%   [===============>..]     v1 (golden ratio)
0.70    84.0%   [=============>....]     v1
0.90    61.3%   [========>.........]     v1 (frozen state)
```

## Interpretation

**"React fast, remember a little."**

The model needs to rapidly incorporate new input at each step (80% new, 20% old). Too much momentum (high alpha) dilutes the fresh signal — at alpha=0.9 the state barely moves and learning essentially stops.

But *some* memory matters: at alpha=0.05 (95% new input), the model loses continuity between steps and accuracy drops to 71%. The sweet spot is alpha=0.2 where there's just enough state persistence to maintain context.

This is the **strongest lever tested so far** — the golden ratio 0.618 was actively harmful, costing -1.4% accuracy. The spread from best to worst (0.2 vs 0.9) is 31 percentage points.

Combined with previous findings:
- **Navigate decisively** (JUMP_SIGMOID_TAU=0.5, near-binary jump decisions)
- **Read broadly** (mean-pool attention, uniform weights)
- **React fast** (STATE_EMA_ALPHA=0.2, 80% new input)

## Decision

**Lock STATE_EMA_ALPHA = 0.2** in `swarm_model.py`.

Applied: Extracted to module-level constant, replaced 5 inline sites, updated from 0.618 to 0.2.
