# GPU Chapter 01 — Capacity Guardrails (ChanWidth=1 / OD1 First)

This page consolidates the current **GPU Chapter #1** engineering work: reproducible, guardrailed GPU measurement **before** broad sweeps.

The theme is simple: **contracts before runs**, and **auditability before scale**.

---

## At a glance

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/gpu_ch1_pipeline.svg?raw=1"
    width="100%"
    alt="GPU Chapter #1 pipeline (ChanWidth=1 / OD1 first)"
  >
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/gpu_ch1_pipeline.svg

---

## Tracking surfaces (Cache → RAM → HDD)

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/cache_ram_hdd.svg?raw=1"
    width="100%"
    alt="Tracking surfaces: Linear cache → Private Archive mirror → Public curated outputs"
  >
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/cache_ram_hdd.svg

Policy notes:
- Linear is the high-velocity workspace (tickets may be deleted manually when Done).
- The Private Archive Project is the durable mirror/backup.
- Public Roadmap/Releases are curated bundles (promotion is manual).

---

## What shipped (foundations)

### Contracts + reproducibility
- **VRA-29**: env lock + run surface decision + env dump tool — PR: https://github.com/Kenessy/VRAXION/pull/10
- **VRA-30**: objective + stability/metrics contract (doc-first) + probe stub — PR: https://github.com/Kenessy/VRAXION/pull/6
- **VRA-31**: workload schema v1 + deterministic `workload_id` + OD1 templates — PR: https://github.com/Kenessy/VRAXION/pull/11

### Measurement harness + VRAM accounting
- **VRA-32**: GPU capacity probe harness (RunDB artifacts, step-time, throughput, VRAM peaks) — PR: https://github.com/Kenessy/VRAXION/pull/16
- **VRA-34**: VRAM budget breakdown v1 (analytic terms + validated vs probe) — PR: https://github.com/Kenessy/VRAXION/pull/21

---

## Core artifacts (repo paths)

### Docs
- Env lock: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/docs/gpu/env_lock_v1.md
- Objective contract: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/docs/gpu/objective_contract_v1.md
- Workload schema: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/docs/gpu/workload_schema_v1.md
- VRAM breakdown: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/docs/gpu/vram_breakdown_v1.md

### Tools
- Probe harness: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/tools/gpu_capacity_probe.py
- Workload ID tool: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/tools/workload_id.py

---

## Quick commands (from repo root)

- Compute an OD1 workload ID:
  - `cd "Golden Draft" && python tools/workload_id.py workloads/od1_real_v1.json --json`
- See probe contract reference:
  - `cd "Golden Draft" && python tools/gpu_capacity_probe_stub.py --help`
- Run a single probe (example):
  - `python "Golden Draft/tools/gpu_capacity_probe.py" --help`

---

## Where this goes next

The next steps in the Chapter #1 pipeline are:
- **VRA-35**: capacity model (predict safe-start + max batch)
- **VRA-36**: OD1 sweep matrix (envelope table across workloads × tiers)
- **VRA-38**: profile promotion (named presets + repro commands)
- **VRA-39**: final guide
- **VRA-28**: epic limiter policy + capacity map consolidation

Public bundle tracker:
- Public Update 2.11: https://github.com/Kenessy/VRAXION/issues/8

