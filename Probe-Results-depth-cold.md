# Probe Results: Depth Sweep — Cold Brain (Level 2)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19  
**Issue:** #100 (Probe Ladder Level 2)  
**Script:** `tools/_scratch/probe_depth_cold.py`  
**Status:** COMPLETE

---

## Setup

- **Task:** copy_echo256 (trivial copy task, solvable by brain alone)
- **Model:** SwarmByteRingModel, D=128, num_beings=1
- **Memory:** `use_lcx=False`, `think_ticks=0` — pure brain, no LCX
- **Bits:** `num_bits=16` (8 real + 8 zero-padded, GEM path)
- **Harness:** batch=16, seq_len=32, lr=1e-3, 300 steps, seeds=[42, 137]
- **Device:** CPU only, deterministic
- **Sweep:** depth ∈ {2, 4, 8, 12}

---

## Results

| Config | n | mean_tail | median | last_acc |
|---|---|---|---|---|
| depth=4 s=42 | 50 | 0.9999 | 1.0000 | 1.0000 |
| depth=4 s=137 | 50 | 1.0000 | 1.0000 | 1.0000 |
| depth=8 s=42 | 50 | 0.9996 | 0.9998 | 0.9993 |
| depth=8 s=137 | 50 | 1.0000 | 1.0000 | 1.0000 |
| depth=12 s=42 | 50 | 0.9998 | 1.0000 | 1.0000 |
| depth=12 s=137 | 50 | 1.0000 | 1.0000 | 1.0000 |
| depth=2 s=42 | 50 | 0.9923 | 0.9927 | 0.9946 |
| depth=2 s=137 | 50 | 0.9917 | 0.9920 | 0.9941 |

### Ranked by mean across seeds (steps 250–299)

| Rank | Depth | mean_tail | seed_gap | s/step | verdict |
|---|---|---|---|---|---|
| 1 | 4 | 0.9999 | 0.0005 | ~0.11s | **WINNER** |
| 2 | 12 | 0.9999 | 0.0015 | ~0.30s | tied, 3× slower |
| 3 | 8 | 0.9998 | 0.0029 | ~0.20s | tied, 2× slower |
| 4 | 2 | 0.9920 | 0.0137 | ~0.11s | loser (-0.008) |

---

## Interpretation

**Depths 4/8/12 are statistically tied** — spread of 0.0001, within noise. depth=2 is the only real loser at -0.008 mean_tail.

**depth=4 is the sweet spot** for D=128 mini harness: same accuracy as deeper configs at 3× less compute per step (0.11s vs 0.30s). For 300-step probes this saves ~5 minutes per run.

**Does this affect the full model (depth=12)?** No. The full Goldilocks Ant v4 has depth=12 locked by architecture (golden ratio: φ×100 ≈ 62 layers at nano, 12 at test scale). This probe only characterises the D=128 probe harness.

**Mini harness locked: depth=4** for all subsequent CPU probes.

---

## Next Steps (Probe Ladder)

- [x] Level 1: Activation function — gelu/c19/tanh tied, softsign loser, C19 lock unchanged
- [x] Level 2: Depth sweep — depth=4 locked for D=128 harness (3× faster, same accuracy)
- [ ] Level 3: LR sweep {1e-4, 3e-4, 1e-3, 3e-3} — find optimal lr
- [ ] Level 4: LCX routing knobs (tt=1, warm) — radius, temperature, key_dim
- [ ] Level 5: LCX content (GPU, warm model) — Phase B investigation
