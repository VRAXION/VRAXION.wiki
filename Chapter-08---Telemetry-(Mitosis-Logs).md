# Chapter 08 - Telemetry (Mitosis Logs)

> **Superseded (2026-02-16):** Telemetry is now Grafana + InfluxDB with real-time dashboards (66 panels, 8 sections). See the Observability section in [[Diamond Code v3 Architecture]]. Retained for historical reference.

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![TELEMETRY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/telemetry.svg) ![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)

**Stage:** Theory (legacy)

Telemetry is how VRAXION turns “it worked” into **evidence**. A run is only meaningful if it leaves behind artifacts that let others reproduce it, audit it, and diagnose failures.

This page is a narrative anchor. Concrete “what counts as PASS/FAIL” gates live in the GPU Chapter pages.

---

## What telemetry is for

- **Reproducibility:** rerun the same command/config and expect the same envelope of behavior.
- **Debuggability:** know *why* something failed (OOM vs NaN vs step-time stall) without guesswork.
- **Comparability:** evaluate improvements with consistent objectives and artifacts, not vibes.

---

## Minimum artifacts (baseline expectation)

For any probe / benchmark run that you want to treat as evidence, capture:

- `run_cmd.txt` — the exact command line (including all flags)
- `env.json` — environment snapshot (OS, CUDA/driver, GPU model/VRAM, Python, package versions)
- `metrics.json` — time series + summaries (objective, step-time, VRAM peaks)
- `summary.md` — human verdict (PASS/FAIL) + reasons
- optional: `metrics.csv` (mirrors JSON keys)

These mirror the canonical contract in:
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

---

## What “good telemetry” looks like

- **Deterministic identifiers:** record seeds and stable IDs (e.g. `workload_id`) so two runs can be compared.
- **Clear measurement window:** explicitly separate warmup vs measurement (and report both if needed).
- **Latency envelope:** report median and p95 step-time (stalls and paging often hide in tails).
- **Resource envelope:** report VRAM allocated + reserved peaks, and any guardrail thresholds used.
- **Explicit failure signatures:** if a run fails, it should fail with a *named* gate and a short diagnostic note.

---

## Next (if proposing upgrades)

If you have a telemetry upgrade idea, capture it in the workbench and track execution via Roadmap/Issues:
- [[Workbench - Consolidation Queue (v1)]]
- [[Chapter 11 - Roadmap]]
