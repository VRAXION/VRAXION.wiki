# Probe Results: LR Sweep — Cold Brain (Level 3)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19  
**Issue:** #100 (Probe Ladder Level 3)  
**Script:** `tools/_scratch/probe_lr_cold.py`  
**Status:** COMPLETE

---

## Setup

- **Task:** copy_echo256 (trivial copy task, solvable by brain alone)
- **Model:** SwarmByteRingModel, D=128, depth=4 (locked Level 2), num_beings=1
- **Memory:** `use_lcx=False`, `think_ticks=0` — pure brain, no LCX
- **Bits:** `num_bits=16` (8 real + 8 zero-padded, GEM path)
- **Harness:** batch=16, seq_len=32, 300 steps, seeds=[42, 137]
- **Device:** CPU only, deterministic
- **Sweep:** lr ∈ {1e-4, 3e-4, 1e-3, 3e-3}

---

## Results

| Config | n | mean_tail | median | last_acc |
|---|---|---|---|---|
| lr=3e-03 s=42 | 50 | 1.0000 | 1.0000 | 1.0000 |
| lr=3e-03 s=137 | 50 | 1.0000 | 1.0000 | 1.0000 |
| lr=1e-03 s=42 | 50 | 0.9999 | 1.0000 | 1.0000 |
| lr=1e-03 s=137 | 50 | 1.0000 | 1.0000 | 1.0000 |
| lr=3e-04 s=42 | 50 | 0.9222 | 0.9276 | 0.9553 |
| lr=3e-04 s=137 | 50 | 0.9639 | 0.9629 | 0.9817 |
| lr=1e-04 s=42 | 50 | 0.7330 | 0.7334 | 0.7019 |
| lr=1e-04 s=137 | 50 | 0.7649 | 0.7638 | 0.7786 |

### Ranked by mean across seeds (steps 250–299)

| Rank | LR | mean_tail | seed_gap | verdict |
|---|---|---|---|---|
| 1 | 3e-3 | 1.0000 | 0.0002 | **WINNER** |
| 2 | 1e-3 | 0.9999 | 0.0005 | tied (noise) |
| 3 | 3e-4 | 0.9430 | 0.1014 | too slow, high variance |
| 4 | 1e-4 | 0.7490 | 0.0850 | far too slow |

---

## Interpretation

**Clear split at 1e-3:** Below 1e-3 the model doesn't converge in 300 steps — 3e-4 stalls at 94%, 1e-4 at 75%. Above 1e-3 both values fully converge.

**3e-3 and 1e-3 are tied** — both hit 1.000 with near-zero seed variance. 3e-3 is nominally faster to converge but the end-state is identical.

**Locked: lr=1e-3** for D=128 mini harness. Rationale: 1e-3 is the canonical safe choice from the hyperparameter table; 3e-3 could diverge on harder tasks or with LCX active. 1e-3 gives the same tail accuracy with more headroom.

**High seed variance at 3e-4 (0.101):** Confirms this LR is in an unstable regime for 300 steps — some seeds converge, some don't. Bad for reproducible probes.

---

## Mini Harness — Fully Locked (after Levels 1-3)

| Knob | Locked value | Source |
|---|---|---|
| activation | C19 (full model) / any (brain only) | Level 1 |
| depth | 4 | Level 2 |
| lr | 1e-3 | Level 3 |
| D | 128 | fixed |
| batch | 16 | fixed |
| seq_len | 32 | fixed |
| num_bits | 16 (8+8 pad) | fixed (GEM path) |
| seeds | [42, 137] | fixed |
| steps | 300 | fixed |

The D=128 mini harness is now fully characterised. All subsequent CPU probes (LCX routing knobs, etc.) use these locked values.

---

## Next Steps (Probe Ladder)

- [x] Level 1: Activation — C19/gelu/tanh tied, softsign out, C19 lock unchanged
- [x] Level 2: Depth — depth=4 locked for D=128 harness
- [x] Level 3: LR — lr=1e-3 locked, clear split at 1e-3 boundary
- [ ] Level 4: LCX routing knobs (tt=1, warm model) — radius, temperature, key_dim (#92, #98, #99)
- [ ] Level 5: LCX content (GPU, warm model) — Phase B investigation
