# Probe Results: LCX Write Strategy Investigation

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

> **Date:** 2026-02-20
> **Scripts:** `tools/_scratch/probe_evo_whiteboard_cpu.py`, `probe_evo_whiteboard_fixedbatch.py`, `probe_lcx_snapshot_tournament.py`, `probe_evo_raw_writes.py`, `probe_double_buffer.py`
> **Status:** In progress (double-buffer probe running)

## Question

Why doesn't the LCX whiteboard provide meaningful accuracy improvement over brain-only training? What can be done to fix it?

## Setup (all probes)

| Parameter | Value |
|---|---|
| D | 128 |
| depth | 4 |
| batch | 32 |
| num_bits | 8 |
| seq_len | 32 |
| block_size | 16 |
| LCX slots | 500 |
| top_k | 2 |
| key_dim | 12 |
| LR | 1e-4 |
| seed | 42 |
| task | copy_echo (repeating block, predict next) |
| device | CPU |

---

## Probe 1: Evolutionary Whiteboard (Tournament Selection)

**Hypothesis:** LCX writes are noisy. If we only keep writes that improve loss (tournament selection), the whiteboard should accumulate useful content faster.

**Method:** After each training step, compare loss with new LCX vs old LCX on a fresh eval batch. Keep whichever gives lower loss.

### Results (400 steps)

```
Config              Tail Acc   Win Rate   Time
brain_only          53.43%       ---       45s
brain+whiteboard    53.80%       ---      190s
brain+evo_wb        53.76%     50.5%      460s
```

### Analysis

- Whiteboard advantage: +0.37% (marginal, within noise)
- Evo selection: -0.04% vs plain whiteboard (no effect)
- Win rate: 50.5% = **coin flip**. Selection can't distinguish good writes from bad

**Verdict: EVO_NO_EFFECT** -- writes are coin-flip noise, 1% EMA changes too small to detect on fresh eval batches.

---

## Probe 2: Fixed Batch (Cross-Batch Contamination Test)

**Hypothesis:** The whiteboard fails because each batch writes about its own data, and the next batch reads notes about the WRONG data (cross-batch contamination).

**Method:** Train on the SAME fixed batch every step. If the whiteboard helps here but not with random batches, cross-batch contamination is the culprit.

### Results (400 steps)

```
Config              Tail Acc (fixed)   Tail Acc (random, probe 1)
brain_only          63.66%             53.43%
brain+whiteboard    65.84%             53.80%
brain+evo_wb        66.08%             53.76%
```

### Analysis

- **Fixed batch whiteboard advantage: +2.18%** (vs +0.37% random)
- The whiteboard mechanism WORKS when reads return relevant content
- With random batches, cross-batch contamination destroys the signal
- Evo selection also improves slightly (+0.24% over plain whiteboard) in fixed batch

**Verdict: FIXED_BATCH_HELPS** -- cross-batch contamination confirmed as the root cause.

**--> Promoted to PF-015**

---

## Probe 3: Snapshot Tournament (Whiteboard Content Matters?)

**Hypothesis:** Different whiteboard states should produce different losses if the model actually uses whiteboard content. Collect 100 snapshots during training, freeze weights, test all 100 on the same eval batch.

**Method:** Train 400 steps with LCX ON, snapshot every 4 steps = 100 snapshots. Freeze weights. Generate one fresh eval batch. Test all 100 snapshots. Rank by loss.

### Results

```
Phase 2 Tournament (100 snapshots, 1 eval batch):
  loss range:  0.7687 (best, snap 94) to 0.7953 (worst, snap 0)
  spread:      0.0266  --> WHITEBOARD_MATTERS
  trend:       r = -0.927 (strong negative = later is better)
```

```
Phase 3 X-ray Analysis (top-10 vs bottom-10):
  top-10 variance:     0.0159
  bottom-10 variance:  0.3053
  ratio:               19.2x  --> top snapshots have CONSENSUS
```

```
Phase 3 Consensus Build (average top-10):
  consensus loss:  0.7713
  median loss:     0.7758
  best individual: 0.7687
  --> consensus beats median, loses to best individual
```

### Analysis

- **Spread = 0.027: whiteboard content matters.** Different states produce meaningfully different losses with identical weights.
- **r = -0.927: later snapshots are better.** Whiteboard co-evolves with weights (but confounded -- weights change too).
- **Top-10 consensus 19x tighter than bottom-10.** Good states converge, bad states are scattered.
- **Averaging helps but doesn't beat the best individual.** Simple averaging washes out slot-specific signal.

