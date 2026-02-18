# Diamond Code v3 Architecture

> **Version:** v3.2.002 (Goldilocks Nano edge model, binary-bits encoding, vectorized data loader)
> **Date:** 2026-02-18
> **Status:** Two-model strategy active — Goldilocks Ant (GPU research) + Goldilocks Nano (CPU edge)
> **Updated:** 2026-02-18 — Added Goldilocks Nano section (31M edge model), binary-bits encoding rationale, two-model strategy

---

## Overview

Diamond Code v3 is the exploration/research codebase for the VRAXION SwarmByteRingModel — a neural architecture with hash-bucketed external memory (LCX), progressive training curriculum, and real-time Grafana observability. Two model configs are active:

**Goldilocks Ant (GPU research model):**
- **101M parameters** (D=6180, depth=12, ring=62)
- **2,000 memory slots** (expandable to 100K+ via `resize_lcx()`)
- **6 effort tiers** (Alpha → Zeta, trading batch size for think depth)
- **8-channel Gray code input** (each channel = 1 byte scalar, 8x data density)

**Goldilocks Nano (CPU edge model):**
- **31.2M parameters** (D=618, depth=62, seq_len=6, num_bits=6184)
- **59.5 MB** fp16 deploy size, **~0.7 GB** RAM at inference
- **CPU-only** — no GPU required. Trains at 1.8s/step on consumer hardware
- **4,638 bytes** context per forward pass + 2,000 LCX slots long-term memory
- Binary-bits encoding: raw bytes decomposed to binary, BCE loss

---

## SwarmByteRingModel

The core model processes byte-level sequences through a ring memory architecture with Fibonacci splitting and learned attention routing.

### Architecture Parameters (Goldilocks Ant v4 — locked)

| Parameter | Value | Notes |
|-----------|-------|-------|
| `D` (embedding_dim) | 6180 | Golden ratio: φ⁻¹ × 10000 |
| `depth` | 12 | Processing layers |
| `ring` | 62 | Ring memory size |
| `seq_len` | 62 | Sequence length |
| `num_bits` | 8 | Phase A (byte-level) |
| `num_beings` | 1 | Single being (no swarm overhead) |
| `key_dim` | 618 | LCX hash key dimension (φ⁻¹ × 1000) |
| `top_k` | 6 | Retrieval candidates (φ⁻¹ × 10) |
| `attention_radius` | 6 | Local attention window |
| `lcx_mode` | "hash" | SimHash bucketed memory |
| `lcx_num_levels` | 1 | Single HD level |
| `lcx_level_slots` | [2000] | Expandable via resize_lcx() |

### Golden Ratio Fractal Stack

Architecture dimensions follow powers of φ⁻¹ = 0.61803...:

| Scale | Calculation | Value | Maps to |
|-------|------------|-------|---------|
| 1 | 0.618 × 10 | 6.18 → 6 | `top_k` |
| 2 | 0.618 × 100 | 61.8 → 62 | `num_bits` phase 2, `ring`, `seq_len` |
| 3 | 0.618 × 1000 | 618 | `key_dim`, `num_bits` phase 3 |
| 4 | 0.618 × 10000 | 6180 | `D` (embedding_dim) |

### Architecture Parameters (Goldilocks Nano — CPU edge model, locked)

| Parameter | Value | Why this value |
|-----------|-------|---------------|
| `D` (embedding_dim) | 618 | Golden ratio: φ⁻¹ × 1000. Largest D that fits CPU BLAS efficiently (~1.8s/step). D=6180 is 5x too slow for CPU. |
| `depth` | 62 | Golden ratio: φ⁻¹ × 100. 62 processing layers add ~28ms each (linear scaling). This is the deepest network that stays under 2s/step on CPU. |
| `seq_len` | 6 | Golden ratio: φ⁻¹ × 10. Short context window by design — the model relies on LCX for anything beyond 4.6 KB. |
| `num_bits` | 6184 | Golden ratio: φ⁻¹ × 10000, padded to nearest ×8. **num_bits is 100% free** — 64 to 6184 bits cost identical step time (only affects IO projection, not the processing loop). This means the model reads 773 bytes per position at zero extra compute cost. |
| `num_beings` | 1 | Single being (no swarm overhead). Multi-being heterogeneous architecture planned but not yet implemented. |
| `key_dim` | 61 | Golden ratio: φ⁻¹ × 100. LCX hash key dimension. |
| `top_k` | 6 | Golden ratio: φ⁻¹ × 10. Number of memory slots retrieved per query. |
| `ring` / `memory_size` | 6 | Matches seq_len. Ring memory holds the full sequence. |
| `attention_radius` | 3 | Half of seq_len. Each position attends to 3 neighbors left and right. |
| `lcx_mode` | "hash" | SimHash bucketed memory. Same architecture as the full model. |
| `lcx_level_slots` | [2000] | Single level, 2000 slots. Expandable via `resize_lcx()`. |
| `num_pointers` | 1 | Single ring pointer (3-pointer competitive attention failed — PF-008). |
| Encoding | Binary bits | Each byte → 8 binary bits (0.0/1.0). BCE loss. 25x more parameter-efficient than byte-token encoding (PF-013). |

**Why every dimension is φ-scaled:** The golden ratio fractal produces self-similar structure across scales. Every component "speaks the same language" — the 10:1 bottleneck squeeze (618→61) mirrors the same ratio at every level. This is not cosmetic: D=618 outperforms D=256 dramatically in learning speed (see PF-014 bench data), suggesting the phi-scaled dimensions create favorable gradient geometry. The mathematical argument remains unproven (see PF-005 open gap), but the empirical result is clear.

### Two-Model Strategy

| | Goldilocks Ant (GPU) | Goldilocks Nano (CPU) |
|---|---|---|
| **Role** | Research model. Maximum capacity for investigating architecture. | Edge deployment target. Smallest model that proves the architecture. |
| **Parameters** | 101M (D=6180, depth=12) | 31.2M (D=618, depth=62) |
| **Hardware** | RTX 4070 Ti SUPER (16 GB VRAM) | Any CPU. No GPU. |
| **Deploy size** | ~200 MB (fp16) | 59.5 MB (fp16) |
| **RAM** | ~8 GB (training) | ~0.7 GB (inference), ~2.1 GB (training fp64) |
| **Step time** | ~7s/step (batch=10, tt=1) | ~1.8s/step (batch=10, tt=1) |
| **Context** | 62 × 8 = 496 bytes + LCX | 6 × 773 = 4,638 bytes + LCX |
| **num_bits** | 8 (Gray code) | 6184 (binary bits) |
| **Strength** | Deep investigation, bigger batch, GPU probes | Proves edge deployment, validates golden ratio at all scales |
| **Weakness** | Can't run on CPU, expensive to iterate | Short seq_len (6), unproven at hard tasks |

