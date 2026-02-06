# Chapter 10 - Failure Modes (Ghost Block)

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

## TODO (what belongs here over time)

- A compact “failure taxonomy” table with signatures + mitigations.
- A standard “triage checklist” used before escalating a failure to a deeper hypothesis.
- Links to known root-cause writeups (postmortems) when they exist.

