# Probe Results: LCX Value Write Gradient (un-detach #97)

**Date:** 2026-02-19
**Issue:** [#97](https://github.com/VRAXION/VRAXION/issues/97)
**Scripts:** `tools/_scratch/test_undetach_grad.py`, `tools/_scratch/probe_undetach.py`
**Status:** OPEN — gradient path confirmed, training benefit unknown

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

## Test 2 — Mini-model training probe

**Setup:** D=128, depth=4, batch=32, slots=1000, top_k=2, delay_echo gap=8, seeds [42,137], 1000 steps, CPU fp32

| Config | mean_tail | seed_gap | vs A |
|---|---|---|---|
| A detached (current) | 0.9824 | 0.0000 | baseline |
| B undetached | 0.9824 | 0.0000 | +0.0000 |

**FLAT — INCONCLUSIVE**

### Why inconclusive

1. **Task too easy** — delay_echo gap=8 reaches 98.2% regardless. Model solves it without needing LCX content at all. Un-detach only matters when the model is *stuck* needing memory content.

2. **Probe write path wrong** — the simplified MiniLCX uses `hidden.detach()` in the EMA write regardless of config. Gradient path through values was never fully exercised end-to-end.

3. **Can't reproduce stuck condition** — the real problem is the Beta run stuck at 50% eval. A mini model that reaches 98% can't tell us whether un-detach helps at the plateau.

---

## What needs to happen

To get a conclusive answer, the probe needs:

1. **Harder task** — one where LCX is load-bearing, not optional. delay_echo gap=32+ (needs full LCX retrieval), or assoc_clean (associative recall)
2. **Real write path** — use swarm_model.py directly with a flag, not a simplified MiniLCX
3. **Model that gets stuck** — need to reproduce the 50% plateau first, then test un-detach

OR: apply un-detach directly to swarm_model.py and let the real Beta training run decide. The gradient path is confirmed correct — the risk is VRAM growth from extended computation graphs, which needs monitoring.

---

## Lever 5 note

Lever 5 was locked "read-only" by analysis (writes are detach, no gradient). That analysis was correct about the current state. This probe tests whether changing that assumption helps. Lever 5 is therefore **re-opened** pending a conclusive test.

---

## Files

- Gradient sanity: `tools/_scratch/test_undetach_grad.py`
- Training probe: `tools/_scratch/probe_undetach.py`
- Results: `logs/probe/probe_undetach_results.txt`