**Why two models?** D=6180 is the correct research vehicle — large embedding space allows the model to develop rich internal representations. But D=6180 on CPU takes 8.5s/step at depth=6 and hits NaN at depth=12 (numerical instability). The Nano model (D=618) proves that the same architecture scales down to edge hardware while maintaining the golden ratio self-similarity at every dimension. If the Nano model learns on CPU, the architecture is proven deployable.

### Binary-Bits Encoding (why not Gray code for Nano)

The full model uses Gray code scalar encoding (each byte → 1 scalar in (0,1), 8 bytes per position). The Nano model uses binary-bits encoding (each byte → 8 binary bits, BCE loss). Why?

1. **Parameter efficiency:** Binary-bits requires 25x fewer parameters per accuracy point than byte-token alternatives (PF-013). At 31.2M params, every parameter matters.
2. **Gradient clarity:** Binary predictions (sigmoid + BCE) give clean per-bit gradient signal. Each of the 6,184 output channels has its own independent loss. Gray code scalars require the model to learn a continuous mapping, which is harder with limited capacity.
3. **Width is free:** With binary-bits, `num_bits=6184` costs the same step time as `num_bits=64`. The wider encoding reads 773 bytes per position instead of 8. This is unique to binary-bits — adding channels only changes the IO projection dimensions, not the processing loop depth.
4. **Convergence:** 64-bit binary-bits matches 8-bit accuracy given 500 steps (PF-013 probe). The wider format just needs more steps to converge, but converges to the same accuracy with 8x information throughput.

**Trade-off:** Binary-bits treats each bit independently, losing inter-bit correlation structure. Gray code preserves byte-level correlation (adjacent values differ by 1 bit → nearby scalars). For the research model with larger capacity, Gray code is superior. For the edge model where parameter efficiency dominates, binary-bits wins.

### Data Loader Optimization

The `generate_batch_binary_bits()` function in `traindat_loader.py` was the critical bottleneck for Nano training:

| | Before | After |
|---|---|---|
| **Method** | 4-level nested Python loops (samples × seq × bytes × bits) | NumPy vectorized: `np.frombuffer` → broadcast index → `np.unpackbits` |
| **Time per batch** | 9,306 ms | 2.4 ms |
| **Speedup** | — | **3,837x** |
| **Training step** | ~10s/step | ~1.8s/step |

At `num_bits=6184`, each batch involves 10 samples × 6 positions × 773 bytes × 8 bits = 371,040 iterations in the old Python loop. The vectorized version does the same work in one numpy operation. This optimization is what makes the Nano model trainable on CPU at interactive speed.

### Nano Positioning vs Known Models

| Model | Params | Context | Hardware | Modality | Memory |
|-------|--------|---------|----------|----------|--------|
| GPT-2 Small | 124M | ~4 KB (1024 tokens) | GPU | Text tokens | None |
| TinyLlama | 1.1B | ~8 KB (2048 tokens) | GPU | Text tokens | None |
| phi-1.5 | 1.3B | ~8 KB (2048 tokens) | GPU | Text tokens | None |
| **Goldilocks Nano** | **31.2M** | **4.6 KB + 1.5 MB LCX** | **CPU** | **Raw bytes** | **2000 hash-bucketed slots, live-growable** |

**Unique positioning:** Smallest model that addresses >1 MB of context on CPU-only hardware, processing raw binary data at any modality. No other sub-50M model has expandable long-term hash-bucketed memory with live growth.

**Honest caveats:**
- Nano is in early training (step ~96 as of 2026-02-18). Bit accuracy is still at ~50% baseline (LR warmup phase).
- The D=128 mini-model proved the architecture works (+13.3% accuracy from LCX at tt=1). Full Nano convergence at 31.2M params on trivial task (copy_echo256) is not yet demonstrated.
- This is a byte-level predictor, not a language model. It predicts the next binary chunk, not text tokens.
- seq_len=6 is very short — the model depends entirely on LCX for context beyond 4.6 KB.

---

## LCX Hash Memory

LCX (Latent Context Exchange) is the model's external memory system. It uses SimHash bucketed search for efficient slot retrieval.

### Architecture Decision: One HD Level + Grow

**Supersedes** the earlier Goldilocks Ant v2 plan of 5 hierarchical levels [256, 1024, 4096, 16384, 32768].

**Why one level wins:**
- SimHash bucketing makes even 100K+ slots efficient (~512 searched per query)
- No parent-child pointer overhead
- Simpler gradient flow
- `resize_lcx()` grows the single level live during training

**Growth path:**
1. Start at 2,000 slots (current)
2. Plateau → `resize_lcx(10_000)`
3. Plateau → `resize_lcx(50_000)`
4. Continue as VRAM allows

### How It Works

**Read (`_lcx_flat_read`):**
1. Query vector projected via `lcx_route_query` (Linear D → key_dim)
2. Normalized query hashed via SimHash → bucket ID
3. Cosine similarity search within bucket (~512 slots)
4. Top-K slots retrieved with softmax weighting
5. Weighted sum of values returned as context
6. Modulated by `zoom_gate` (learned sigmoid — "do I need memory?")

**Write (`_lcx_flat_write`):**
1. Write content gated by `lcx_write_gate` (learned sigmoid)
2. Top-K slots found by cosine similarity (no-grad routing)
3. EMA blend: `slot = (1-w) * slot + w * content`
4. Key nudge: `key = normalize((1-0.01) * key + 0.01 * query)`
5. Anti-rut: random weak write to one slot (99% old + 1% new)
6. Heat counter incremented (int16, capped at 32767)

**Key properties:**
- Routing layers (`lcx_route_query`, `zoom_gate`, `write_gate`) are **level-agnostic** — shared across all levels, no per-level learned weights
- New levels/slots work immediately without retraining
- Temperature per level: `2.0 / (1.0 + level)` (deeper = sharper reads)
- Key nudge rate: 0.01 for L0, 0.005 for deeper levels

### resize_lcx() — Live Slot Expansion

