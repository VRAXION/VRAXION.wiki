# Session Log — Feb 14-16, 2026

> **Version progression:** v2.10.580 → v3.0.000 → v3.0.001
> **Branch:** nightly → merged to main
> **Key outcome:** Diamond Code v3 consolidation, LCX one-HD-level architecture decision, Grafana observability fixes, dashboard reorganization, Score Margin telemetry, tt=2 experiment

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

## Feb 16 (late) — Dashboard Reorg, Score Margin & tt=2 Experiment

### Dashboard Reorganization (v3.0.001)
- **LTCM section**: Renamed from "L0 Memory", consolidated memory panels with promoted stats from old LCX Memory row
- **Score Margin panel**: Full-size native timeseries chart showing routing quality (cosine similarity gap sK - sK+1)
- **9 vestigial panels deleted**: Max Zoom Level, Zoom Gate, duplicate Slots/Think Ticks/Batch Size/LCX, broken Training State
- **4 new row headers**: Beings & Swarm, Ant/Bit Intelligence, Data Tables (collapsed), Channel Analysis/Debug (collapsed)
- **Duplicate L0 Heatmap removed**: Panel 110 was pointing to same URL as Value Norms (130), space given to Score Margin
- Total: 66 panels (was 74), 31% shorter dashboard
- Migration script: `tools/restructure_dashboard.py`

### Score Margin Telemetry
- New routing quality metric in `swarm_model.py`: cosine similarity gap between top-K winner (sK) and first loser (sK+1)
- Streamed to InfluxDB as `L0_score_margin` and `L0_score_top1`
- **Trajectory**: 0.013 → 0.151 over ~250 Beta steps (11x improvement)
- **Interpretation**: Anti-correlated spikes (margin UP when top-1 DOWN) indicate input-dependent routing emerging
- Margin/top-1 ratio climbed from 4.5% to 53% — routing is differentiating
- This confirms Phase A (routing learning) is succeeding

### tt=2 Experiment (steps 6387-6410) — INCONCLUSIVE
- **Setup**: Changed controls.json think_ticks from 1 to 2, kept batch=10
- **Immediate shock (step 6387)**: loss spiked 0.78 → 1.18, grad norms 4x (5.5 → 21)
- **Gradient norms diverged**: 21 → 25 → 29 over 25 steps (not stabilizing)
- **AGC response**: Clamped to 3.5% passthrough (was 18% at tt=1)
- **Score Margin behavior**: Blue (top-1) jumped UP (second read matches own fresh write), green (margin) crashed 50% then slowly recovered
- **Eval accuracy**: Unchanged at 50% — second memory pass added no generalization
- **Step time**: Increased 50% (7s → 11s)
- **L0 norm**: Rose 695K → 724K (extra writes pumping into memory)
- **VRAM**: Safe — batch=10, tt=2 fits in 16 GB RTX 4070 Ti SUPER
- **Decision**: Reverted to tt=1. Model hasn't learned Phase B (content integration) yet; adding complexity to routing doesn't help until content pathway works.

### Training Plateau Analysis
- Eval bit_acc stuck at 50% since step ~5865 (500+ steps)
- Train loss oscillating 0.70-0.85 (tt=1), 0.92-1.08 (tt=2)
- Two-phase learning identified:
  - **Phase A (routing)**: WHERE to store/retrieve — progressing well (Score Margin climbing)
  - **Phase B (content integration)**: WHAT to do with memories — not yet started
  - This is the "address before content" pattern: routing network must stabilize before read/write values carry useful information

### v3.0.001 Release
- Committed: dashboard reorg, Score Margin telemetry, write heat fix, README update
- Merged nightly → main (fast-forward + conflict resolution with remote main PRs #82, #83)
- Tagged v3.0.001, pushed to GitHub
- Release: https://github.com/VRAXION/VRAXION/releases/tag/v3.0.001
- Cleaned: 5 stale stashes dropped, remote branches pruned, __pycache__ deleted

---

## Files Modified This Sprint

| File | Changes |
|------|---------|
| `diamond-main.json` | ~25 query fixes + full reorganization (66 panels, 8 sections) |
| `control_panel.py` | allow_reuse_address, improved _lcx_to_png (write-heat weighting + p5/p95) |
| `test_swarm_config.py` | Max-pool downsample for write heat rank bins |
| `swarm_model.py` | VRAM bug fixes + Score Margin telemetry (+31 lines) |
| `influx_writer.py` | Score Margin fields (L0_score_margin, L0_score_top1) |
| `live_controls.py` | Controls plumbing |
| `README.md` | Rewritten for v3 architecture (was old RingMemoryModel) |
| `tools/restructure_dashboard.py` | NEW — dashboard migration script |

---

## Feb 16 (late night) — Data Mix Experiment & Jump Gate Blowup

### Data Mix Optimization for Phase B
- **Analysis**: echo256 doesn't need LCX memory (just copy current input). delay_echo256 REQUIRES LCX because the 64-byte gap (4 filler blocks x 16 bytes) exceeds seq_len (62). The model cannot see the echo source in its attention window — it MUST use memory.
- **New mix**: echo256 (0.4) + delay_echo256 (0.4) + not256 (0.2)
- **Rationale**: 40% memory-required + 40% memory-optional + 20% pure-brain = balanced Phase B pressure

### batch=1 Experiment (steps ~6500-6545)
- 3x faster steps (2.3-3.6s vs 7s at batch=10)
- Coverage jumped to 48.4% (higher than batch=10)
- Noisy but stable: grad norms ~12 (steady)
- **Step 6545 hit 100% bit_acc** (all 8 bits correct) — first perfect score on new data mix
- Cluster of 75% hits around same step range

### batch=1 + tt=2 Experiment (steps ~6545-6570) — BLOWUP
- Initially promising: eval loss hit 0.795 (lowest seen)
- **Jump gate catastrophe (steps 6559-6570)**:
  - Loss: 0.91 → 37.8 (42x explosion)
  - Grad norms: 14 → 1778 (127x spike)
  - Jump gate: 0.0003 → 0.998 (model jumping to ring end on every position)
  - L0 norms: 724K → 1.36M (memory pumped with garbage)
- **Root cause**: Single-sample gradient noise at batch=1 pushed jump gate into positive feedback loop
- **AGC saved the weights**: Band clamp limited to 0.06% passthrough, prevented permanent weight destruction
- **Recovery**: Reverted to batch=10 tt=1, model recovered in 3-5 steps (loss 37 → 1.05, jump gate → 0.000)
- Eval loss remained ~0.815 throughout — learned weights intact
- **Finding**: Minimum batch=5 for tt >= 2 experiments. See [[Proven Findings]] PF-008

### Post-Recovery Training (steps 6575-6595)
- Loss trending down: 1.048 → 0.877 (steady recovery)
- L0 norm draining: 918K → 876K (memory garbage washing out)
- Heat slots consolidated from 13 to 9
- Grad norms halved: 15.8 → 7.3 (AGC passthrough rising 6% → 14%)
- Training stable and continuing

---

## Open Items After This Sprint

- [ ] Break 50% eval plateau (Phase B content integration)
- [ ] Wire `resize_lcx()` into controls.json for live slot expansion
- [ ] Automatic plateau detection for stage advancement
- [ ] num_bits expansion testing (8 → 62)
- [ ] AMP/fp16 probe (potential ~2 GB VRAM savings)
- [ ] Grafana: INPUT/OUTPUT visualization panels
