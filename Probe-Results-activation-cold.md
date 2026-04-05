# Probe Results: Activation Function — Cold Brain (Level 1)

> **Hidden raw archive page.** This probe is preserved for source lookup and historical result detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering](Engineering).

**Date:** 2026-02-19  
**Issue:** #100 (Probe Ladder Level 1)  
**Script:** `tools/_scratch/probe_activation_cold.py`  
**Status:** COMPLETE

---

## Setup

- **Task:** copy_echo256 (trivial — copy current byte, solvable by brain alone)
- **Model:** SwarmByteRingModel, D=128, depth=4, num_beings=1
- **Memory:** `use_lcx=False`, `think_ticks=0` — pure brain, no LCX
- **Bits:** `num_bits=16` (8 real bits + 8 zero-padded, GEM path requires `num_bits*2`)
- **Harness:** batch=16, seq_len=32, lr=1e-3, 300 steps, seeds=[42, 137]
- **Device:** CPU only (deterministic, quarantined from GPU training)
- **Activation injection:** monkey-patch `sm.__dict__['c19_activation']` per config

---

## Results

| Config | n | mean_tail | median_tail | last_acc |
|---|---|---|---|---|
| gelu s=42 | 50 | 0.9999 | 1.0000 | 1.0000 |
| gelu s=137 | 50 | 0.9995 | 0.9998 | 1.0000 |
| c19 s=42 | 50 | 0.9992 | 0.9995 | 0.9995 |
| tanh s=42 | 50 | 0.9992 | 0.9996 | 0.9999 |
| c19 s=137 | 50 | 0.9982 | 0.9987 | 0.9996 |
| tanh s=137 | 50 | 0.9982 | 0.9990 | 1.0000 |
| softsign s=42 | 50 | 0.9985 | 0.9993 | 0.9998 |
| softsign s=137 | 50 | 0.9846 | 0.9864 | 0.9950 |

### Ranked by mean across seeds (steps 250–299)

| Rank | Activation | mean_tail | seed_gap | verdict |
|---|---|---|---|---|
| 1 | gelu | 0.9997 | 0.0004 | winner |
| 2 | c19 | 0.9987 | 0.0010 | tied with tanh |
| 2 | tanh | 0.9987 | 0.0010 | tied with c19 |
| 4 | softsign | 0.9915 | 0.0139 | clear loser |

---

## Interpretation

**Spread between top-3 is 0.001** — within seed noise. No meaningful difference between GELU, C19, and tanh on a pure-brain trivial task.

**Softsign is the real outlier** at -0.008 mean and high seed variance (0.014). Disqualified.

**Does this change the C19 lock?** No. The architecture probe (Levers 2+3) showed C19 wins on the **full pipeline** (processing + LCX bottleneck): `c19+c19_BN = 94.6%` vs `gelu+gelu_BN = 91.0%`. C19's advantage emerges from interaction with the bottleneck projections, not from the pure brain path.

This probe confirms that on the isolated brain path, all three (GELU / C19 / tanh) are equivalent. The C19 lock remains valid for the full model.

---

## Technical Notes

- **GEM path input width:** `use_lcx=False` → GEM path → `_input_width = num_bits * 2`. Using `num_bits=16` with 8-bit data zero-padded to 16 solves the width mismatch cleanly.
- **Monkey-patch recursion fix:** Capture `_original_c19 = sm.c19_activation` before patching any lambdas to avoid self-referential recursion.
- **Hash LCX path avoided:** `use_lcx=True, lcx_mode='hash'` still does input-time LCX read even at tt=0, contaminating the pure-brain test.

---

## Next Steps (Probe Ladder)

- [x] Level 1: Activation function — DONE (no change to C19 lock)
- [ ] Level 2: Depth sweep {2, 4, 8, 12} — is depth=4 optimal for D=128?
- [ ] Level 3: LR sweep {1e-4, 3e-4, 1e-3, 3e-3} — find optimal lr for the mini harness
- [ ] Level 4: LCX routing knobs (tt=1, warm) — radius, temperature, key_dim
- [ ] Level 5: LCX content (GPU, warm model) — Phase B investigation
