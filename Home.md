<!-- HOME_LOCKED_V2 -->

# VRAXION Wiki

[![LOCKED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/locked.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![WIKI](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/wiki.svg)](https://github.com/VRAXION/VRAXION/wiki/_pages) [![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Wiki-Policy---Wiki-Is-Canonical-(v1)) [![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

This page is intentionally stable; status/progress lives in [[Chapter 11 - Roadmap]] / [[Release Notes]] / [[Hypotheses]].

## TLDR

- VRAXION is a research + engineering program pursuing **recurrent internal mechanisms** (loops) + **stability-first measurement** so claims come with artifacts, not vibes.
- “Consciousness” is treated as a **research hypothesis** with an operational shape: **recursive verification/refinement**, not a claim of achieved sentience.
- Scaling rule: **resolution over reshuffling** (fixed-width global interface + local refinement at checkpoint boundaries + stable addressing).
- Progress acceptance rule: **objective metric + stability fail gates + reproducible artifacts**.

> **Epistemic boundary:** Treat claims as **hypothesis** unless backed by telemetry, reproducible configs, and written evaluation criteria.

## Non-negotiables

- The Wiki is canonical; pages are self-contained (repo links are optional evidence only).
- Claims require artifacts (telemetry + reproducible configs + evaluation criteria).
- Contracts before runs (objective + fail gates defined up front).
- Secret hygiene (no keys/tokens in Wiki/issues/PRs/commits).
- Determinism posture (stable IDs, stable tie-breaks, reproducible commands).

## Reader map

| Reader | Start | What you should expect |
|---|---|---|
| New reader | [[Chapter 01 - Vision and Scope]] → [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) | What VRAXION is, why it’s structured this way, and the scaling rules. |
| Engineer (reproduce) | [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) → [[Chapter 08 - Telemetry (Mitosis Logs)]] → [[Chapter 10 - Failure Modes (Ghost Block)]] | How to measure progress with hard gates + artifacts. |
| Contributor | [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1)) → [[Chapter 11 - Roadmap]] → [[Release Notes]] | How we keep docs canonical and progress readable without flooding Home. |

## Core pillars (At a glance)

**What this means:** the three pillars are the “why/how” of VRAXION’s approach.

**When to use it:** onboarding, explaining constraints, and sanity-checking new proposals before deep work.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg"
    alt="VRAXION — At a glance (three pillars)"
    width="1000"
  />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/At_a_glance.svg

Text summary:
- **Recursive latent refinement:** iterate an internal state-update loop before token emission, allowing depth to accumulate in latent space without expanding context.
- **Topological entropy reduction:** map high-variance signals into sparse/discrete structure to bias computation toward stable paths.
- **Inherent opacity risk:** non-token computation is harder to audit; mitigate with telemetry, probes, and artifact-backed evaluation.

</details>

## Mechanism: recursive verification (Recursive refinery)

The operational target is not “one-shot output,” but **stable internal procedure**:

- Loops that discover logic
- Loops that verify and refine those loops
- Stop only when the system stabilizes (don’t halt at the first plausible answer)
- This is not a sentience claim; it’s a mechanism hypothesis we can instrument and test

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/recursive_refinery.svg"
    alt="Recursive refinery: iterative refinement before emission"
    width="1000"
  />
</p>

<details>
<summary>Fallback (if the SVG doesn’t render)</summary>

Raw SVG:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/recursive_refinery.svg

Short meaning:
- Recurrence/refinement happens before emission; stability requires telemetry and explicit fail gates.

</details>

## Evidence contract (how we prove progress)

**Objective scalar (rankable):**
- `throughput_samples_per_s = (measure_steps * batch_size) / measure_wall_time_s`

This objective is the **Chapter 1 GPU capacity baseline**; other evaluations must define their own objective + gates + artifacts.

**Hard FAIL gates (any triggers FAIL):**
- OOM / CUDA errors
- NaN/Inf in tracked metrics
- Step-time explosion
- Heartbeat stall
- VRAM guard breach

**Required artifacts (minimum evidence):**
- `run_cmd.txt`
- `env.json`
- `metrics.json`
- `summary.md`
- optional: `metrics.csv`

<details>
<summary>More: telemetry discipline + canonical references</summary>

Read:
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))
- [[Chapter 08 - Telemetry (Mitosis Logs)]]
- [[Chapter 10 - Failure Modes (Ghost Block)]]

Rule of thumb:
- Do not compare runs unless they share the same objective + gates + artifact set.

