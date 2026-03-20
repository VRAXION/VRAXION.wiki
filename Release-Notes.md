# Release Notes

![RELEASES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/releases.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/status.svg)

Official public releases are published on GitHub Releases:

- https://github.com/VRAXION/VRAXION/releases

Curated work bundles are tracked as "Public Update" issues:

- https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update

## Upcoming

- **v2.13.0 — Crystal Pruning + Empty-Start Training Pipeline (2026-03-20)**
  - Architecture: [[SWG v4.2 Architecture]] — Self-Wiring Graph, gradient-free
  - BREAKING: Empty-start training replaces random init
  - BREAKING: add_only policy replaces drive-based mutation
  - New method: `crystallize()` — pass-based pruning, zero parameters, removes ~50% dead edges
  - Overnight sweep: 455 trials, 24 configs, V=16/32/64/128
  - Results: V=16 99.7%, V=32 98.9%, V=64 96.7%, V=128 92.4%
  - Grow-crystal cycles: +4.6% on V=64 vs continuous growth
  - Finding: flip harmful, drive harmful, rewire optional
  - Finding: crystal plateau = true local minimum (batch remove 0/35000)
  - Tag: https://github.com/VRAXION/VRAXION/releases/tag/v2.13.0
  - Commits: `f5ece0b`, `4b7c747`

- **v2.12.583 — PassiveIO + Branch Merge (2026-03-15)**
  - PassiveIO architecture: W_in/W_out fixed random projections (+44pp)
  - 3-phase mutation: drive parameter, forced rewire on stale
  - ticks=6 (changed from 8)
  - Save/load .npz persistence
  - Merged 2 Claude Online branches (~60 commits)
  - Tag: v2.12.583

- **v3.3.000 — Codebase Consolidation (2026-02-18)**
  - Deep cleanup: 78 legacy files removed (-14,393 lines), repo ~90 tracked → ~25 tracked
  - Knowledge preserved: all probe/experiment findings → [[Probe Archive v3]] wiki page
  - Removed: 3 legacy models, 14 training scripts, 10 test scripts, 6 debug, 9 diagnose, 5 sweep, 20 misc, 5 analysis docs
  - Added: launch_nano_golden.py, run_d128.bat, VRAXION Control Desk, tools/control_desk.pyw, tools/validate_traindat.py
  - README.md rewritten: dual-model strategy, 14 proven findings, full file inventory
  - .gitignore updated: tools/_archive/, lcx_film/, *.csv, *.bak
  - Local cleanup: old logs → logs/_legacy/, old checkpoints → checkpoints/_archive/, probes → tools/_archive/probes_v3/
  - No breaking changes. Production code unchanged. Active Nano training unaffected.
  - Release: https://github.com/VRAXION/VRAXION/releases/tag/v3.3.000
  - Sprint record: [[Session-Log-Feb-18-2026]]

- Cadence anchor (pre-release): v3.2.002 — Goldilocks Nano (2026-02-18)
  - **Two-model strategy:** Goldilocks Ant (101M, GPU research) + Goldilocks Nano (31.2M, CPU edge)
  - Goldilocks Nano config locked: D=618, depth=62, seq_len=6, num_bits=6184, binary-bits
  - Golden ratio fractal at ALL dimensions (seq=φ×10, depth=φ×100, D=φ×1000, bits=φ×10000)
  - Deploy profile: 59.5 MB fp16, 0.7 GB RAM inference, CPU-only, no GPU
  - Data loader vectorization: 3,837x speedup (9.3s→2.4ms per batch) in `traindat_loader.py`
  - Binary-bits encoding validated: 25x more parameter-efficient than byte-token (PF-013)
  - Context window: 4,638 bytes + 2,000 LCX slots long-term memory
  - Training active: ~1.8s/step on CPU, copy_echo256 task, Beta effort
  - New launcher: `launch_nano_golden.py` (Python subprocess, avoids shell escaping)
  - 3 proven findings: PF-012 (strengthened), PF-013 (binary-bits), PF-014 (nano fractal)
  - Sprint record: [[Session-Log-Feb-18-2026]]

- Cadence anchor (pre-release): v3.2.000 — All 10 levers locked (2026-02-17)
  - Architecture complete: LCX bottleneck `D→618→C19→618→C19→D × zoom_gate`
  - C19 periodic activation replaced GELU at all 6 sites
  - 10 bottleneck levers locked via 8 GPU/CPU probes (see [[Proven Findings]])
  - No-residual finding: `proj(x)` beats `x+proj(x)` by 9.4% — contradicts standard adapter practice
  - Dreaming phase: consolidation + rehearsal modes with live controls
  - Mini model learning proof: +13.3% bit_acc from LCX at tt=1
  - Sprint record: [[Session-Log-Feb-17-2026]]

- Public Update: 2.11 (GPU capacity baseline + stability contract)
  - Issue: https://github.com/VRAXION/VRAXION/issues/8
  - Key PRs:
    - https://github.com/VRAXION/VRAXION/pull/6   (objective + stability contract)
    - https://github.com/VRAXION/VRAXION/pull/10  (env lock + env dump tool)
    - https://github.com/VRAXION/VRAXION/pull/11  (workload schema + IDs + OD1 templates)
    - https://github.com/VRAXION/VRAXION/pull/16  (probe harness)
    - https://github.com/VRAXION/VRAXION/pull/20  (nightmode supervisor watchdog)
    - https://github.com/VRAXION/VRAXION/pull/21  (VRAM budget breakdown doc)
  - Engineering notes: [[Engineering]]

- Cadence anchor (pre-release):
  - https://github.com/VRAXION/VRAXION/releases/tag/v2.10.576

- Cadence anchor (pre-release): v2.10.579
  - 226 tests passing (107 Fibonacci swarm + core suite)
  - 4 validation tests (AGC diagnostic probes)
  - Platinum Code consolidation ~95%
  - Architecture: think_proj (2,820 params), AGC default OFF
  - Sprint record: [Session Log - Feb 2026 Sprint](Session-Log---Feb-2026-Sprint)

- Cadence anchor (pre-release): v2.10.580
  - Diamond Code: N=64 standardized swarm architecture (8-byte I/O)
  - 16 beings, K=8 receptive fields, ring memory coordination
  - sqrt(N) scaling law validated: K = N^(1/2) optimal connectivity
  - Bug fixes: jump gate init (dead being prevention), coverage balancing, bit 62/63 freebie
  - RF4 experiment: bit_acc 57% -> 82%, ensemble_benefit +0.26
  - N=64 experiment: bit_acc 63%, bit_oracle 99.1% (plateaued at step 6050)
  - Dashboard: dynamic bit visualization (heatmap for N>16)
  - 14 experimental training scripts committed (research artifacts)
  - Sprint record: [Diamond Code Sprint](Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11)) (archived)

## Published

- (add entries as releases ship)

