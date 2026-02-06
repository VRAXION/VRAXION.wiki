# Chapter 10 - Failure Modes (Ghost Block)

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![FAIL GATES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/fail_gates.svg) ![TELEMETRY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/telemetry.svg)

**Stage:** Theory

This page collects failure signatures that invalidate a run and the minimum response discipline: **capture artifacts, label the failure, and only then iterate.**

“Ghost Block” is shorthand for the class of failures where a run *looks* like it is still alive (or silently stopped) but is no longer producing valid progress.

---

## Hard FAIL gates (baseline contract)

These gates are intentionally strict: if any trigger, the run is **FAIL**.

- **OOM / CUDA errors**
- **NaN/Inf** in tracked metrics
- **Step-time explosion** (tail latency blow-up)
- **Heartbeat stall** (no progress for a defined wall-time window after warmup)
- **VRAM guard breach** (reserved VRAM too close to total VRAM)

Canonical definition (v1) is mirrored in:
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

---

## Common symptoms → likely causes (non-exhaustive)

- **Step-time explosion**
  - VRAM paging / oversubscription
  - synchronization traps (frequent `.item()`, per-step `synchronize`, heavy per-step logging)
  - thermal/background contention (clocks drop)

- **Heartbeat stall**
  - driver reset / TDR (especially on WDDM)
  - deadlock in data loading or logging pipeline
  - blocking I/O to slow disk/network path

- **NaN/Inf**
  - overflow/underflow from unstable ops or extreme gradients
  - learning-rate / optimizer instability
  - mixed-precision edge cases

---

## Response discipline (what to do when a run fails)

1) Mark the run **FAIL** and preserve the artifacts (`run_cmd.txt`, `env.json`, `metrics.json`, `summary.md`).
2) Write the **failure gate** that triggered (do not hand-wave).
3) Only then propose the next change as a small A/B (single variable) with expected observable effects.

---

## Next (if expanding the taxonomy)

If you want to add a compact taxonomy table or a standard triage checklist, track it via the workbench:
- [[Workbench - Consolidation Queue (v1)]]
