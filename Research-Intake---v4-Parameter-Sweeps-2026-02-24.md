# Research Intake — v4 Parameter Sweeps (2026-02-24)

> **Hidden raw archive page.** This page preserves ticket, hardware, config, and sweep context that is too detailed for canon prose. Use [Timeline & Archive](Timeline-Archive) for chronology and [Validated Findings](Validated-Findings) for promoted results.

**Source:** Empirical sweeps on INSTNCT v4 (echo + delay_echo + denoise tasks)
**Hardware:** RTX 4070 Ti SUPER, 17GB VRAM
**Ticket:** [#106](https://github.com/VRAXION/VRAXION/issues/106)
**Status:** LOCKED — all params validated, config final
**Update 2026-02-26:** Hidden/slot split implemented. See [#108](https://github.com/VRAXION/VRAXION/issues/108) and [Timeline & Archive](Timeline-Archive).

---

## Locked Config

```yaml
model:
  B: 8           # bits per input position (1 byte)
  D: 256         # legacy fallback (used when hidden_dim/slot_dim absent)
  hidden_dim: 4096  # expert brain width (NEW 2026-02-26)
  slot_dim: 32      # ring cell width (NEW 2026-02-26)
  M: 256         # ring buffer slots
  N: 2           # expert count (changed from 6 — 3x faster, ~same loss)
  R: 2           # attention radius
  S: 0.05        # context scale (may need re-tuning at hidden_dim=4096)
  Je: 0.9        # jump probability
  Jw: 0.1        # walk probability
```

> **2026-02-26 update:** `embed_dim` (D) split into `hidden_dim` + `slot_dim`. N reduced from 6 to 2 for speed (3x faster, loss difference <2%). See "Hidden/Slot Split" section below.

---

## 1. Input Width (B)

### B sweep at D=64 (CPU, 200 steps, echo task)
B=2 marginally best (~4%), but byte granularity is practical.

### B sweep at D=256 (GPU, 500 steps, echo task)
| B | D/B ratio | best_loss | converged? |
|---|-----------|-----------|------------|
| **8** | 32× | **0.924** | ✅ yes (step 484) |
| 16 | 16× | 1.159 | ❌ no (step 499) |
| 32 | 8× | 1.298 | ❌ no (step 498) |
| 64 | 4× | 1.755 | ❌ no (step 497) |
| 128 | 2× | ~2.1 | ❌ no |

### B=1 binary probe (CPU, D=256, 200 steps)
| B | samples | best_loss |
|---|---------|-----------|
| 1 | 1016 | 2.896 |
| 2 | 508 | 4.339 |
| 4 | 254 | 1.854 |
| **8** | 127 | **1.643** |

**Hypothesis tested:** "D/B ratio determines optimal B" → **REJECTED.** B=32 at D=256 (8× ratio, same as winning B=8/D=64) scored 1.298 vs B=8's 0.924.

**Hypothesis tested:** "Pure binary (B=1) should be easiest to learn" → **REJECTED.** B=8 wins because echo data is byte-structured. B matches data granularity, not model capacity.

**Decision:** B=8 locked. Input width matches data byte granularity.

---

## 2. Slot Dimension (D)

Swept D = [64, 256, 512, 1024, 2048, 4096] on CUDA.

- All configs fit in VRAM (D=4096 = 6.5GB of 17GB)
- D=256 best loss (0.304)
- D>256 degrades — insufficient training steps, NOT memory
- **Bottleneck: sequential forward loop** (T × N iterations), not VRAM

**Decision:** D=256 locked.

---

## 3. Expert Count (N)

Swept N = [2, 4, 6, 8, 12, 16, 24] at D=256 on CUDA.

- N=6 best (0.2656), N=2 close (0.2708, 3× faster)
- Speed linear with N. N>8 no benefit.

**Decision:** N=6 locked.

---

## 4. Ring Size (M)

### M sweep at D=256, seq=32 (CPU, echo task)
M=32 through M=1024: all ~0.264. **M irrelevant when M ≥ seq_len.**

### M sweep at D=256, seq=64 (CPU, 3 tasks)

| M | echo | delay_echo | denoise |
|---|------|------------|---------|
| 32 | 0.502 | 0.566 | 0.618 |
| 64 | 0.380 | 0.383 | - |
| 128 | 0.282 | 0.303 | - |
| 256 | 0.269 | 0.290 | - |
| 512 | 0.272 | 0.280 | - |

**Key finding:** M matters when seq_len > M (ring overwrites itself). Rule: **M ≥ 2× seq_len.** M=256 covers seq_len up to 128.

**Surprise:** delay_echo ≈ echo difficulty. The 64-byte gap didn't stress ring memory as expected — model learns structural pattern, not explicit recall.

**Decision:** M=256 locked for seq_len ≤ 128. Scale M with seq_len for longer sequences.

---

## Architectural Insights

1. **Sequential loop is THE bottleneck.** `for t in range(T): for i in range(N)` — GPU parallelism wasted. Fix: expert parallelization (batched matmul across N).

2. **B should match data granularity, not model capacity.** Byte data → B=8. If future tasks use different input encodings, B should change to match.

3. **M is cheap (only VRAM) but must cover seq_len.** For the "big AI" with seq=256+, M=512+ needed. Cost: M×D×batch×4 bytes for ring buffer.

4. **VRAM is not the constraint.** D=4096 fits in 17GB. The limit is training throughput — each forward step is sequential.

---

## 5. Hidden/Slot Split (2026-02-26)

**Problem:** Single `embed_dim` controlled both hidden state (brain) and ring slots (memory). Widening the brain also widened the ring, and ring clones scale as T×N×B×M×D during backprop. At D=768: ~12.5 GB for ring alone.

**Solution:** Split into independent dimensions:
- `hidden_dim` (4096) — expert brain width, controls capacity
- `slot_dim` (32) — ring cell width, controls VRAM
- `write_proj`: Linear(hidden_dim → slot_dim) compresses before ring write
- `read_proj`: Linear(slot_dim → hidden_dim) decompresses after ring read

| Config | Params | Ring VRAM |
|---|---|---|
| Old: D=768 | 1.57M | ~12.5 GB |
| **New: hidden=4096, slot=32** | **~2.6M** | **~0.1 GB** |

**Also implemented:** Precompute attention weights — moved kernel computation before T×N loop. 40% speedup, bit-identical outputs.

**Training Run #1 baseline:** D=256, N=6, 528K params. Best: loss 2.108, accuracy 45.5% at step 380. Full data in [#107](https://github.com/VRAXION/VRAXION/issues/107).

**Decision:** hidden_dim=4096, slot_dim=32 locked. N reduced to 2 (from 6) for 3x speed at <2% loss cost.

---

## Code Artifacts

| File | Purpose |
|---|---|
| `v4/sweep_input_width.py` | B sweep (supports --d, --b-values) |
| `v4/sweep_bd_ratio.py` | B/D ratio experiment |
| `v4/sweep_experts.py` | N sweep with verbose logging |
| `v4/sweep_ring_size.py` | M sweep (single task) |
| `v4/sweep_m_delay_echo.py` | Multi-task M sweep (echo/delay_echo/denoise) |
| `v4/vraxion_config.yaml` | Central config (model + data sections) |

---

## Log Files

All sweep outputs preserved in `S:\AI\output\sweeps\`:
- `b_sweep_d256_gpu.txt` — B=[8,16,32,64,128] at D=256, CUDA
- `m_multitask_cpu.txt` — M=[32..512] across 3 tasks, CPU
- `b_binary_probe_cpu.txt` — B=[1,2,4,8] at D=256, CPU
