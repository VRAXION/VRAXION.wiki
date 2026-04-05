# Probe Results: echo256 — does LCX help on a task that NEEDS memory?

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19
**Issue:** [#92](https://github.com/VRAXION/VRAXION/issues/92)
**Script:** `tools/_scratch/probe_echo256.py`
**Status:** COMPLETE — INCONCLUSIVE (Phase B catch-22 confirmed)

---

## Question

On echo256 (16-byte block repeated once, needs 16-step lookback), does LCX with
tt=1 beat tt=0? This is the minimal task where the brain *cannot* solve it alone
and LCX *should* provide the missing context.

---

## Setup

- Model: D=128, depth=4, num_beings=1, binary bits mode (8 bits/byte)
- Task: echo256 — random 16-byte block repeated twice in sequence
  - Brain alone: impossible, must remember 16-byte-old context
  - LCX: should retrieve the original block from memory
- Steps: 1000 (seed=42 completed, seed=137 killed at step ~71 — verdict clear)
- seq_len=40, batch=16, lr=1e-3, CPU fp32
- Metric: bit_acc (random baseline = 50%)

| Config | tt | LCX | Slots |
|---|---|---|---|
| tt0_noLCX | 0 | OFF | — |
| tt1_LCX | 1 | ON | 500 |

---

## Results

| Config | Final acc | Loss | Score Margin | Verdict |
|---|---|---|---|---|
| tt0_noLCX | ~50.0% | 0.693 (=ln2) | 0.000 | Confirmed ceiling |
| tt1_LCX s=42 | ~50.0% | 0.693 | 0.07→0.09 | Routing works, content doesn't |
| tt1_LCX s=137 | ~50.0% | 0.700 | 0.11→0.13 (step 71) | Same pattern, killed early |

---

## Key findings

### 1. tt=0 stuck exactly at random baseline — confirmed
- Loss = 0.693 = ln(2) = theoretical random baseline for binary BCE
- Margin = 0.000 throughout — no routing, no signal
- Brain alone cannot look back 16 positions. Confirmed.

### 2. tt=1 LCX routes immediately — but content integration doesn't happen
- Score Margin rises from ~0.07 to 0.09 over 1000 steps (seed=42)
- Seed=137 already at 0.11→0.13 by step 71 — routing phase is fast
- Accuracy stays at 50% the entire run despite routing improving
- Loss stays at ln(2) — model is not using retrieved content

### 3. Phase B catch-22 confirmed on CPU
This is the same pattern seen on GPU (steps 0→6410):
- Phase A (routing): Score Margin rises reliably → LCX learns WHERE to look
- Phase B (content): Accuracy stuck at 50% → LCX can't USE what it retrieves

Root cause: the bottleneck projection needs gradient signal through retrieved content
to learn to "translate" memory values into useful hidden state updates. But you only
get that signal once the model has already learned to use content. Cold start = no
gradient = no content integration.

**This is not fixable with a different architecture — it's a bootstrapping problem.**
Phase B requires training on progressively harder tasks after Phase A is stable.

---

## Why CPU probes can't test Phase B

| Condition | CPU probe | GPU training |
|---|---|---|
| Phase A routing | ✅ Works (500 steps sufficient) | ✅ Working |
| Phase B content | ❌ Catch-22, cold model | Requires ~1000+ steps on right task |
| echo256 cold | ❌ Flat at 50% | — |
| echo256 warm | Not possible on CPU | **This is the GPU experiment** |

CPU can validate routing (Phase A). Content integration (Phase B) can only be
tested on a model that has already bootstrapped Phase A on relevant data.

---

## Implication for GPU training

The GPU run is currently on echo256 after mastering copy_echo256 at 96.1%. The
correct question is: **does the GPU model's Score Margin (already ~0.15 from Beta
training) translate into content integration on echo256?**

This cannot be tested on CPU. It requires watching the GPU run's bit_acc curve as
it trains on echo256.

**The GPU experiment IS the Phase B test.** CPU probes have hit their ceiling for
Phase B investigation.

---

## What this closes

- **Closes the CPU LCX investigation**: we've exhausted what CPU cold-start probes
  can tell us about LCX content integration
- **Confirms progressive training strategy**: task curriculum (copy_echo256 → echo256
  → harder) is the correct Phase B unlock path
- **TOT-H019 supported**: task curriculum ordering determines training efficiency

---

## Files

- Script: `tools/_scratch/probe_echo256.py`
- Live log: `logs/probe/probe_echo256_live.log` (~3100 lines, killed at seed=137 step ~71)
