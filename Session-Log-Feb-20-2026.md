# Session Log -- Feb 20, 2026

> **Hidden raw archive page.** The canon chronology now lives on [Timeline & Archive](Timeline-Archive). This page remains only as a retained day log for the LCX contamination investigation and double-buffer design work.

> **Version:** v3.2.002 (unchanged)
> **Key outcome:** Cross-batch contamination identified as the root cause of LCX whiteboard underperformance. Five probes run systematically to isolate the problem. Double-buffer architecture (golden read + scratch write + sleep cycles) designed and under test. One new proven finding (PF-015), one new hypothesis (TOT-H022).

---

## LCX Write Strategy Investigation

**Problem:** The LCX whiteboard consistently shows only +0.37% advantage over brain-only training at D=128. With 500 slots, top_k=2, and hash-bucketed search, the architecture should help more. Why doesn't it?

### Probe 1: Evolutionary Whiteboard (Tournament Selection)

Tested whether keeping only LCX writes that improve loss (tournament selection) would help.

```
brain_only          53.43%
brain+whiteboard    53.80%  (+0.37%)
brain+evo_wb        53.76%  (win_rate=50.5% = coin flip)
```

**Result:** Evo selection is noise. Win rate 50.5% means the selection mechanism can't distinguish good writes from bad. The 1% EMA write changes are too small to detect on a fresh eval batch.

### Probe 2: Fixed Batch -- Cross-Batch Contamination

**Key insight from user:** The being writes its own state -- there's no choice to optimize in the write path. The real problem is that each batch writes about ITS data, but the next batch reads notes about the WRONG data.

Tested by training on a SINGLE fixed batch every step:

```
                    Fixed Batch   Random Batch
brain_only          63.66%        53.43%
brain+whiteboard    65.84%        53.80%
  advantage:        +2.18%        +0.37%
```

**Result:** Whiteboard advantage jumps from +0.37% (random) to +2.18% (fixed). Cross-batch contamination confirmed as the root cause. **--> PF-015**

### Probe 3: Snapshot Tournament

Collected 100 LCX snapshots during training, froze weights, tested all 100 on one eval batch.

- Spread = 0.027 (different whiteboard states produce different losses)
- Trend r = -0.927 (later snapshots are better, co-evolving with weights)
- Top-10 variance 19x lower than bottom-10 (good states converge)
- Consensus (averaged top-10) beats median but not best individual

**Result:** Whiteboard IS learning, content DOES matter. But the signal is slow and fragile.

### Probe 4: Raw Writes vs EMA

Tested full overwrite (`values[idx] = write_content[b]`) vs 1% EMA blend:

```
wb_ema          53.80%  (+0.37%)  wb_norm=20.3
wb_raw          53.78%  (+0.35%)  wb_norm=3.8
wb_raw+evo      53.68%  (+0.26%)  win_rate=47.2%
```

**Result:** Write method doesn't matter (-0.02% difference). The problem is on the READ side, not the write side.

### Probe 5: Double-Buffer Architecture (In Progress)

Designed and implemented golden read / scratch write / sleep cycle system:

- Model READS from golden (proven-good, stable content)
- Model WRITES to scratch (experimental, possibly noisy)
- Every 200 steps: sleep cycle tests 20 scratch snapshots on 3 fresh eval batches
- Promote winner to golden if better
- Phase 2 fork: continue with vs without sleep from same checkpoint

Currently running 1000 steps on CPU with 5 sleep cycles.

---

## Root Cause Chain

```
1. Whiteboard mechanism works        (fixed batch: +2.18%)
2. Cross-batch contamination kills   (random batch: +0.37%)
3. Evo selection can't fix it        (win_rate=50%, signal too small)
4. Write method irrelevant           (raw = EMA, both +0.35%)
5. Problem is on READ side           (reads contaminated by other batches' writes)
6. Solution: double-buffer + sleep   (golden reads + scratch writes + periodic selection)
```

---

## New Artifacts

### PF-015: Cross-batch contamination kills LCX whiteboard signal

Fixed batch advantage +2.18% vs random batch +0.37%. The LCX write mechanism works but cross-batch noise destroys read quality. Four independent probes confirm: write method irrelevant, evo selection ineffective, problem is read contamination.

### TOT-H022: Double-buffer LCX with sleep selection

Prediction: Separating read (golden) and write (scratch) buffers with periodic sleep-cycle selection will produce >1% advantage over normal LCX. Double-buffer probe running.

---

## Files Changed

| File | Change |
|---|---|
| `tools/_scratch/probe_evo_whiteboard_cpu.py` | NEW -- evo whiteboard probe (3 configs) |
| `tools/_scratch/probe_evo_whiteboard_fixedbatch.py` | NEW -- fixed batch variant |
| `tools/_scratch/probe_lcx_snapshot_tournament.py` | NEW -- 100-snapshot tournament |
| `tools/_scratch/probe_evo_raw_writes.py` | NEW -- raw writes vs EMA |
| `tools/_scratch/probe_double_buffer.py` | NEW -- double-buffer + sleep architecture |

---

## Hypotheses Updated

- **TOT-H022** (NEW): Double-buffer LCX with sleep selection fixes cross-batch contamination
- **TOT-H014-H018**: Dreaming hypotheses gain concrete mechanism via double-buffer sleep cycles

## Proven Findings Updated

- **PF-015** (NEW): Cross-batch contamination kills LCX whiteboard signal (E3, 4 probes)

## Open Questions

1. Does the double-buffer probe show >1% advantage over normal LCX? (running)
2. Does the advantage compound with repeated sleep cycles?
3. Does the Phase 2 fork show lasting advantage (with_sleep vs no_sleep)?
4. Can this mechanism scale to full model (D=6180)?