Located at `swarm_model.py:1787`. Can be called during training:

```python
model.resize_lcx(50_000)  # grow from 2K to 50K slots
```

- Preserves hottest memories (sorted by heat counter)
- Pads new slots with random keys and zero values
- Rebuilds SimHash planes and bucket indices
- Model weights untouched — no retraining needed
- Can also merge N levels → 1 level (if multi-level ever used)

---

## Progressive Training Strategy

Three curriculum axes, expanded sequentially on plateau.

### Axis 1: Thought Depth (tt × batch schedule)

Trade batch for think_ticks as training plateaus. More think ticks = more read/write cycles on the **same** memory level (iterative retrieval).

| Stage | Name | tt | batch | use_lcx | Notes |
|-------|------|-----|-------|---------|-------|
| 0 | INFANT (Alpha) | 0 | 32 | OFF | Pure brain, no memory |
| 1 | CHILD (Beta) | 1 | 32 | ON | Discovers memory, learns read/write |
| 2 | (Gamma) | 2 | 16 | ON | Deeper iterative retrieval |
| 3 | (Delta) | 4 | 8 | ON | Multi-pass reasoning |
| 4 | (Epsilon) | 8 | 4 | ON | Extended contemplation |
| 5 | (Zeta) | 16 | 2 | ON | Maximum think depth |

VRAM envelope stays roughly constant per phase (halving batch, doubling tt).

### Axis 2: Sensory Width (num_bits expansion)

Only expand AFTER Axis 1 is complete and stable:

| Phase | num_bits | Notes |
|-------|----------|-------|
| A | 8 | Byte-level, focused gradient (current) |
| B | 62 | 2nd golden ratio fractal |
| C | 618 | 3rd golden ratio fractal (final) |

Expansion preserves all brain weights. Only input/output projection layers resize. Cost: 8→618 adds ~5M params (5% of 101M).

### Axis 3: Memory Expansion (slot growth)

Via `resize_lcx()` on plateau. Independent of Axes 1 and 2:

- Start: 2,000 slots
- Grow: 10K → 50K → 100K+ as needed
- VRAM cost: ~47 MB per 10K slots at key_dim=618

### Axis 4: Dreaming Cycles (v3.2.000)

Biological sleep/wake cycle mapped to training. Between waking training steps, the model runs dream events that reorganize memory without the noise of new data.

| Mode | Biological analogue | Gradient | LR | tt | Purpose |
|------|-------------------|----------|----|----|---------|
| Consolidation | Slow-wave sleep (SWS) | OFF (no_grad) | — | 2 | LCX memory reorganization, slot access patterns stabilize |
| Rehearsal | REM sleep | ON | scaled (0.1x) | 2 | Content integration via replayed memory, gradients flow through bottleneck |

- Dream frequency and depth controlled live via `controls.json` (no restart needed)
- Consolidation is zero-risk (no gradient, no weight changes)
- Rehearsal carries gradient risk — deployed only after consolidation is characterized
- First dream event at step 160: loss stable, zoom gate 6x higher in dreams vs waking, LCX norm grows +108/step
- Overhead: ~35s per dream cycle (3 steps at tt=2) on top of ~11s waking step
- Hypotheses: TOT-H014 (consolidation accelerates routing), TOT-H015 (rehearsal accelerates content), TOT-H016 (progressive dream maturation)

---

## Effort Tiers

Real-time switchable via Grafana or controls.json:

| Tier | Greek | Name | tt | lcx | batch | Character |
|------|-------|------|----|-----|-------|-----------|
| Alpha | α | Reflex | 0 | OFF | 10 | Instant reaction |
| Beta | β | Recall | 1 | ON | 10 | Memory access |
| Gamma | γ | Reason | 2 | ON | 5 | Deliberation |
| Delta | δ | Depth | 4 | ON | 3 | Deep reasoning |
| Epsilon | ε | Emergence | 8 | ON | 2 | Extended contemplation |
| Zeta | ζ | Zenith | 16 | ON | 1 | Maximum depth |

---

## Observability Stack

### Grafana + InfluxDB

- **InfluxDB:** localhost:8086, org=vraxion, bucket=diamond
- **Grafana:** Windows service (auto-start), provisioned dashboards
- **Dashboard:** `grafana/dashboards/diamond-main.json`
- **Telemetry writer:** `influx_writer.py` (async, graceful degradation)

**Dashboard:** 66 panels across 8 sections (reorganized v3.0.001):
- **Training overview:** loss, accuracy, eval, bit oracle (4 time series)
- **Stat panels:** step, stage, loss, accuracy, eval acc, byte match, speed
- **Beings & Swarm:** coverage, ensemble benefit, clustering, gate entropy
- **LTCM section:** Score Margin, Write Heat (10x10), Value Norms, Key Norms, Slot Dynamics
- **Ant/Bit Intelligence:** per-bit accuracy breakdown
- **Data Tables:** raw metrics (collapsed)
- **Channel Analysis/Debug:** per-channel diagnostics (collapsed)
- **Training Controls:** bidirectional Business Forms panel (effort tier, data weights, LR, AGC)

### Score Margin (routing quality metric)

Cosine similarity gap between top-K winner and first loser: `score_margin = cos_sim(query, slot_K) - cos_sim(query, slot_K+1)`.

- Implemented in `swarm_model.py`, streamed to InfluxDB as `L0_score_margin` and `L0_score_top1`
- Displayed in Grafana LTCM section as full-size native timeseries chart
- **Trajectory:** 0.013 → 0.151 over ~250 Beta steps (11x improvement)
- **Interpretation:** Higher margin = more confident slot selection. Anti-correlated spikes (margin UP when top-1 DOWN) = input-dependent routing emerging
- Primary Phase A observable — see [[Proven Findings]] PF-006 and PF-009

### Live Control Panel

- **Server:** `tools/control_panel.py` on port 7777
- **Protocol:** HTTP GET/POST ↔ controls.json ↔ training loop
- **Controls:** lr, batch_size, think_ticks, use_lcx, effort tier, data_weights, agc, checkpoint/eval intervals
- **Grafana integration:** Business Forms plugin reads/writes via API

### controls.json

Shared config file read by training loop every step:
```json
{
  "lr": 0.0003,
  "think_ticks": 1,
  "batch_size": 10,
  "use_lcx": true,
  "stage": "BETA",
  "effort": "Beta",
  "effort_name": "Recall",
  "checkpoint_every": 25,
  "eval_every": 5,
  "data_weights": {"echo256.traindat": 1.0, ...},
  "agc_enabled": true,
  "agc_low": 0.5,
  "agc_high": 1.0
}
```

