# GPU Chapter 01 — Capacity Guardrails (ChanWidth=1 / OD1 First)

![ENGINEERING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/engineering.svg) ![GPU](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/gpu.svg) ![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg) ![FAIL GATES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/fail_gates.svg) ![TELEMETRY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/telemetry.svg)

**Stage:** Theory

This page consolidates the current **GPU Chapter #1** engineering work: reproducible, guardrailed GPU measurement **before** broad sweeps.

The theme is simple: **contracts before runs**, and **auditability before scale**.

Policy anchor (canonical): [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1))

---

## At a glance

This diagram is optional (visual aid). The rest of this page is self-contained.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/gpu_ch1_pipeline.svg"
    width="100%"
    alt="GPU Chapter #1 pipeline (ChanWidth=1 / OD1 first)"
  >
</p>

Open SVG (raw): https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/gpu_ch1_pipeline.svg

---

## Tracking surfaces (Cache → RAM → HDD)

This diagram is optional (visual aid). The policy is described below.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/cache_ram_hdd.svg"
    width="100%"
    alt="Tracking surfaces: Linear cache → Private Archive mirror → Public curated outputs"
  >
</p>

Open SVG (raw): https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/cache_ram_hdd.svg

Policy notes:
- Linear is the high-velocity workspace (tickets may be deleted manually when Done).
- The Private Archive Project is the durable mirror/backup.
- Public Roadmap/Releases are curated bundles (promotion is manual).

---

## What shipped (foundations)

### Contracts + reproducibility
- **VRA-29**: env lock + run surface decision + env dump tool — PR: https://github.com/VRAXION/VRAXION/pull/10
- **VRA-30**: objective + stability/metrics contract (doc-first) + probe stub — PR: https://github.com/VRAXION/VRAXION/pull/6
- **VRA-31**: workload schema v1 + deterministic `workload_id` + OD1 templates — PR: https://github.com/VRAXION/VRAXION/pull/11

### Measurement harness + VRAM accounting
- **VRA-32**: GPU capacity probe harness (RunDB artifacts, step-time, throughput, VRAM peaks) — PR: https://github.com/VRAXION/VRAXION/pull/16
- **VRA-34**: VRAM budget breakdown v1 (analytic terms + validated vs probe) — PR: https://github.com/VRAXION/VRAXION/pull/21

---

## Core contracts (mirrored inline)

These are the minimum rules required to interpret any OD1 / ChanWidth=1 capacity runs.

<details>
<summary>Objective + stability contract (v1): what we optimize, what counts as FAIL</summary>

Primary objective (rankable scalar):
- `throughput_samples_per_s = (measure_steps * batch_size) / measure_wall_time_s`

Derived (optional):
- `throughput_tokens_per_s = throughput_samples_per_s * seq_len`

Hard FAIL gates (any triggers FAIL):
1) OOM / CUDA errors
2) NaN/Inf in tracked metrics
3) Step-time explosion: `p95_step_time_s > 2.5 * median_step_time_s`
4) Heartbeat stall: no progress for `max(60s, 10 * median_step_time_s)` after warmup
5) VRAM guard: `peak_vram_reserved_bytes > 0.92 * total_vram_bytes` (default ratio 0.92)

Required artifacts per run:
- `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md` (and optional `metrics.csv` matching JSON keys)

</details>

---

## Field evidence: VRA-78 ant_ratio sweep biomass (RTX 4070 Ti SUPER)

These are observed peak VRAM **reserved** anchors from VRA-78 ant_ratio runs on RTX 4070 Ti SUPER
(`vram_total_mb = 16376`), to sanity-check the guardrails against real sweep traffic.

| Tier | ring_len | slot_dim | batch | peak_reserved_mb | ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| small | 2048 | 256 | 27 | ~14168 | ~0.865 |
| real | 8192 | 576 | 3 | ~14072 | ~0.859 |
| stress | 16384 | 768 | 1 | ~12488 | ~0.763 |

Interpretation:
- The sweep is well under the default guardrail (`peak_reserved <= 0.92 * total_vram`).
- Heads/expert count barely moves peak reserved in OD1; the dominant knobs remain batch/synth_len/ring_len/slot_dim.

Outlier note (WDDM paging/overcommit regime):
- One trace showed `peak_reserved_mb ~ 16718` with tiny `peak_alloc_mb ~ 25` (reserved > total).
  Treat these points as "paging/driver accounting weirdness" and do not use them to fit slopes.
<details>
<summary>Environment lock (v1): run-surface decision + stall-risk checklist</summary>

Run surface (v1 decision):
- Windows native (WDDM)
- Policy: changing run surface requires a new env_lock version + re-baseline.

