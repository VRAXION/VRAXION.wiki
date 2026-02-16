# Session Log — Feb 14-16, 2026

> **Version progression:** v2.10.580 → v3.0.000
> **Branch:** nightly
> **Key outcome:** Diamond Code v3 consolidation, LCX one-HD-level architecture decision, Grafana observability fixes

---

## Feb 14 — VRAM Bugs & Lever Analysis

### VRAM Bug #1: memory_ring not detached between think ticks
- **Impact:** 36x activation spike in VRAM
- **Root cause:** Ring memory tensor carried gradients across think tick iterations
- **Fix:** Added `.detach()` between think ticks in `swarm_model.py`

### VRAM Bug #2: LCX hash write values/keys not detached
- **Impact:** Slow cross-step memory leak in VRAM
- **Root cause:** LCX slot updates retained computation graph references
- **Fix:** Added `.detach()` on LCX write operations

### Think Tick Time Scaling
- At D=64: time ≈ 0.34s × tt + 0.26s (dead linear)
- VRAM scales with tt (not batch) at small D
- tt=20 batch=1 → 591 MB at D=64
- Batch × tt is multiplicative on time (Python for-loop in `_lcx_hash_write`)
- **Conclusion:** High batch + high tt = explosion. Can't have both → progressive schedule.

### Goldilocks Ant v2 Config Locked
- D=4096, depth=6, key_dim=4096, top_k=6, seq_len=62, ring=62
- Later revised to **v4**: D=6180, depth=12, key_dim=618
- VRAM: 10,222 MB (59.5%) at batch=32 tt=1

---

## Feb 15 — AGC Port & Beta Transition

### AGC Ported to Diamond Code
- Adaptive Gradient Clipping from Golden Code → Diamond Code
- Band clamp [0.5, 1.0] for stability (agc_low=0.5, agc_high=1.0)
- AGC OFF bug known: warmup floor clamp at 0.01 → band clamp is workaround

### Alpha → Beta Transition
- Training stable at Alpha (tt=0, lcx=OFF) for ~5600 steps
- Switched to Beta (tt=1, lcx=ON) at step ~5665
- Beta shock: loss jumped from 0.50 → 1.00 (memory introduction disruption)
- Recovery trajectory: 1.00 → 0.91 by step ~5865

### Training Status at Beta
- 6 active memory slots out of 2000 (very concentrated)
- zoom_gate = 0.057 (model barely using memory)
- Top-6 mass = 100% (all writes go to same 6 slots)
- Entropy 23.6% — needs to diversify

---

## Feb 15-16 — Grafana Observability Fixes

### Bug: Dual Metrics in All Stat Panels
- **Symptom:** Every stat panel showed two different values (e.g., Loss: 0.9485 / 0.5315)
- **Root cause:** `effort_name` InfluxDB tag changed from "Reflex" (Alpha) to "Recall" (Beta). Flux auto-groups by all tags → two series per query.
- **Fix:** Added `|> group(columns: ["_field"])` before `aggregateWindow`/`last()` in ALL ~25 panel queries in `diamond-main.json`

### Bug: Control Panel Zombie Instances
- **Symptom:** Control panel kept dying/restarting, "Failed to fetch" in Grafana
- **Root cause:** 3 zombie instances accumulated on port 7777 (PIDs 43604, 25988, 47300). Without `SO_REUSEADDR`, new instances couldn't rebind over TIME_WAIT connections from Grafana's 5-second polling.
- **Fix:** Added `HTTPServer.allow_reuse_address = True` on the class before server instantiation. Killed all zombies.

### Bug: Write Heat All Zeros in Grafana
- **Symptom:** L0_rk00 through L0_rk99 all zero in InfluxDB, despite 12 nonzero heat slots in `lcx_latest.json`
- **Root cause:** Two-layer problem:
  1. InfluxDB had all-zero values
  2. Rank bin calculation used point-sampling (every 20th slot out of 2000), missing all 12 hot slots that fell between samples
- **Fix:** Changed from point-sample to max-pool downsample in `test_swarm_config.py`:
  ```python
  # OLD: _idx = min((_ri * len(_raw_h)) // _N_RANK, len(_raw_h) - 1)
  # NEW: _s, _e = range bounds → _bin_max = max(_raw_h[_s:_e])
  ```
- **Note:** Requires training restart to take effect.

### Bug: LCX Norm Heatmaps Uniformly Bright
- **Symptom:** Value norms and key norms images showed uniform bright yellow
- **Root cause:** All 2000 slots had similar initialization norms (401-455 range, 12% variation). Key norms ALL exactly 1.0. Only 6 slots actually written to, but all appeared bright.
- **Fix:** Modified `_lcx_to_png` in `control_panel.py`:
  - Added write-heat weighting (unwritten slots dimmed to 15% brightness)
  - Changed to percentile-stretch normalization (p5/p95) for contrast
  - Updated panel labels: "bright = written"

---

## Feb 16 — LCX Architecture Decision

### Critical Conclusion: One HD Level + Grow

**Multi-level zoom hierarchy is dead.** Replaced by single high-resolution level with growth.

**Why:**
- SimHash bucketing makes even 100K+ slots efficient (~512 searched per query regardless of total size)
- No parent-child pointer overhead
- Simpler gradient flow
- `resize_lcx()` (swarm_model.py:1787) already implements live growth

**What this means:**
- The Goldilocks Ant v2 plan (5 levels [256, 1024, 4096, 16384, 32768]) is **superseded**
- Current run correctly uses 1 level with 2000 slots
- Growth path: 2K → 10K → 50K → 100K+ as needed
- Routing layers (lcx_route_query, zoom_gate, write_gate) are level-agnostic — resizing doesn't need retraining
- Think ticks still matter: more tt = more read/write cycles on the SAME level = deeper iterative retrieval

**What still works from the old plan:**
- Progressive training stages (Alpha → Zeta) — unchanged
- Effort tiers and batch/tt tradeoff — unchanged
- num_bits expansion (8 → 62 → 618) — unchanged
- Golden Ratio Fractal Stack — unchanged

### `add_lcx_level()` — Not Needed But Trivial
- Would be ~10 lines of code if ever needed
- Routing layers are shared across levels, so new levels work immediately
- Lazy allocation means unused levels don't consume VRAM
- Low priority: one HD level with hash bucketing is sufficient

---

## Files Modified This Sprint

| File | Changes |
|------|---------|
| `diamond-main.json` | ~25 query fixes (group by _field), label fixes, norm panel improvements |
| `control_panel.py` | allow_reuse_address, improved _lcx_to_png (write-heat weighting + p5/p95) |
| `test_swarm_config.py` | Max-pool downsample for write heat rank bins |
| `swarm_model.py` | VRAM bug fixes (memory_ring detach, LCX hash write detach) |
| `influx_writer.py` | Telemetry improvements |
| `live_controls.py` | Controls plumbing |

---

## Open Items After This Sprint

- [ ] Training restart to pick up write heat max-pool fix
- [ ] Wire `resize_lcx()` into controls.json for live slot expansion
- [ ] Automatic plateau detection for stage advancement
- [ ] num_bits expansion testing (8 → 62)
- [ ] AMP/fp16 probe (potential ~2 GB VRAM savings)