---

## Training Data Pipeline

### .traindat Format

Raw binary format for byte-level training data:
- **No header, no encoding** — pure raw bytes
- Sidecar: `.meta.json` with tier, task, notes

### Gray Code Scalar Encoding (v3.1.000)

Each byte from the corpus is mapped to a scalar in (0, 1) via Gray code ordering:

```
scalar = (GRAY_POSITION[byte_value] + 0.5) / 256.0
```

- Adjacent byte values in Gray code order differ by exactly 1 bit → nearby scalars
- Range: (0.00195, 0.998) — avoids exact 0/1 for BCE compatibility
- Each position reads `num_bits` consecutive bytes (8 bytes per position)
- Input = chunk[0:seq_len], Target = chunk[1:seq_len+1] (shifted by 8 bytes)
- Decode: `byte_value = GRAY_ENCODE[round(scalar * 256 - 0.5)]`
- **8x data density** vs binary encoding (same tensor shape [B, 62, 8])

Previously (v3.0.x): each byte was expanded to 8 binary bits. This limited the model to 1 byte of context per position, causing a 50% eval accuracy ceiling (see [[Proven Findings]] PF-010).

### Data Mixing

- `data_weights` in controls.json controls per-file weight
- `TraindatLoader.update_weights()` applies changes live
- Weight 0 = disabled, positive = active
- Normalize button available via API

### Tasks Available

| File | Task | Difficulty@16 | min_seq | Description |
|------|------|--------------|---------|-------------|
| constant256 | Constant | **Trivial** | 1 | All zeros |
| copy_echo256 | Copy+Echo | **Trivial** | 1 | Each byte repeated 128x |
| echo256 | Echo | Impossible@16 | 32 | 16-byte blocks repeated 8x |
| not256 | NOT | Impossible@16 | 32 | Alternating bitwise negation blocks |
| shift256 | Shift | Impossible@16 | 33 | Rotating 16-byte seed |
| count256 | Count | Impossible@16 | 32 | Incrementing 16-byte counter |
| fib256 | Fibonacci | Impossible@16 | 48 | Fibonacci recurrence (3 blocks needed) |
| add256 | Addition | Impossible@16 | 32 | Byte-level arithmetic |
| denoise256 | Denoise | Impossible@16 | 32 | 10% bit-flip noise correction |
| delay_echo256 | Delay Echo | Impossible@16 | 96 | Echo with 64-byte gap |
| gold_origin_echo | Gold Origin | Impossible@16 | ??? | Sparse echo from Golden Code (no metadata) |

**Autoregressive ceiling (2026-02-18 correction):** The model processes positions causally (`for t in range(T)`) — at position t, only inputs[0:t] are visible. Block-based tasks need 2×block_size minimum seq_len for ANY prediction signal. At seq_len=16, only constant256 and copy_echo256 are solvable. At seq_len=62 (big model), 9/11 tasks become solvable.

---

## File Structure

```
Diamond Code/
├── swarm_model.py          # Core model (3,004 lines)
├── test_swarm_config.py    # Training loop (1,783 lines)
├── live_controls.py        # Controls reader (396 lines)
├── influx_writer.py        # InfluxDB telemetry (~600 lines)
├── traindat_loader.py      # Data loading (~150 lines)
├── diamond_dashboard.py    # Streamlit dashboard (~800 lines)
├── diamond_log_parser.py   # Log parser
├── byte_data.py            # Byte/bit metrics
├── generate_traindat_suite.py  # Data generation
├── run_goldilocks.bat      # Launch script (Ant — GPU)
├── run_nano_golden.bat     # Launch script (Nano — CPU, bat)
├── launch_nano_golden.py   # Launch script (Nano — CPU, Python, avoids shell escaping)
├── grafana/
│   ├── dashboards/
│   │   ├── diamond-main.json      # Main dashboard
│   │   ├── diamond-training.json  # Training dashboard
│   │   └── diamond-showcase.json  # Showcase dashboard
│   ├── provisioning/
│   │   ├── datasources/influxdb.yaml
│   │   └── dashboards/provider.yaml
│   └── start_grafana.bat
├── tools/
│   ├── control_panel.py    # Grafana control panel (81 KB)
│   ├── checkpoint_autopsy.py
│   ├── lcx_forensics.py
│   └── convert_parquet_to_traindat.py
├── data/                   # (gitignored)
│   └── traindat/           # .traindat + .meta.json files
├── checkpoints/            # (gitignored, 4.8-6.2 GB each)
└── logs/                   # (gitignored)
    └── swarm/
        ├── controls.json   # Live control config
        └── lcx_latest.json # LCX memory snapshot
```

---

## Training Status (as of 2026-02-18)

### Binary Encoding Run (completed, archived)

| Field | Value |
|-------|-------|
| Steps | 0 → 6970 (archived as `checkpoint_binary_v1_step6970.pt`) |
| Stage | Beta (tt=1, batch=10-16, lcx=ON) |
| Data mix | echo256 (0.4), delay_echo256 (0.4), not256 (0.2) |
| Eval loss | 0.812-0.816 (locked) |
| Eval bit_acc | 50% (plateau since step ~5865, 1000+ steps) |
| Score Margin | 0.02 → 0.14 (7x routing improvement) |
| Zoom gate | 0.1-1.7% (memory pathway near-closed) |
| Diagnosis | Phase A routing learned, Phase B blocked by binary encoding ceiling |

### Gray Code + Bottleneck + C19 Run (v3.2.000 — active)

| Field | Value |
|-------|-------|
| Encoding | Gray code scalar: 1 byte → 1 scalar in (0, 1) |
| Data density | 8 bytes/position (was 1) — 8x increase |
| Random baseline | 0.39% (was 50%) |
| Loss function | BCE with soft labels (unchanged) |
| Activation | C19 (periodic parabolic wave) — replaced GELU at all 6 sites |
| LCX bottleneck | `Lin(D→618) → C19 → Lin(618→618) → C19 → Lin(618→D) × zoom_gate` at both input + think-tick |
| BN init | Orthogonal, no LayerNorm, no residual, zoom_gate init=0.0 |
| BN params | ~8.4M (2% of model) |
| Dreaming | Consolidation mode active (freq=10, steps=3, tt=2) |
| Checkpoint | Fresh start from step 0, Beta stage |

