<!-- ENGINEERING_HUB_V1 -->

# Engineering

[![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Governance) [![ENGINEERING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/engineering.svg)](Engineering) [![PROTOCOL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/protocol.svg)](Governance) [![FAIL GATES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/fail_gates.svg)](Engineering) [![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)](Engineering)

**Stage:** Theory

> The Engineering of the "I"

This page consolidates all engineering discipline: capacity guardrails, evaluation doctrine, failure taxonomy, and telemetry principles. The theme: **contracts before runs, auditability before scale.**

Policy anchor: [[Governance]]

---

## TLDR

- Every run requires an objective, hard fail gates, and a reproducible artifact bundle.
- Capacity guardrails and evaluation doctrine apply to all experiments — probes, sweeps, and training alike.
- Failure modes are first-class findings, not bugs to be quietly fixed.
- Current reference platform: NVIDIA RTX 4070 Ti SUPER (16 GB VRAM).

---

## 1. Capacity Guardrails

### 1.1 Hardware Reference Platform

| Property | Value |
|----------|-------|
| GPU | NVIDIA GeForce RTX 4070 Ti SUPER |
| VRAM | 16 GB GDDR6X (16,376 MB reported by `nvidia-smi`) |
| Driver model | Windows 11 Pro, WDDM |

WDDM note: when reserved VRAM exceeds physical capacity, the driver pages to system RAM, causing multi-second stalls indistinguishable from model bugs. Always check VRAM utilization before debugging step-time anomalies.

### 1.2 Objective Metric (rankable scalar — a single number that enables unambiguous run comparison)

```
throughput_samples_per_s = (measure_steps × batch_size) / measure_wall_time_s
```

Derived (when sequence length is defined):

```
throughput_tokens_per_s = throughput_samples_per_s × seq_len
```

### 1.3 Hard FAIL Gates

Any of the following conditions invalidates a run. No exceptions.

| Gate | Trigger Condition | Default Threshold |
|------|-------------------|-------------------|
| G1: OOM / CUDA error | Any CUDA out-of-memory or driver-level error | — (binary) |
| G2: NaN / Inf | Any NaN or Inf in tracked metrics | — (binary) |
| G3: Step-time explosion | p95(step\_time) > k × median(step\_time) | k = 2.5 |
| G4: Heartbeat stall | No progress for t\_stall after warmup | t\_stall = max(60 s, 10 × median(step\_time)) |
| G5: VRAM guard breach | peak\_vram\_reserved > r × total\_vram | r = 0.92 |

These gates apply to all run types: capacity probes, evaluation sweeps, and training.

### 1.4 Required Artifacts (per-run evidence bundle)

Every run that is treated as evidence MUST produce:

- `run_cmd.txt` — exact command line (including all flags)
- `env.json` — environment snapshot (OS, CUDA/driver, GPU model/VRAM, Python, package versions)
- `metrics.json` — time series + summaries (objective, step-time, VRAM peaks)
- `summary.md` — human verdict (PASS/FAIL) + reasons
- optional: `metrics.csv` (mirrors JSON keys)

<details>
<summary>VRAM budget model</summary>

Dominant empirical dynamic term (OD1 / out\_dim=1 configuration):

```
ring_buf_bytes = B × synth_len × ring_len × slot_dim × bytes_per_elem(precision)
```

Measurement semantics:
- `allocated` is cleaner for fitting slopes; `reserved` is the guardrail metric.
- `overhead = reserved − allocated` captures allocator caching and fragmentation.

Dominant knobs (largest impact first): (1) batch\_size, (2) synth\_len, (3) ring\_len, (4) slot\_dim, (5) precision.

**Field evidence:** VRA-78 ant\_ratio sweep on RTX 4070 Ti SUPER (`vram_total_mb = 16,376`):

| Tier | ring\_len | slot\_dim | batch | peak\_reserved\_mb | ratio |
|------|----------:|----------:|------:|-------------------:|------:|
| small | 2 048 | 256 | 27 | ~14 168 | ~0.865 |
| real | 8 192 | 576 | 3 | ~14 072 | ~0.859 |
| stress | 16 384 | 768 | 1 | ~12 488 | ~0.763 |

All tiers remain well under the 0.92 guardrail. The dominant knobs are batch/synth\_len/ring\_len/slot\_dim; at OD1 (num\_beings=1), being count and routing parameters have negligible VRAM impact.

WDDM caveat: one trace showed `peak_reserved_mb ~ 16718` (reserved > total) — this is driver paging/overcommit accounting. Exclude such points from slope fitting.

</details>

<details>
<summary>Environment lock</summary>

Run surface (v1): Windows native (WDDM). Changing the run surface requires a new env\_lock version and re-baseline.

Stall-risk checklist (rule out before blaming the model):
- WDDM/TDR: long kernels can hang or reset drivers. Mitigate by keeping per-step latency low.
- VRAM oversubscription/paging: step times explode, machine appears frozen. Mitigate by respecting VRAM guard.
- Logging/sync traps: `.item()`, frequent prints, per-step `synchronize` kill throughput.
- Thermal/background contention: GPU clocks drop. Close heavy background applications.

</details>

<details>
<summary>Workload schema</summary>

Key distinction:
- `synth_len` = actual synthetic input length generated (affects VRAM and compute).
- `seq_len` = accounting length used for throughput tokens/sec (may differ intentionally).

Deterministic `workload_id`:
1. Canonicalize JSON (strict keys and types; drop notes/name).
2. Serialize with sorted keys + ASCII.
3. Hash (SHA-256) and prefix: `wl_v1_<12 hex>`.

</details>

---

## 2. Evaluation Doctrine

### 2.1 Budget Modes

Every sweep MUST declare which budget it holds fixed. Mixing budget modes produces confounded conclusions.

- **iso-VRAM:** hold peak VRAM under a fixed cap. Best for GPU capacity envelopes.
- **iso-params:** hold total parameters fixed. Best for comparing architectures or allocations.
- **iso-FLOPs/step:** hold runtime compute per step fixed. Best for efficiency arguments.

Rule: pick exactly one per sweep and state it explicitly in the run summary.

### 2.2 Required Telemetry per Run

At minimum:
- Objective metric (rankable scalar)
- Throughput (samples/s; tokens/s if sequence length is defined)
- Peak VRAM (reserved and allocated) and guardrail threshold used
- Step-time distribution (median + p95)
- Stability gates (PASS/FAIL + which gate triggered)

When routing or experts matter, also log:
- Expert usage distribution (entropy, max-share, active-expert count)
- Overflow/drop metrics if per-expert capacity is enforced

### 2.3 Two Curves: Systems-First, Then Intelligence

Treat evaluation as two curves, in strict order:

1. **Systems curve (fast path):** determine what is runnable and stable under the chosen budget. Metrics: throughput, peak VRAM, step-time tails, FAIL gates.
2. **Quality curve (slow path):** only after systems stability is established, measure task quality under a fixed step budget. Quality metrics MUST be accompanied by the same artifact bundle and stability gates.

Terminology rule: a **systems frontier** (VRAM/speed/gates) is not an **intelligence frontier**. A single synthetic task score is a useful capability proxy, not a general intelligence claim.

### 2.4 Sweep Protocol

- **Coarse sweep:** 1 seed × short steps to map the shape and eliminate dead regions.
- **Confirmation:** rerun the best 2–3 cells with 3–5 seeds, full artifacts, and unchanged budget mode.

If results do not replicate across seeds under the same contract, treat the claim as unconfirmed.

---

## 3. Failure Modes (Ghost Block)

### 3.1 Definition

**Ghost Block:** a class of failures where a run appears alive (step counter advances, heartbeat present) but is no longer producing valid learning progress.

Detection heuristic: loss and accuracy unchanged for a configurable number of consecutive checkpoints (project default: 5) AND heartbeat still active.

### 3.2 Common Symptoms → Likely Causes

| Symptom | Likely Causes |
|---------|---------------|
| Step-time explosion | VRAM paging/oversubscription; synchronization traps (`.item()`, per-step `synchronize`, heavy logging); thermal/background contention |
| Heartbeat stall | Driver reset / TDR (especially on WDDM); deadlock in data loading or logging; blocking I/O to slow disk/network |
| NaN / Inf | Overflow/underflow from extreme gradients; learning-rate or optimizer instability; mixed-precision edge cases |

### 3.3 Response Discipline

1. Mark the run **FAIL** and preserve all artifacts (`run_cmd.txt`, `env.json`, `metrics.json`, `summary.md`).
2. Write the **failure gate** that triggered. Do not hand-wave.
3. Only then propose the next change as a single-variable A/B with explicitly expected observable effects.

---

## 4. Telemetry Principles

### 4.1 What Telemetry Is For

- **Reproducibility:** rerun the same command/config and expect the same envelope of behavior.
- **Debuggability:** know *why* something failed (OOM vs NaN vs step-time stall) without guesswork.
- **Comparability:** evaluate improvements with consistent objectives and artifacts, not narrative claims.

### 4.2 What Good Telemetry Looks Like

- **Deterministic identifiers:** record seeds and stable IDs (e.g., `workload_id`) so runs are comparable.
- **Clear measurement window:** explicitly separate warmup from measurement; report both if needed.
- **Latency envelope:** report median and p95 step-time. Stalls and paging hide in tails.
- **Resource envelope:** report VRAM allocated + reserved peaks, and any guardrail thresholds used.
- **Named failure signatures:** if a run fails, it fails with a named gate and a diagnostic note.

### 4.3 Current Stack

Primary observability: Grafana + InfluxDB (66 panels across 8 dashboard sections).
See [[Diamond Code v3 Architecture]] for dashboard specification and panel layout.

---

## Terminology

Inline definitions for readers unfamiliar with this codebase:

| Term | Definition |
|------|-----------|
| OD1 | Output Dimension 1 — a constrained model configuration used as the capacity benchmarking baseline |
| WDDM | Windows Display Driver Model — GPU driver architecture that can cause paging and overcommit artifacts |
| Ghost Block | Failure class where a run looks alive (heartbeat present) but produces no valid learning progress |
| TDR | Timeout Detection and Recovery — Windows driver mechanism that resets GPU kernels that exceed a timeout |
| SimHash | Locality-sensitive hashing used for LCX memory slot routing (~512 slots searched per query regardless of total count) |

---

## Limitations

- All field evidence — including VRA-78 VRAM anchors — is from a single GPU: NVIDIA RTX 4070 Ti SUPER (16 GB VRAM, WDDM). No Linux, TCC, or multi-GPU validation exists.
- FAIL gate thresholds (k=2.5 step-time ratio, r=0.92 VRAM ratio, 60 s heartbeat) are engineering defaults. They have not been statistically derived or validated across diverse workloads.
- The sweep protocol (coarse + confirmation with 3–5 seeds) follows standard ML practice but no formal power analysis has been performed.
- The two-curve principle (systems-first, then intelligence) is a process discipline, not a formally proven evaluation methodology.
- Telemetry principles describe design intent. The Grafana + InfluxDB stack is the current implementation but is not formally specified in this document.

---

Nav: [[Home]] | [[Diamond Code v3 Architecture]] | [[Governance]]
