# VRAXION Wiki

A research + engineering track focused on **recurrent mechanisms**, **stability-first iteration**, and **instrumentation** that makes results auditable.

> **Epistemic boundary:** Treat claims as **hypothesis** unless backed by telemetry, reproducible configs, and written evaluation criteria.

## Quick links (start here)

- **Pages (public landing):** https://kenessy.github.io/VRAXION/
- **Repository (code):** https://github.com/Kenessy/VRAXION
- **Roadmap (public board):** https://github.com/users/Kenessy/projects/4
- **Releases (public proof of shipped work):** https://github.com/Kenessy/VRAXION/releases
- **Wiki index (all pages):** https://github.com/Kenessy/VRAXION/wiki/_pages
- **Wiki policy (canonical docs):** [[Wiki-Policy---Wiki-Is-Canonical-(v1)|Wiki Policy (Wiki is canonical)]]
- **Scaling protocol (canonical rules):** [[Scaling-Protocol---Resolution-Over-Reshuffling-(v1)|Scaling Protocol (Resolution over Reshuffling)]]
- **Hypotheses (triage + probe status):** [[Hypotheses]]
- **GPU Chapter #1 (capacity guardrails):** [[GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)|GPU Chapter 01: Capacity Guardrails (ChanWidth=1)]]
- **License (PolyForm Noncommercial 1.0.0):** https://github.com/Kenessy/VRAXION/blob/main/LICENSE

## Project status and version cadence

VRAXION uses **MAJOR.MINOR.BUILD** as a cadence tracker:

- **BUILD** increments on every merged “ticket completion” PR (fast/beta cadence).
- **MINOR** increments only for curated public updates (BUILD unchanged).
- **MAJOR** increments only for lifetime milestones.

**Current tracker (from `VERSION.json`): 2.10.577**  
Implementation reference (optional): https://github.com/Kenessy/VRAXION/blob/main/VERSION.json

## Repo structure

This repository has two curated targets:

- **Golden Code/** — end-user (runtime) library surface
- **Golden Draft/** — production-quality tools, tests, harnesses, and engineering work

If you want to *run or reproduce experiments*, start in **Golden Draft/** and follow the repo README:
https://github.com/Kenessy/VRAXION/blob/main/README.md

Wiki-first note:
- The Wiki is intended to be self-contained for narrative/protocols/onboarding.
- Repo docs are implementation artifacts (useful, but not required to understand VRAXION).

## Diagrams: SVG rendering note

GitHub generally displays SVGs, but **some browsers (notably Firefox) may fail to render SVGs on GitHub**.  
If a diagram appears blank, use the “Open SVG” link under it.

## At a glance

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/At_a_glance.svg?raw=1"
    alt="VRAXION at-a-glance diagram (SVG): three pillars (recurrence, entropy reduction, opacity risk)"
    width="1000"
  />
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/At_a_glance.svg

Text summary (fallback):
- **Recursive latent refinement:** iterate an internal state-update loop before token emission, so depth can accumulate without growing the context window.
- **Topological entropy reduction:** map high-variance signals into sparse/discrete structure to bias computation toward stable paths.
- **Inherent opacity risk:** non-token computation is harder to audit; mitigate with telemetry, probes, and artifact-backed evaluation.

## Auto-Annealing (conceptual)

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/auto_annealing.svg?raw=1"
    alt="Auto-Annealing diagram (SVG)"
    width="1000"
  />
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/auto_annealing.svg

**Interpretation rule:** This diagram is an intuition aid. Do not treat it as a guarantee of any specific precision ladder or numeric “entropy” values unless backed by published metrics and reproducible runs.

## Engineering milestones and planned features

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/vraxion_phases.svg?raw=1"
    alt="VRAXION engineering milestones diagram (SVG), including SWARM as planned"
    width="1000"
  />
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/vraxion_phases.svg

**SWARM is a planned milestone** (multi-agent protocol / distributed reasoning).  
For the current roadmap, see: https://github.com/users/Kenessy/projects/4

## Evidence and reproducibility

If you want to evaluate VRAXION seriously (engineer/researcher lens), start here:

**GPU Objective + Stability/Metrics Contract v1 (mirrored summary)**  

- Primary objective: `throughput_samples_per_s = (measure_steps * batch_size) / measure_wall_time_s`
- Hard FAIL gates: OOM/CUDA errors, NaN/Inf, step-time explosion, heartbeat stall, VRAM guard.
- Required artifacts: `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md` (optional `metrics.csv`).

See the canonical Chapter 1 page for the full mirrored rules:
- [[GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)|GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)]]

<details>
<summary>Implementation reference (optional): objective_contract_v1.md</summary>

https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/docs/gpu/objective_contract_v1.md

</details>

## How to engage

- Use **Issues** for bugs, reproducible failures, and concrete tasks.
- Use **Discussions** for research questions, design reviews, and open problems.

When sharing results, include:
- command/config + seed,
- environment (GPU, driver/CUDA, OS),
- artifacts + stability verdict (PASS/FAIL) + reasons.

## Identity

<p align="center">
  <img
    src="https://github.com/Kenessy/VRAXION/blob/main/docs/assets/vraxion_logo.svg?raw=1"
    alt="VRAXION logo (SVG)"
    width="1000"
  />
</p>

Open SVG: https://github.com/Kenessy/VRAXION/blob/main/docs/assets/vraxion_logo.svg