### Goldilocks Nano Training (v3.2.002 — active, 2026-02-18)

| Field | Value |
|-------|-------|
| Model | D=618, depth=62, seq_len=6, num_bits=6184, 31.2M params |
| Encoding | Binary bits (per-bit {0, 1}, BCE loss) |
| Task | copy_echo256 (trivial — proving architecture learns before graduating) |
| Steps | ~96 (running, target 1M) |
| Loss | 1.28 → 1.00 (improving, LR warmup completing at step 100) |
| Bit_acc | ~50% (baseline — still in warmup) |
| LCX | 2000 slots, norm growing (42K → 49K), 18/2000 hot slots |
| Device | CPU fp64, ~1.8s/step (was 10s before data loader fix) |
| Effort | Beta (tt=1, batch=10, lcx=ON) |
| Launcher | `launch_nano_golden.py` (Python subprocess, avoids shell escaping) |
| Next action | Monitor through warmup completion, track bit_acc breakout above 50% |

**Key optimization:** Data loader vectorization (`generate_batch_binary_bits` in `traindat_loader.py`) — 3,837x speedup (9.3s → 2.4ms per batch). Without this fix, training was impractical at num_bits=6184.

### D=128 Mini Goldilocks Run (validation — completed, 2026-02-18)

| Field | Value |
|-------|-------|
| Model | D=128, depth=4, ring=16, seq_len=16, 60K params |
| Encoding | Binary bits (per-bit {0, 1}) |
| Task | copy_echo256 (trivial) — switched from echo256 after autoregressive ceiling discovered |
| Steps | ~1944 |
| Loss | 1.08 → 0.81 (improving) |
| Bit_acc | 70% by step 30 (rising fast, architecture proven) |
| LCX | 100 slots, ~1830 allocated (near saturation) |
| Device | CPU fp64, 1.5-1.6 s/step |
| Outcome | Architecture proven at mini scale. Graduated to full Nano config. |

**Diagnosis:** Loss improvement with zero accuracy gain = task physically unsolvable at seq_len=16. Not an architecture problem. See [[Proven Findings]] PF-012.

### Two-Phase Learning Pattern

Memory learning follows "address before content" — see [[Proven Findings]] PF-006:
1. **Phase A (routing/WHERE):** Model learns which slots to read/write. Observable: Score Margin climbing.
2. **Phase B (content/WHAT):** Model learns to use retrieved content for prediction. Observable: eval accuracy climbing.

Phase A must stabilize before Phase B begins. With Gray code encoding, each position now carries 8x more data, which should enable Phase B content integration.

---

## Known Issues & Open Questions

1. **AGC OFF bug:** `agc.py` warmup floor clamp locks scale at 0.01 when disabled. Band clamp [0.5, 1.0] workaround in place. Not blocking (AGC band-clamped in current run).
2. **Dreaming efficacy:** Consolidation dreaming launched (step 160+) but not yet characterized. Does it accelerate Score Margin? (TOT-H014) Rehearsal dreaming not yet tested (TOT-H015).
3. **Bottleneck GPU validation:** Design proven on mini-model (D=128, +13.3% bit_acc at tt=1). Full model (D=6180) training is in progress — production validation pending.
4. **No automatic plateau detection:** Stage advancement is manual (via Grafana controls).
5. **num_bits expansion:** Not yet tested beyond phase A (8-bit).
6. **Memory growth:** `resize_lcx()` not yet triggered during live training.

---

## Design Principles (carried from v0/v1)

These principles predate Diamond Code but remain active in the LCX architecture:

**Three Laws** (architecture breaks if violated):
1. **Stable semantics under growth** — slot IDs keep meaning across `resize_lcx()`. Growing from 2K → 50K slots preserves hot memories; routing layers are level-agnostic.
2. **Bounded global bandwidth** — single hash level with SimHash bucketing avoids O(N*D) global concat. ~512 slots searched per query regardless of total count.
3. **Multi-resolution capacity** — depth expansion via progressive training (Axis 1→2→3) scales content, not just addresses.

**Minimal disruption under change** — `resize_lcx()` preserves hottest memories, pads new slots, rebuilds hash planes. Model weights untouched. No retraining needed. This is the LCX equivalent of "only a small fraction of keys move on membership change."

**Diagnostic taxonomy** (reframed for LCX):
- **Aliasing** → high SimHash bucket collision rate → increase `key_dim` or add another level
- **Hotspot** → write heat skewed to few slots → input structure not yet learned, or slots over-specialized
- **Routing collapse** → zoom_gate << 0.5 → model has given up on memory pathway; Score Margin near zero

> *Historical note: These principles originated in [[Chapter 02 - Architecture Overview]] (three laws) and [[Chapter 03 - Static Keyspace and router_map]] (minimal disruption, diagnostic taxonomy). Both pages archived 2026-02-17.*

---

## Related Work & Landscape

VRAXION sits at the intersection of several active research threads. This section positions the architecture against published work (2020-2026) to clarify what is shared, what is novel, and what remains unproven.

**One-line positioning:** VRAXION is a memory-augmented looped transformer that learns reasoning mechanisms through iterative memory refinement, with interpretability built into the architecture rather than retrofitted.

### External Memory (LCX lineage)

LCX descends from the Neural Turing Machine / Differentiable Neural Computer lineage (Graves et al., 2014, 2016) but diverges in addressing, gradient handling, and growth strategy.

| System | Addressing | Gradient | Integration | Scale |
|--------|-----------|----------|-------------|-------|
| NTM / DNC (2014/2016) | Content + location, differentiable | Full | Controller output | Fixed |
| Memorizing Transformers (Wu et al., ICLR 2022) | kNN lookup | Non-differentiable | Cross-attention | 262K tokens |
| RETRO (Borgeaud et al., 2022) | Frozen BERT retriever | Non-differentiable | Chunked cross-attention | 2T token datastore |
| Infini-attention (Google, 2024) | Compressive, linear | Full | Scalar sigmoid gate | Unbounded (compressive) |
| Titans (Google Research, 2025) | Learned neural memory | Full | Three-component (short/long/persistent) | 2M+ tokens |
| LM2 (ICLR 2025) | Cross-attention + gates | Full | Input/forget/output gates | Long-context QA |
| **VRAXION LCX** | **SimHash bucketed** | **Hybrid (read: differentiable via bottleneck; write: detached)** | **Bottleneck projection + zoom gate** | **2K-100K+ slots, live growable** |

