<!-- HOME_LOCKED_V2 -->

# VRAXION Wiki

[![LOCKED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/locked.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![WIKI](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/wiki.svg)](https://github.com/VRAXION/VRAXION/wiki/_pages) [![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

**Stage:** Theory  
This page is intentionally stable; dynamic status lives in [[Chapter 11 - Roadmap]] / [[Release Notes]] / [[Hypotheses]].

## TLDR

- VRAXION is a research + engineering program focused on repeatable internal mechanisms, not one-shot outputs.
- The scaling rule is **resolution over reshuffling**: keep semantics stable and grow capacity locally.
- Progress is accepted only with explicit objective + fail gates + reproducible artifacts.
- “Thought/consciousness” claims are handled as hypotheses until evidence is reproducible.

> **Epistemic boundary:** Treat claims as **hypothesis** unless backed by telemetry, reproducible configs, and written evaluation criteria.

## Non-negotiables

- Wiki is canonical; pages are self-contained.
- Definitions and contracts come before experiments.
- Evidence is artifact-backed, not narrative-backed.
- Deterministic posture is preferred for comparability and debugging.
- Secrets never belong in docs/issues/PRs/logs.

## Reader map

| Reader | Start here | Outcome |
|---|---|---|
| New reader | [[Chapter 01 - Vision and Scope]] → [[Chapter 02 - Architecture Overview]] | Understand what VRAXION is and what invariants are non-negotiable. |
| Engineer (reproduce) | [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) → [[Chapter 08 - Telemetry (Mitosis Logs)]] → [[Chapter 10 - Failure Modes (Ghost Block)]] | Run reproducible capacity/evaluation with hard fail gates. |
| Contributor | [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1)) → [[Wiki Consolidation - Theory Workbench Hypotheses (v1)]] | Add/update content without creating drift or sprawl. |

## Core pillars (At a glance)

**Use this for:** onboarding and proposal sanity checks.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg" alt="VRAXION at a glance" width="1000" />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:  
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg

Condensed meaning:
- Internal loop/refinement before emission
- Structured compression of high-variance signals
- Opacity risk handled by telemetry + probes + artifact discipline

</details>

## Evidence contract (how we prove progress)

Primary baseline scalar:
- `throughput_samples_per_s = (measure_steps * batch_size) / measure_wall_time_s`

Hard FAIL gates:
- OOM/CUDA error
- NaN/Inf
- Step-time explosion
- Heartbeat stall
- VRAM guard breach

Required artifacts:
- `run_cmd.txt`
- `env.json`
- `metrics.json`
- `summary.md`
- optional `metrics.csv`

Baseline note:
- This scalar is the GPU Chapter 01 baseline; other evaluations must define their own objective + gates + artifacts.

## Scaling contract (Resolution over reshuffling)

- Keep a fixed-width global coordination interface.
- Grow capacity via local refinement at deterministic boundaries.
- Preserve coordinate semantics under growth and shrink.
- Diagnose aliasing/hotspots/collapse before scaling.

Canonical protocol:
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

## Navigation (everything)

<details>
<summary>Core doctrine (Theory)</summary>

- [[Chapter 01 - Vision and Scope]]
- [[Chapter 02 - Architecture Overview]]
- [[Chapter 03 - Static Keyspace and router_map]]
- [[Chapter 09 - Evaluation (Measurement Doctrine)]]
- [[Chapter 12 - Glossary]]
- [[Provenance - Citation - Zenodo and IP SOP (v1)]]

</details>

<details>
<summary>Protocols + engineering</summary>

- [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1))
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))
- [[Chapter 08 - Telemetry (Mitosis Logs)]]
- [[Chapter 10 - Failure Modes (Ghost Block)]]

</details>

<details>
<summary>Consolidation line + exploratory surfaces</summary>

- [[Wiki Consolidation - Theory Workbench Hypotheses (v1)]]
- [[Workbench - Consolidation Queue (v1)]]
- [[Hypotheses]]
- [[Theory of Thought]]
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]

</details>

<details>
<summary>Public surfaces</summary>

- Pages: https://vraxion.github.io/VRAXION/
- Repo: https://github.com/VRAXION/VRAXION
- Wiki index: https://github.com/VRAXION/VRAXION/wiki/_pages
- Roadmap: https://github.com/orgs/VRAXION/projects/4
- Releases: https://github.com/VRAXION/VRAXION/releases
- Issues: https://github.com/VRAXION/VRAXION/issues
- Discussions: https://github.com/VRAXION/VRAXION/discussions

</details>