</details>

## Scaling contract (Resolution over reshuffling)

Scaling is constrained on purpose (protocol-first, not vibes-first):

- **Fixed-width global interface:** bounded per-step bandwidth (“bus” stays fixed width).
- **Local refinement:** grow capacity at checkpoint boundaries by splitting/cloning overloaded regions deterministically.
- **Stable coordinate semantics:** adding/removing experts must not globally reshuffle meanings; only bounded local movement is allowed.

Canonical protocol:
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

<details>
<summary>Deterministic invariants (v1)</summary>

Key invariants (condensed):
- Address-space truth is `L = len(router_map)`; if configs disagree, `L` is truth and the mismatch is recorded.
- Arc selection is parent-owned (mask-first): choose parent deterministically, then select hot addresses owned by that parent.
- Hot addresses are parent-only (“no stealing”).
- Tie-breaks are stable; outputs should be reproducible (ideally byte-for-byte).

</details>

## Auto-annealing (precision orbits)

**What it means:** treat precision as a ladder that must be validated at each rung.

**How to use it:**
- Establish a high-precision baseline with artifacts.
- Step down rung-by-rung while tracking the objective metric + stability gates.
- Lock in only if results reproduce; otherwise revert one rung and re-test.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg"
    alt="Auto-annealing: precision orbits (illustrative ladder)"
    width="1000"
  />
</p>

<details>
<summary>Fallback + caveats</summary>

Raw SVG:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/auto_annealing.svg

Caveat:
- Diagram is illustrative. Acceptance requires measured telemetry + documented run artifacts (see Evidence contract above).

</details>

## Milestone map (Engineering phases)

This is a directional milestone map. Home stays stable; current status lives in:
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]

<p align="center">
  <img
    src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg"
    alt="VRAXION engineering milestones (directional)"
    width="1000"
  />
</p>

<details>
<summary>Fallback + note</summary>

Raw SVG:
- https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion_phases.svg

Note:
- Roadmap is directional; implementation evidence lives in the Wiki + PR history.

</details>

## Navigation (everything)

<details>
<summary>Start here</summary>

- [[Home]]
- [[Chapter 01 - Vision and Scope]]
- [[Chapter 02 - Architecture Overview]]
- [[Chapter 03 - Static Keyspace and router_map]]
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]
- [[Hypotheses]]
- [[Wiki Consolidation - Theory Workbench Hypotheses (v1)]]

</details>

<details>
<summary>Core chapters (stable doctrine)</summary>

- [[Chapter 02 - Architecture Overview]]
- [[Chapter 03 - Static Keyspace and router_map]]
- [[Chapter 09 - Evaluation (Measurement Doctrine)]]
- [[Chapter 12 - Glossary]]

</details>

<details>
<summary>Protocols</summary>

- [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1))
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- [[Versioning]]
- [[Provenance - Citation - Zenodo and IP SOP (v1)]]

</details>

<details>
<summary>Engineering</summary>

- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))
- [[Chapter 08 - Telemetry (Mitosis Logs)]]
- [[Chapter 10 - Failure Modes (Ghost Block)]]

</details>

<details>
<summary>Research process</summary>

- [[Hypotheses]]
- [Research Intake - VRA-43 Deep Web Research (2026-02-05)](Research-Intake---VRA-43-Deep-Web-Research-2026-02-05)
- [Research Intake - Swarm Scaling Deep Research (2026-02-05)](Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05)
- [Research Intake - Swarm/Bus Postmortem (2026-02-05)](Research-Intake---Swarm-Bus-Postmortem-2026-02-05)

</details>

<details>
<summary>Meta</summary>

- [[Versioning]]
- [[Chapter 12 - Glossary]]
- [[Provenance - Citation - Zenodo and IP SOP (v1)]]
- [[Chapter 13 - Legacy Vault]]

</details>

<details>
<summary>Public surfaces</summary>

- Pages (landing): https://vraxion.github.io/VRAXION/
- Repo: https://github.com/VRAXION/VRAXION
- Wiki index (all pages): https://github.com/VRAXION/VRAXION/wiki/_pages
- Roadmap (board): https://github.com/orgs/VRAXION/projects/4
- Releases: https://github.com/VRAXION/VRAXION/releases
- Issues: https://github.com/VRAXION/VRAXION/issues
- Discussions: https://github.com/VRAXION/VRAXION/discussions
- License: https://github.com/VRAXION/VRAXION/blob/main/LICENSE

</details>