**Key differentiators:**
- **SimHash bucketing** gives O(1) amortized lookup with ~512 slots searched per query regardless of total memory size. No published memory system uses hash-bucketed addressing with online resize.
- **Hybrid gradient strategy** (differentiable reads through bottleneck, detached writes) is a pragmatic middle ground. Closest analog: Memorizing Transformers (fully non-differentiable) and LM2 (fully differentiable).
- **Live growth** via `resize_lcx()` preserves hottest memories while expanding capacity. No retraining needed — routing layers are level-agnostic.

**References:**
- Graves et al. (2014). Neural Turing Machines. [arXiv:1410.5401](https://arxiv.org/abs/1410.5401)
- Wu et al. (2022). Memorizing Transformers. [arXiv:2203.08913](https://arxiv.org/abs/2203.08913)
- Borgeaud et al. (2022). RETRO: Improving Language Models by Retrieving from Trillions of Tokens. [arXiv:2112.04426](https://arxiv.org/abs/2112.04426)
- Munkhdalai et al. (2024). Infini-attention. [arXiv:2404.07143](https://arxiv.org/abs/2404.07143)
- Behrouz et al. (2025). Titans: Learning to Memorize at Test Time. [arXiv:2501.00663](https://arxiv.org/abs/2501.00663)
- Verma et al. (2025). LM2: Large Memory Models. [arXiv:2502.06049](https://arxiv.org/abs/2502.06049)
- Memory-Augmented Transformers Survey (2025). [arXiv:2508.10824](https://arxiv.org/abs/2508.10824)

### Periodic Activations (C19 lineage)

C19 is a piecewise parabolic periodic activation with linear tails beyond ±6π. Most periodic activation research targets implicit neural representations (INRs) or physics-informed networks. VRAXION's use in transformer processing layers is a distinct application domain.

| Activation | Formula | Domain | Tails |
|-----------|---------|--------|-------|
| SIREN (NeurIPS 2020) | sin(ωx) | INRs | Bounded |
| Snake (NeurIPS 2020) | x + sin²(ax)/a | Periodic data | Unbounded (linear growth) |
| GCU (2021) | z·cos(z) | Classification | Unbounded (growing envelope) |
| FINER (CVPR 2024) | sin((|x|+1)x) | INRs | Variable-periodic |
| **VRAXION C19** | **Piecewise parabolic wave, ρ=4.0** | **Transformer + external memory** | **Linear beyond ±6π** |

**Key differentiators:**
- C19 has no published analog as a named activation. Parabolic segments give smoother gradient flow than pure sinusoids.
- Linear tails provide gradient flow at extreme values without spectral ringing (SIREN is bounded, GCU/Snake are unbounded).
- Mini-model probes: C19 90.7% BitAcc vs GELU 86.5% in processing layers; C19+C19 94.6% vs GELU+GELU 91.0% in full pipeline with LCX.
- **Open gap:** No published ablation compares C19 against Snake/GCU in a transformer+memory architecture.

**References:**
- Sitzmann et al. (2020). SIREN: Implicit Neural Representations with Periodic Activation Functions. [NeurIPS 2020](https://www.vincentsitzmann.com/siren/)
- Ziyin et al. (2020). Snake: Neural Networks with Periodic Activations. [NeurIPS 2020](https://proceedings.neurips.cc/paper/2020/file/1160453108d3e537255e9f7b931f4e90-Paper.pdf)
- Noel & Arunkumar (2021). Growing Cosine Unit. [arXiv:2108.12943](https://arxiv.org/abs/2108.12943)
- Liu et al. (2024). FINER: Flexible Spectral-bias Tuning in Implicit Neural Representation. CVPR 2024.

### Looped Reasoning (think-tick lineage)

VRAXION's think-tick mechanism (iterative memory read/write passes) belongs to the family of looped/iterative computation in neural networks. The key distinction: VRAXION applies iterative depth at **training time** over **external memory**, while most published work scales computation at inference time over latent states.

| System | Loop target | When | Memory | Training curriculum |
|--------|-----------|------|--------|-------------------|
| Pause Tokens (Google, ICLR 2024) | Extra computation before output | Inference | Latent state | No |
| COCONUT (Meta, Dec 2024) | Continuous latent thought loops | Inference | Hidden states fed back | No |
| s1 (Jan 2025) | "Wait" tokens for budget forcing | Inference | Token-level CoT | No |
| Reasoning with Latent Thoughts (ICLR 2025) | k-layer transformer looped L times | Both | Latent state | No |
| LoopLM (Oct 2025) | Adaptive loop count | Both | Latent state | Uniform prior for halting |
| **VRAXION think-ticks** | **Iterative passes over LCX memory** | **Training** | **External hash-bucketed memory** | **6-stage progressive curriculum (batch-for-tt tradeoff)** |

**Key differentiators:**
- **Training-time think scaling** with a structured curriculum (Alpha→Zeta) is novel. Published test-time scaling operates at inference.
- **VRAM-constant envelope** by halving batch while doubling tt has no published counterpart.
- **Three-axis progressive curriculum** (thought depth × sensory width × memory capacity) is more structured than any published curriculum framework.
- **Open gap:** VRAXION's tt=2 showed gradient divergence (grad norms 5.5→29) that published latent reasoning work does not report. The memory-loop architecture may face unique stability challenges.

**References:**
- Goyal et al. (2024). Think Before You Speak: Pause Tokens. [arXiv:2310.02226](https://arxiv.org/abs/2310.02226)
- Hao et al. (2024). COCONUT: Training Large Language Models to Reason in a Continuous Latent Space. [arXiv:2412.06769](https://arxiv.org/abs/2412.06769)
- Muennighoff et al. (2025). s1: Simple Test-Time Scaling. [arXiv:2501.19393](https://arxiv.org/abs/2501.19393)
- Li et al. (2025). Reasoning with Latent Thoughts. ICLR 2025. [arXiv:2502.17416](https://arxiv.org/abs/2502.17416)

### Memory Bottleneck (adapter lineage)

The LCX read bottleneck (`D→D/10→C19→D/10→C19→D × zoom_gate`) translates memory-space values into brain-space representations. This is structurally similar to adapter layers and LoRA, but **critically diverges on the residual connection**.

| Module | Architecture | Residual | Activation | Gate |
|--------|-------------|----------|------------|------|
| LoRA (ICLR 2022) | W + BA (rank decomposition) | Yes (additive) | None | None |
| Bottleneck Adapters (2019) | Down → Act → Up | Yes (x + f(x)) | ReLU/GELU | None |
| Infini-attention gate (2024) | Memory output blending | N/A | None | Scalar sigmoid |
| Gated Attention (NeurIPS 2025 Best Paper) | After SDPA output | N/A | None | Query-dependent sparse sigmoid |
| **VRAXION bottleneck** | **D→618→C19→618→C19→D** | **NO (proj(x) only)** | **C19 (periodic)** | **Scalar sigmoid zoom_gate, init=0.0** |

**Key differentiator — no residual:**
- LoRA, adapters, and virtually all bottleneck modules use residual connections (x + f(x)).
- VRAXION probe: residual **kills** learning (-9.4% tail_bit). Full transformation required because memory-space ≠ brain-space.
- This is the single most novel finding with direct contradiction of standard practice. No published analog.

**Additional divergences:**
- Orthogonal init (preserves norms through C19 periodic activation). Xavier hurts -2.4%.
- No LayerNorm in bottleneck path (LN-before -0.4%, LN-after -2.4%).
- Placed at both input-time AND think-tick integration (removing either hurts: input-only -4.2%, think-only -10.4%).
- **Open gap:** Scalar zoom_gate is known to be limited (NeurIPS 2025 best paper showed scalar gates provide "only block-constant monotonic weighting"). Vector gating is a potential upgrade.

**References:**
- Hu et al. (2022). LoRA: Low-Rank Adaptation of Large Language Models. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685)
- Houlsby et al. (2019). Parameter-Efficient Transfer Learning for NLP. ICML 2019.
- Munkhdalai et al. (2024). Infini-attention. [arXiv:2404.07143](https://arxiv.org/abs/2404.07143)
- Qiu et al. (2025). Gated Attention for Large Language Models. NeurIPS 2025 Best Paper. [GitHub](https://github.com/qiuzh20/gated_attention)

### Dreaming Phase (sleep-wake lineage)

VRAXION's dreaming phase maps biological sleep cycles to training: consolidation (SWS analog, no_grad) and rehearsal (REM analog, with gradient). Published sleep-wake training work primarily targets continual learning and catastrophic forgetting. VRAXION uses dreaming for single-task acceleration and memory quality improvement — a different use case.

| System | NREM analog | REM analog | Target | Purpose |
|--------|-----------|-----------|--------|---------|
| PAD (eLife 2022) | Perturbed replay | Adversarial generation (GAN) | Weights | Continual learning |
| WSCL (IEEE TNNLS 2024) | Hippocampal replay | Adversarial dreaming | Weights | Continual learning |
| NeuroDream (2025) | Latent embedding replay | Synthetic simulation | Latent embeddings | 38% less forgetting |
| "Dreaming is All You Need" (2024) | Unsupervised sleep stages | Encoder-decoder reconstruction | Representations | Exploration/precision balance |
| **VRAXION dreaming** | **Consolidation: no_grad LCX reorg at tt=2** | **Rehearsal: gradient at scaled LR, tt=2** | **External memory slots** | **Single-task acceleration** |

**Key differentiators:**
- **Dreams reorganize external memory (LCX slots), not weights or latent embeddings.** No published framework does this.
- **Single-task training acceleration** rather than anti-forgetting across tasks.
- **Higher tt during dreams** maps to hippocampal replay at 5-20x compression speed (biological SWS property).
- **Progressive dream maturation** (TOT-H016): dream depth/duration increases with training maturity, mirroring biological sleep architecture development (infant→adult).
- **Open gap:** Consolidation dreaming not yet characterized for effectiveness (TOT-H014 pending). Published frameworks report quantitative gains (NeuroDream: 38% forgetting reduction). VRAXION needs comparable evidence.

**References:**
- Deperrois et al. (2022). Learning Cortical Representations Through Perturbed and Adversarial Dreaming. [eLife](https://elifesciences.org/articles/76384)
- Tadros et al. (2022). Sleep-like Unsupervised Replay Reduces Catastrophic Forgetting. [Nature Communications](https://www.nature.com/articles/s41467-022-34938-7)
- Carta et al. (2024). Wake-Sleep Consolidated Learning. [arXiv:2401.08623](https://arxiv.org/abs/2401.08623)
- "Dreaming is All You Need" (2024). [arXiv:2409.01633](https://arxiv.org/abs/2409.01633)
- Tutuncuoglu (2025). NeuroDream. [SSRN 5377250](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5377250)

### Scaling Philosophy

VRAXION's "Resolution over Reshuffling" principle — grow capacity via local refinement at deterministic boundaries — aligns with recent theoretical work on resolution-limited scaling.

| Theory | Key insight | VRAXION connection |
|--------|-----------|-------------------|
| Chinchilla scaling (Hoffmann et al., 2022) | Optimal parameter:data ratio | Baseline — VRAXION grows capacity via memory, not parameter count |
| Resolution-Limited Scaling (Michaud et al., PNAS 2024) | Two regimes: variance-limited vs resolution-limited | VRAXION operates in resolution-limited regime — more memory resolution, not more parameters |
| Fractal Training Boundaries (Sohl-Dickstein, 2024) | Trainability boundary is fractal across 10+ decades | Validates sensitivity to hyperparameters at boundaries |
| Multifractal Loss Landscapes (Nature Comms 2025) | Loss landscapes as multifractal structures | Theoretical context for VRAXION's golden ratio dimension choices |

**Golden ratio fractal stack:** Using φ⁻¹ to derive self-similar dimensions (6, 62, 618, 6180) has no published precedent as an architectural scaling principle. GRaNN (Springer 2022) uses golden ratio for layer sizing in conventional classifiers, but not as a fractal constant unifying an entire architecture. Published work on golden ratio in neural oscillations (frequency organization at φ harmonics) provides suggestive biological support.

**Open gap:** The golden ratio stack lacks theoretical justification beyond empirical trainability. VRAXION would benefit from a mathematical argument for why φ-scaled dimensions produce better learning dynamics than arbitrary choices.

**References:**
- Hoffmann et al. (2022). Training Compute-Optimal Large Language Models.
- Michaud et al. (2024). The Quantization Model of Neural Scaling. [PNAS](https://www.pnas.org/doi/10.1073/pnas.2311878121)
- Sohl-Dickstein (2024). Boundary of Neural Network Trainability is Fractal. [arXiv:2402.06184](https://arxiv.org/abs/2402.06184)
- Multifractal Analysis of Loss Landscapes (2025). [Nature Communications](https://www.nature.com/articles/s41467-025-58532-9)

### Positioning vs. Reasoning Systems (o1, R1, Gemini)

VRAXION bets on a fundamentally different approach to reasoning than the dominant paradigm:

| Aspect | o1/o3/R1/Gemini | VRAXION |
|--------|----------------|---------|
| Reasoning location | Token-space (explicit chain-of-thought) | Latent space + external memory |
| Training signal | RL + reward models | Standard loss (BCE) |
| Memory | Implicit (in weights) | Explicit (LCX hash-bucketed slots) |
| Scale | 100B+ parameters | 424M parameters |
| Interpretability | Post-hoc (Anthropic circuit tracing) | By design (Score Margin, write heat, zoom gate telemetry) |

VRAXION does not compete on scale or benchmarks. The bet is that learning **the mechanism that generates logic** — observable through instrumented internal paths — will produce more reliable reasoning under pressure (noise, longer contexts, resets) than scaling explicit chain-of-thought.

**References:**
- OpenAI (2024). Learning to Reason with LLMs. [openai.com](https://openai.com/index/learning-to-reason-with-llms/)
- DeepSeek (2025). DeepSeek-R1. [arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
- Anthropic (2025). On the Biology of a Large Language Model — Attribution Graphs. [transformer-circuits.pub](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)

### Predictive Coding & Iterative Inference

Predictive Coding (PC) posits that the brain minimizes prediction error through iterative local computation — higher layers predict lower layers, and only mismatches propagate. This framework (Rao & Ballard 1999, formalized as the Free Energy Principle by Friston 2005) argues that biological learning cannot use backpropagation's global error signal and frozen forward/backward phases; instead, neurons perform local updates that settle into energy minima.

VRAXION was not designed from PC theory, but several architectural choices independently converge on PC principles:

| PC Principle | VRAXION Analog | Structural Match |
|---|---|---|
| Iterative relaxation (network settles to minimize energy) | Think-ticks (tt=1→16, repeated refinement on same input) | Strong — both iterate to convergence, not single-pass |
| Local computation (no global controller) | Detached LCX writes (no_grad), zoom_gate as local decision | Strong — memory interface operates without global backprop signal |
| Error neurons (separate population encoding prediction vs reality) | Bottleneck projection (D→618→C19→618→C19→D translates between memory-space and brain-space) | Medium — bottleneck acts as translator, not explicit error computation |
| Full prediction, not correction | No-residual bottleneck (Lever 9: proj(x) only, NOT x+proj(x)) | Strong — PC predicts the full signal, not a delta. VRAXION's -9.4% from residual confirms full transform is required |
| Generative free-running (freeze weights, let network settle) | Consolidation dreaming (no_grad, LCX reorg, model runs on own output) | Strong — same operation: frozen weights, iterative settling |
| Two-phase operation (settle activity, then update weights) | Address-before-content (PF-006: routing stabilizes THEN content integrates) | Medium — sequential phases, though at training scale not step scale |

**Key theoretical bridge:** Whittington & Bogacz (2017) proved that predictive coding approximates backpropagation when the network converges through sufficient iterations. This provides a formal argument for why think-ticks work: each tt pass through LCX is an iteration toward the energy minimum. More passes = closer to the PC-optimal state, up to the point where the memory content supports it (explaining why tt>1 hurts from random init — iterating on noise amplifies rather than converges).

**Where VRAXION diverges from PC:**
- Core training uses standard backpropagation + Adam optimizer, not PC update rules
- LCX reads are differentiable through the bottleneck (PC would use local error signals only)
- No explicit error neuron population — the bottleneck serves a translation role, not error encoding
- Think-ticks are training-time (curriculum-scheduled), not inference-time settling

**Honest framing:** VRAXION operates as a **hybrid** — standard backprop for core weight updates, but PC-like local dynamics for the memory interface (detached writes, gated reads, iterative refinement). The architecture independently discovered principles that PC advocates: iterative local refinement, full-transform integration (not correction), and sleep-wake consolidation.

**Pedagogical reference:** Artem Kirsanov (2026). "The Brain's Learning Algorithm Isn't Backpropagation." [YouTube](https://www.youtube.com/watch?v=l-OLgbdZ3kk) — accessible introduction to PC's biological motivation, iterative relaxation, and generative capability.

**References:**
- Rao & Ballard (1999). Predictive Coding in the Visual Cortex. [Nature Neuroscience 2:79-87](https://www.nature.com/articles/nn0199_79)
- Friston (2005). A Theory of Cortical Responses. [Philosophical Transactions B](https://doi.org/10.1098/rstb.2005.1622)
- Whittington & Bogacz (2017). An Approximation of the Error Backpropagation Algorithm in a Predictive Coding Network with Local Hebbian Synaptic Plasticity. [Neural Computation 29(5)](https://doi.org/10.1162/NECO_a_00949)
- Millidge et al. (2022). Predictive Coding Approximates Backprop Along Arbitrary Computation Graphs. [NeurIPS 2022](https://arxiv.org/abs/2006.04182)
- Salvatori et al. (2023). Brain-Inspired Computational Intelligence via Predictive Coding. [arXiv:2308.07870](https://arxiv.org/abs/2308.07870)

---

## Related Wiki Pages

- [[Engineering]] — Capacity guardrails, evaluation doctrine, failure taxonomy, telemetry principles
- [[Proven Findings]] — Distilled evidence-backed findings (PF-001 through PF-014)
- [[Theory-of-Thought]] — Hypothesis tracking (TOT-H### format, includes H014-H016 dreaming hypotheses)
- [[Session-Log---Feb-2026-Sprint]] — 34 sessions (Feb 8-10, 2026)
- [[Session-Log-Feb-14-16-2026]] — VRAM fixes, Grafana, LCX architecture, Score Margin, training experiments
- [[Session-Log-Feb-17-2026]] — LCX bottleneck probes, C19 swap, GPU validation, all 10 levers locked, dreaming phase
- [[Session-Log-Feb-18-2026]] — Encoding probes, golden ratio CPU bench, Goldilocks Nano launch, data loader optimization
