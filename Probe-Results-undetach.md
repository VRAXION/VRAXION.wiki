# Probe Results: LCX Value Write Gradient (un-detach #97)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19
**Issue:** [#97](https://github.com/VRAXION/VRAXION/issues/97)
**Scripts:** `tools/_scratch/test_undetach_grad.py`, `tools/_scratch/probe_undetach.py`, `tools/_scratch/probe_undetach_v2.py`
**Status:** INCONCLUSIVE — cannot be tested cheaply on CPU, needs real GPU training run

---

## Question

Does un-detaching LCX write values (allowing `∂L/∂v_k ≠ 0`) improve Phase B content integration?

Current code:
```python
topk_values = values.detach()[topk_idx]   # gradient BLOCKED
```

Proposed:
```python
topk_values = values[topk_idx]            # gradient FLOWS
```

---

## Test 1 — Deterministic gradient flow check

**Single forward+backward pass. Deterministic, seed=42.**

```
A -- values.detach() [current]:
  values.grad is None: True
  GRADIENT FLOWS: False

B -- values un-detached [proposed]:
  grad.abs().sum(): 512.0
  grad nonzero slots: 8 / 100  (exactly the top-k slots read)
  GRADIENT FLOWS: True
```

**PASS** — un-detach opens the gradient path exactly as expected. Only the top-k retrieved slots receive gradient, which is correct behaviour.

---

## Test 2 — Mini-model training probe (v1)

**Setup:** D=128, depth=4, batch=32, slots=1000, top_k=2, delay_echo gap=8, seeds [42,137], 1000 steps, CPU fp32

| Config | mean_tail | seed_gap | vs A |
|---|---|---|---|
| A detached (current) | 0.9824 | 0.0000 | baseline |
| B undetached | 0.9824 | 0.0000 | +0.0000 |

**FLAT — INCONCLUSIVE**. Task too easy — model reaches 98% without needing LCX content at all.

---

## Test 3 — Real model probe (v2, 2026-02-19)

**Setup:** Real `SwarmByteRingModel` (swarm_model.py), monkey-patched `_lcx_flat_read`.
D=128, depth=4, batch=16, seq_len=32, gap=16, slots=500, top_k=2, steps=500, seeds [42,137], CPU fp32.

| Config | mean_tail | seed_gap | diverged | vs A |
|---|---|---|---|---|
| A detached (current) | 0.000 | 0.000 | ✗ both | baseline |
| B undetached | 0.000 | 0.000 | ✗ both | +0.000 |

**FLAT — INCONCLUSIVE**. Both configs diverged identically.

### Why inconclusive (v2)

**Task too hard for cold-start model.** delay_echo gap=16 at seq_len=32 is a catch-22:
- The task needs LCX to already be working to solve
- But we're testing whether un-detach helps LCX bootstrap from scratch
- A cold model diverges before LCX can learn anything useful either way

The margin curves were **identical** (0.012 → 0.001 in both configs), confirming both configs failed at exactly the same rate — not a signal difference, just a hard task.

---

## Summary: what we actually learned

| Test | Result | What it proved |
|---|---|---|
| Gradient flow check | PASS | Un-detach mechanically opens ∂L/∂v_k |
| v1 training probe | FLAT | Task too easy, LCX not load-bearing |
| v2 training probe | FLAT | Task too hard, both diverge before LCX bootstraps |

**The gradient path is confirmed open.** Whether it helps in practice is **still unknown** — it's impossible to test cheaply on CPU without a model that is already in Phase A (routing works, Score Margin high) and hitting the Phase B plateau. That's exactly the real Beta run.

---

## Conclusion: test on the real run

The right test is:
1. Real Beta run reaches stable Phase A (Score Margin plateau)
2. Apply un-detach to swarm_model.py (2 lines: 2339 + 2377)
3. Monitor: does bit_acc break out of 50%? Does VRAM spike?
4. Revert if VRAM exceeds budget or loss diverges

This is a **low-risk, two-line change** on the real model. No more CPU probing needed.

---

## Lever 5 status

Lever 5 was locked "read-only" by analysis (writes are detach, no gradient). That analysis was correct about the current state. This probe confirms the gradient path is mechanically sound but **cannot confirm the training benefit** without the real run. Lever 5 remains **re-opened**, to be decided by the real GPU run.

---

## Files

- Gradient sanity: `tools/_scratch/test_undetach_grad.py`
- Training probe v1: `tools/_scratch/probe_undetach.py`
- Training probe v2: `tools/_scratch/probe_undetach_v2.py`
- Results: `logs/probe/probe_undetach_v2_results.txt`
