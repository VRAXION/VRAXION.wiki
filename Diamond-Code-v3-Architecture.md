# Diamond Code v3 Architecture

> **Version:** v3.2.000 (all 10 bottleneck levers locked, C19 activation, dreaming phase)
> **Date:** 2026-02-17
> **Status:** Training — fresh start with Gray code encoding + LCX bottleneck projection + C19 activation

---

## Overview

Diamond Code v3 is the exploration/research codebase for the VRAXION SwarmByteRingModel — a 101M parameter neural architecture with hash-bucketed external memory (LCX), progressive training curriculum, and real-time Grafana observability.

**Key numbers:**
- **101M parameters** (D=6180, depth=12, ring=62)
- **2,000 memory slots** (expandable to 100K+ via `resize_lcx()`)
- **6 effort tiers** (Alpha → Zeta, trading batch size for think depth)
- **8-channel Gray code input** (each channel = 1 byte scalar, 8x data density)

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

| File | Task | Description |
|------|------|-------------|
| echo256 | Echo | Copy input to output |
| copy_echo256 | Copy+Echo | Dual echo channels |
| delay_echo256 | Delay Echo | Echo with temporal offset |
| add256 | Addition | Byte-level addition |
| not256 | NOT | Bitwise negation |
| shift256 | Shift | Bit shifting |
| count256 | Count | Sequence counting |
| constant256 | Constant | Constant output |
| denoise256 | Denoise | Noise removal |
| fib256 | Fibonacci | Fibonacci sequence |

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
├── run_goldilocks.bat      # Launch script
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

## Training Status (as of 2026-02-17)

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

## Related Wiki Pages

- [[Engineering]] — Capacity guardrails, evaluation doctrine, failure taxonomy, telemetry principles
- [[Proven Findings]] — Distilled evidence-backed findings (PF-001 through PF-010)
- [[Theory-of-Thought]] — Hypothesis tracking (TOT-H### format, includes H014-H016 dreaming hypotheses)
- [[Session-Log---Feb-2026-Sprint]] — 34 sessions (Feb 8-10, 2026)
- [[Session-Log-Feb-14-16-2026]] — VRAM fixes, Grafana, LCX architecture, Score Margin, training experiments
- [[Session-Log-Feb-17-2026]] — LCX bottleneck probes, C19 swap, GPU validation, all 10 levers locked, dreaming phase