Stall-risk checklist (what to rule out before blaming "the model"):
- WDDM/TDR: long kernels can hang/reset drivers. Mitigate by keeping per-step latency low.
- VRAM oversubscription/paging: step times explode, machine feels frozen. Mitigate by respecting VRAM guard and reducing footprint.
- Logging/sync traps: `.item()`, frequent prints, per-step synchronize can kill throughput and cause stalls.
- Thermal/background contention: clocks drop; close heavy background apps.

</details>

<details>
<summary>Workload schema (v1): why seq_len vs synth_len exists + workload_id</summary>

Purpose:
- Prevent silent knob drift across runs by defining strict AntSpec + ColonySpec inputs.

Key distinction:
- `synth_len` = actual synthetic input length generated (affects VRAM/compute).
- `seq_len` = accounting length used for throughput tokens/sec (may differ intentionally).

Stable `workload_id` (concept):
- Canonicalize JSON (strict keys/types; drop notes/name)
- Serialize with sorted keys + ASCII
- Hash (SHA-256) and prefix (e.g. `wl_v1_<12 hex>`)

</details>

<details>
<summary>VRAM breakdown (v1): dominant term + what knobs matter</summary>

Dominant empirical dynamic term (OD1 / out_dim=1):
- `ring_buf_bytes = B * synth_len * ring_len * slot_dim * bytes_per_elem(precision)`

Measurement semantics:
- `allocated` is cleaner for fitting slopes; `reserved` is the guardrail metric.
- `overhead = reserved - allocated` captures allocator caching/fragmentation.

Dominant knobs (largest impact first):
1) `batch_size`
2) `synth_len`
3) `ring_len`
4) `slot_dim`
5) `precision` bytes/elem

WDDM caveat:
- paging/overcommit can create long stalls and make datapoints unsuitable for fitting.

</details>

<details>
<summary>Implementation references (optional evidence links)</summary>

Repo docs (implementation artifacts; not required to read this page):
- env_lock_v1: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/docs/gpu/env_lock_v1.md
- objective_contract_v1: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/docs/gpu/objective_contract_v1.md
- workload_schema_v1: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/docs/gpu/workload_schema_v1.md
- vram_breakdown_v1: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/docs/gpu/vram_breakdown_v1.md

Repo tools:
- probe harness: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/tools/gpu_capacity_probe.py
- workload_id: https://github.com/VRAXION/VRAXION/blob/main/Golden%20Draft/tools/workload_id.py

</details>

---

## Quick commands (from repo root, safe)

- Compute an OD1 workload ID:
  - `cd "Golden Draft" && python tools/workload_id.py workloads/od1_real_v1.json --json`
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
- Public Update 2.11: https://github.com/VRAXION/VRAXION/issues/8

---

## VRA-35 pass-2 verification

<details>
<summary>Strict portability hardening results (2026-02-06)</summary>

- Hardening PR: https://github.com/VRAXION/VRAXION/pull/37
- Merge commit: `bad4333bf2d4d2bab1abee3e81a293e6d739394a`
- Scope: strict runtime VRAM requirement in batch picker + explicit mismatch override warnings.
- Probe harness unchanged: `Golden Draft/tools/gpu_capacity_probe.py` (no edits in PR #37).

Verification commands:
- `python -m unittest discover -s "Golden Draft/tests" -v`
- `python -m compileall "Golden Code" "Golden Draft"`
- `python "Golden Draft/tools/gpu_capacity_pick_batch.py" --ant "Golden Draft/workloads/od1_real_v1.json" --colony "Golden Draft/workloads/od1_real_v1.json" --model "Golden Draft/tools/capacity_model_v1.json"`
- `python "Golden Draft/tools/gpu_capacity_pick_batch.py" --ant "Golden Draft/workloads/od1_real_v1.json" --colony "Golden Draft/workloads/od1_real_v1.json" --model "Golden Draft/tools/capacity_model_v1.json" --total-vram-bytes 17170956288`
- `python "Golden Draft/tools/gpu_capacity_pick_batch.py" --ant "Golden Draft/workloads/od1_real_v1.json" --colony "Golden Draft/workloads/od1_real_v1.json" --model "Golden Draft/tools/capacity_model_v1.json" --total-vram-bytes 1000000`
- `python "Golden Draft/tools/gpu_capacity_pick_batch.py" --ant "Golden Draft/workloads/od1_real_v1.json" --colony "Golden Draft/workloads/od1_real_v1.json" --model "Golden Draft/tools/capacity_model_v1.json" --total-vram-bytes 1000000 --allow-gpu-mismatch`

Observed behavior:
- Missing runtime VRAM: fails fast with explicit error.
- Runtime mismatch without override: fails fast.
- Runtime mismatch with `--allow-gpu-mismatch`: proceeds and prints warnings.
- Full test suite: 136 tests passing after merge.

</details>