**Verdict: WHITEBOARD_MATTERS** -- the whiteboard IS learning, but the signal is slow to accumulate and fragile to cross-batch contamination.

---

## Probe 4: Raw Writes (Full Overwrite vs 1% EMA)

**Hypothesis:** Evo selection failed because 1% EMA changes were too small to detect. With full overwrites, each write is bold enough to measure.

**Method:** Monkey-patch `_lcx_flat_write` to do `values[idx] = write_content[b]` (full overwrite) instead of EMA blend. Also remove anti-rut random write. Test with and without evo selection.

### Results (400 steps)

```
Config          Tail Acc   vs Brain   Win Rate  wb_norm
brain_only      53.43%       ---        ---       ---
wb_ema          53.80%     +0.37%       ---      20.32
wb_raw          53.78%     +0.35%       ---       3.77
wb_raw+evo      53.68%     +0.26%     47.2%      3.94
```

### Analysis

- **Write method doesn't matter.** Raw vs EMA = -0.02% difference (noise).
- **wb_norm tells the story:** EMA accumulates over time (norm=20.3), raw overwrites keep it low (norm=3.8). Each write is bolder but doesn't build up.
- **Evo selection with raw writes is WORSE:** win_rate=47.2% (anti-correlated). Selection is rejecting good writes and keeping bad ones because it evaluates on a different random batch than the one that generated the writes.

**Verdict: WRITE_METHOD_IRRELEVANT** -- the problem is not HOW we write, but that reads get contaminated by cross-batch noise.

**--> Confirms PF-015 (cross-batch contamination)**

---

## Probe 5: Double-Buffer (Golden Read + Scratch Write + Sleep)

**Hypothesis:** Solve cross-batch contamination by separating reads and writes. Keep a proven-good "golden" LCX for reads. Writes go to a separate scratch buffer. Periodically "sleep": test accumulated snapshots on multiple fresh eval batches, promote the winner as new golden.

**Method:** Monkey-patch model to redirect reads to golden buffer, writes to live scratch buffer. Every 200 steps, sleep: test 20 scratch snapshots on 3 fresh eval batches (different seeds), promote best to golden if it beats current golden.

**Status:** RUNNING (1000 steps, 5 sleep cycles, CPU)

### Design

```
TRAIN (200 steps):
  model READS from golden (stable, proven-good content)
  model WRITES to scratch (experimental, potentially noisy)
  snapshot scratch every 10 steps = 20 candidates

SLEEP:
  freeze weights
  generate 3 fresh eval batches (different seeds)
  test all 20 snapshots + golden on all 3 batches
  promote winner to golden if better than current golden
  clear scratch

WAKE:
  resume training with new golden
  repeat 5x over 1000 steps
```

### Phase 2 Fork (after Phase 1 completes)

From the double_buffer checkpoint at step 1000:
- **Fork A (with_sleep):** Continue with double-buffer + sleep cycles (500 steps)
- **Fork B (no_sleep):** Continue with normal LCX, no sleep (500 steps)

Same weights, same golden LCX, only variable is whether sleep continues. Tests if sleep compounds or if the advantage fades.

---

## Summary: Root Cause Chain

```
1. Whiteboard mechanism works (fixed batch: +2.18%)
2. Cross-batch contamination kills it (random batch: +0.37%)
3. Evo selection can't fix it (win_rate=50%, signal too small)
4. Write method doesn't matter (raw=EMA, both +0.35%)
5. The problem is on the READ side, not the write side
6. Solution: double-buffer (golden reads + scratch writes + sleep)
```

## Connection to Dreaming (TOT-H014 through TOT-H018)

The double-buffer architecture is a concrete implementation of the dreaming hypothesis:
- **Wake phase** = training with stable golden reads
- **Sleep phase** = tournament selection on accumulated scratch
- **Promotion** = dream consolidation (keep what's useful, discard noise)
- **Multi-batch eval** = cross-validation to prevent overfitting to one batch's quirks

This bridges the gap between the biological dreaming metaphor (TOT-H014-H018) and a mechanistic fix for the identified cross-batch contamination problem (PF-015).

---

## Scripts

| Script | Purpose | Status |
|---|---|---|
| `probe_evo_whiteboard_cpu.py` | Evo selection (random batch) | Complete |
| `probe_evo_whiteboard_fixedbatch.py` | Fixed batch contamination test | Complete |
| `probe_lcx_snapshot_tournament.py` | Snapshot tournament (100 snaps) | Complete |
| `probe_evo_raw_writes.py` | Raw writes vs EMA | Complete |
| `probe_double_buffer.py` | Golden read + scratch write + sleep | Running |
