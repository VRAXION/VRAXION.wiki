# VRAXION™
### The Corrective Experiment.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/vraxion_logo.svg" width="80%" alt="VRAXION logo">
</p>

> **System Status:** Phase 3+ (Golden Refactor)  
> **Roadmap Milestone:** 03 / Stabilization (Refactor)  
> **License:** [PolyForm Noncommercial 1.0.0](https://github.com/Kenessy/VRAXION/blob/main/LICENSE)

VRAXION is a research program focused on recurrent neural systems and training methods that favor **repeatable internal mechanisms** over one-off outputs.

The project is built around three practical targets:
- Learn reasoning as **stable circuitry** that can be rerun with consistent results
- Reduce redundant computation after learning to keep inference cost predictable
- Instrument the system so failures are observable, not mysterious

> In a stable loop, structure emerges. We work where that structure first appears.

## Tracking

- Roadmap (public): https://github.com/users/Kenessy/projects/4
- Releases: https://github.com/Kenessy/VRAXION/releases
- Versioning: [[Versioning]]
- Release Notes: [[Release Notes]]

## At a glance

<p align="center">
  <img src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/At_a_glance.svg" width="100%" alt="VRAXION at a glance animated overview">
</p>

---

## What VRAXION Is

VRAXION explores architectures that treat recurrence as a first-class capability. The goal is to form decision loops that converge reliably, then preserve that behavior under pressure (noise, resets, longer contexts, and harder inputs).

This is not an argument that current architectures are useless. It is a bet that a different set of constraints will produce different strengths:
- Stability under iteration
- Clearer internal organization
- Lower wasted motion at inference time

---

## Core Thesis: Loops as Logic

Transformer-based systems excel at retrieval and interpolation. VRAXION investigates a complementary path: explicit recurrent circuitry that can represent a computation as a looped procedure.

In this framing:
- Accuracy is necessary, but not sufficient
- The mechanism matters, because mechanisms can be repeated
- A useful loop is one that converges to the same answer for the same reasons

---

## Auto-Annealing: Accuracy, Then Order

VRAXION reaches accuracy with conventional gradient training, then continues with a second phase intended to reduce redundancy while keeping performance intact.

We refer to the intuition as **orbit and drag**:
1. Reach a working solution (high orbit)
2. Introduce controlled pressure to reduce excess degrees of freedom (drag)
3. Allow the network to settle into a lower-energy configuration that still meets accuracy targets

<p align="center">
  <img src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/auto_annealing.svg" width="100%" alt="Auto-Annealing: precision orbits animated diagram">
</p>

The goal is not compression as a headline metric. The goal is fewer, cleaner circuits that remain stable.

---

## Current Status: Phase 2 (Golden Refactor)

This phase is about reliability, throughput, and maintainability.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/vraxion_phases.svg" width="100%" alt="VRAXION engineering milestones roadmap (animated)">
</p>

- Earlier prototypes performed well on targeted tests, but showed volatility and performance issues on broader workloads.
- Current work strengthens the Phi-Hysteresis stability layers and reduces the Ghost Block failure mode.
- Expect breaking changes. The codebase is not a turnkey package yet.

---

## Wiki Chapters

These chapters define the structure of the wiki. Several pages are placeholders and will be filled in as the refactor stabilizes.

1. [[Chapter 01 - Vision and Scope]]
2. [[Chapter 02 - Architecture Overview]]
3. [[Chapter 03 - Circular Manifold]]
4. [[Chapter 04 - Recurrent Circuitry]]
5. [[Chapter 05 - Training Pipeline]]
6. [[Chapter 06 - Auto-Annealing]]
7. [[Chapter 07 - Stability Layers (Phi-Hysteresis)]]
8. [[Chapter 08 - Telemetry (Mitosis Logs)]]
9. [[Chapter 09 - Evaluation (TEI)]]
10. [[Chapter 10 - Failure Modes (Ghost Block)]]
11. [[Chapter 11 - Roadmap]]
12. [[Chapter 12 - Glossary]]
13. [[Chapter 13 - Legacy Vault]]

---

## Engagement

- Use **Issues** for bugs, reproducible failures, and concrete tasks.
- Use **Discussions** for design notes, research questions, and open problems.
- If you reference results, include configuration, seed, and a minimal reproduction path.

---
<br>

<p align="center">
  <small>
    VRAXION™ and the VRAXION logo are trademarks of <strong>DANIEL KENESSY</strong>.<br>
    The "Circular Manifold" architecture, "Absolute Hallway" logic, "Pilot-Pulse" conjecture, "Theory of Thought", "Phi-Hysteresis", "C-19 activation function", and all other claims on this wiki are explicitly claimed as prior art.<br>
    © 2026. All rights reserved.
  </small>
</p>
