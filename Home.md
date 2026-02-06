# VRAXION Wiki

VRAXION is a research + engineering track focused on **recurrent mechanisms**, **stability-first iteration**, and **instrumentation** that makes results auditable.

> **Epistemic boundary:** Treat claims as **hypothesis** unless backed by telemetry, reproducible configs, and written evaluation criteria.

## Start here

- [[Chapter 01 - Vision and Scope]]
- [[Chapter 11 - Roadmap]]
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))
- [[Hypotheses]]
- [Scaling Protocol (Resolution over Reshuffling)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

## Choose your path

### New reader
- Read [[Chapter 01 - Vision and Scope]]
- Skim the [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- Then check [[Chapter 11 - Roadmap]] for what’s active and what’s planned

### Engineer (reproduce / evaluate)
- Start with [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))
- Required artifacts: `run_cmd.txt`, `env.json`, `metrics.json`, `summary.md` (optional `metrics.csv`)
- Hard FAIL gates: OOM/CUDA errors, NaN/Inf, step-time explosion, heartbeat stall, VRAM guard.
- Track progress via [[Release Notes]] + the Roadmap board

### Contributor
- Read [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1))
- Coordinate via the Roadmap board and “Public Update” issues
- Keep Wiki pages self-contained; add repo links only as optional evidence

## Public surfaces

- Pages (landing): https://vraxion.github.io/VRAXION/
- Repo: https://github.com/VRAXION/VRAXION
- Wiki index (all pages): https://github.com/VRAXION/VRAXION/wiki/_pages
- Roadmap (board): https://github.com/users/Kenessy/projects/4
- Public Update issues: https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update
- Releases: https://github.com/VRAXION/VRAXION/releases
- License: https://github.com/VRAXION/VRAXION/blob/main/LICENSE

## Versioning

- Source of truth: https://github.com/VRAXION/VRAXION/blob/main/VERSION.json
- Rules and examples: [[Versioning]]

## How to engage

- Issues: https://github.com/VRAXION/VRAXION/issues
- Discussions: https://github.com/VRAXION/VRAXION/discussions

When sharing results, include:
- command/config + seed,
- environment (GPU, driver/CUDA, OS),
- artifacts + stability verdict (PASS/FAIL) + reasons.

## Diagrams (optional)

### At a glance

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg"
    alt="VRAXION at-a-glance diagram (SVG): three pillars (recurrence, entropy reduction, opacity risk)"
    width="1000"
  />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

If the SVG appears blank (notably on Firefox), open the raw SVG directly:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg

Text summary:
- **Recursive latent refinement:** iterate an internal state-update loop before token emission, so depth can accumulate without growing the context window.
- **Topological entropy reduction:** map high-variance signals into sparse/discrete structure to bias computation toward stable paths.
- **Inherent opacity risk:** non-token computation is harder to audit; mitigate with telemetry, probes, and artifact-backed evaluation.

</details>

### Auto-Annealing (conceptual)

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg"
    alt="Auto-Annealing diagram (SVG)"
    width="1000"
  />
</p>

<details>
<summary>Fallback + caveats</summary>

If the SVG appears blank (notably on Firefox), open the raw SVG directly:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg

**Interpretation rule:** This diagram is an intuition aid. Do not treat it as a guarantee of any specific precision ladder or numeric “entropy” values unless backed by published metrics and reproducible runs.

</details>

### Engineering milestones and planned features

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg"
    alt="VRAXION engineering milestones diagram (SVG), including SWARM as planned"
    width="1000"
  />
</p>

<details>
<summary>Fallback + notes</summary>

If the SVG appears blank (notably on Firefox), open the raw SVG directly:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg

Notes:
- **SWARM is a planned milestone** (multi-agent protocol / distributed reasoning).
- Roadmap (board): https://github.com/users/Kenessy/projects/4

</details>

### Identity

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_logo.svg"
    alt="VRAXION logo (SVG)"
    width="1000"
  />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

If the SVG appears blank (notably on Firefox), open the raw SVG directly:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_logo.svg

</details>

<details>
<summary>Repo structure (optional)</summary>

This repository has two curated targets:

- **Golden Code/** — end-user (runtime) library surface
- **Golden Draft/** — production-quality tools, tests, harnesses, and engineering work

If you want to run or reproduce experiments, start in **Golden Draft/** and follow the repo README:
https://github.com/VRAXION/VRAXION/blob/main/README.md

Wiki-first note:
- The Wiki is intended to be self-contained for narrative/protocols/onboarding.
- Repo docs are implementation artifacts (useful, but not required to understand VRAXION).

</details>

