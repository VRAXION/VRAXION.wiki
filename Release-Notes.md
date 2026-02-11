# Release Notes

![RELEASES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/releases.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/status.svg)

Official public releases are published on GitHub Releases:

- https://github.com/VRAXION/VRAXION/releases

Curated work bundles are tracked as "Public Update" issues:

- https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update

## Upcoming

- Public Update: 2.11 (GPU capacity baseline + stability contract)
  - Issue: https://github.com/VRAXION/VRAXION/issues/8
  - Key PRs:
    - https://github.com/VRAXION/VRAXION/pull/6   (objective + stability contract)
    - https://github.com/VRAXION/VRAXION/pull/10  (env lock + env dump tool)
    - https://github.com/VRAXION/VRAXION/pull/11  (workload schema + IDs + OD1 templates)
    - https://github.com/VRAXION/VRAXION/pull/16  (probe harness)
    - https://github.com/VRAXION/VRAXION/pull/20  (nightmode supervisor watchdog)
    - https://github.com/VRAXION/VRAXION/pull/21  (VRAM budget breakdown doc)
  - Engineering notes: [GPU Chapter 01: Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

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
  - Sprint record: [Diamond Code Sprint](Diamond-Code---Swarm-Intelligence-Sprint-(2026-02-11))

## Published

- (add entries as releases ship)

