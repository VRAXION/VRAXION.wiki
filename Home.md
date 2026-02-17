<!-- HOME_LOCKED_V2 -->

# VRAXION Wiki

[![LOCKED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/locked.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![WIKI](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/wiki.svg)](https://github.com/VRAXION/VRAXION/wiki/_pages) [![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

**Stage:** Theory  
This page is intentionally stable; dynamic status lives in [[Chapter 11 - Roadmap]] / [[Release Notes]] / [[Hypotheses]].

Use this page as a front door: read the TLDR, then the two contracts, skim the diagrams, and jump via the Reader map. Everything on this page is meant to stay true even as work continues elsewhere.

## TLDR

VRAXION treats “progress” as something you can reproduce: a run has an objective, hard fail gates, and artifacts you can inspect later. The core scaling idea is **resolution over reshuffling**—grow capacity locally without breaking what coordinates mean.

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

VRAXION is easiest to evaluate as a contract between three things:
1) a **repeatable internal loop** (mechanism),  
2) **bounded coordination** (compression/structure), and  
3) **telemetry + artifacts** (so claims are checkable).

If a proposal improves one pillar but weakens another (for example, “it’s faster but we can’t explain regressions”), it’s usually a bad trade unless the evidence contract is explicitly updated.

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

## Mechanism: recursive verification (Recursive refinery)

**Use this for:** explaining the “loop before emission” idea as a concrete operational target (not a sentience claim).

The claim this diagram illustrates is simple: VRAXION aims to produce answers via **looped refinement** rather than one-pass generation. “Better” means the loop converges more reliably under pressure (noise, longer contexts, resets), and we can show it via artifacts.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/recursive_refinery.svg" alt="Recursive refinery" width="1000" />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:  
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/recursive_refinery.svg

Condensed meaning:
- The system runs a loop: propose → verify → refine → stop only on stability criteria.
- “Thought” is treated as a hypothesis about looped reasoning, not a capability claim.

</details>

## Auto-annealing (precision orbits)

**Use this for:** explaining the training philosophy: reach a stable baseline, then apply controlled pressure without violating fail gates.

The diagram is an illustration of the workflow: first get a configuration that is stable and reproducible, then reduce redundancy / cost **in rungs**, keeping only changes that still pass the objective + hard fail gates. The point is to avoid “mysterious wins” that can’t be rerun or explain why they work.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg" alt="Auto-annealing (precision orbits)" width="1000" />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:  
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg

Condensed meaning:
- Start with a stable configuration.
- Increase pressure in controlled rungs.
- Keep only changes that pass objective + stability gates and are reproducible.

</details>

## Milestone map (Engineering phases)

**Use this for:** interpreting the project as a directional phase map. Current status lives in [[Chapter 11 - Roadmap]] / [[Release Notes]].

This is a **directional** map of what has to exist for the system to be credible (contracts, telemetry discipline, guardrails, evaluation, publishing). It is intentionally not a live dashboard; status belongs in Roadmap/Releases so the homepage stays timeless.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg" alt="VRAXION engineering phases (directional map)" width="1000" />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:  
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg

Condensed meaning:
- A directional map of phases; it is not a live status display.
- Use the roadmap board + releases for what is actually current.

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

## Wiki node map

**Use this for:** understanding how the 33 wiki pages connect. Colors indicate knowledge maturity — cyan pages are stable theory, green is the evidence pipeline, magenta is governance, amber is engineering, gold pages update frequently.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/wiki_node_map.svg" alt="VRAXION Wiki — Node Map" width="1000" />
</p>

<details>
<summary>Fallback (if the SVG doesn't render)</summary>

Raw SVG:
https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/wiki_node_map.svg

Clusters:
- **Core Theory** (cyan): Vision & Scope, Diamond Code v3, Glossary
- **Evidence Pipeline** (green): Hypotheses → Theory of Thought → Proven Findings
- **Engineering** (amber): GPU Guardrails, Evaluation, Failure Modes, Telemetry
- **Governance** (magenta): Wiki Policy, Scaling Protocol, Versioning, Provenance/IP, Consolidation
- **Dynamic Surfaces** (gold): Roadmap, Release Notes, Session Logs
- **Workbench** (gray): Consolidation Queue, Templates, Ant Ratio Frontier
- **Legacy** (dim): Ch02, Ch03, Ch13 — superseded by Diamond Code v3

</details>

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
