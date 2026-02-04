# VRAXION™
### The Corrective Experiment.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/vraxion_logo.svg"
    alt="VRAXION logo (SVG)"
    width="680"
  />
</p>

> **Engineering status:** Milestone **03 / Stabilization (Golden Refactor)**  
> **Current version (MAJOR.MINOR.BUILD):** **2.10.574**  
> **License:** [PolyForm Noncommercial 1.0.0](https://github.com/Kenessy/VRAXION/blob/main/LICENSE)

> **SVG note:** Some browsers (notably Firefox) may fail to render SVGs on GitHub. If an image appears blank, open it directly in a new tab using the “Open SVG” links under each diagram.

## Quick links

- **Repository (code + issues):** https://github.com/Kenessy/VRAXION
- **GitHub Pages (public landing):** https://kenessy.github.io/VRAXION/
- **Releases (public proof of shipped work):** https://github.com/Kenessy/VRAXION/releases
- **Roadmap (public project board):** https://github.com/users/Kenessy/projects/4
- **Discussions (design + research questions):** https://github.com/Kenessy/VRAXION/discussions
- **Issues (bugs + reproducible failures + concrete tasks):** https://github.com/Kenessy/VRAXION/issues

## What VRAXION is

VRAXION is a research and engineering program exploring **recurrent neural systems** and training methods that prioritize:
- **repeatable internal mechanisms** (not one-off outputs),
- **stability under iteration** (loops that converge reliably),
- **instrumentation-first engineering** (failures should be observable, not mysterious).

The practical target is to build decision loops that can be rerun with consistent behavior, then make those loops cheaper to execute without destroying the mechanism.

> **Rigor boundary:** This wiki distinguishes **hypotheses** from **measured behavior**. Treat claims as *hypothesis* unless backed by telemetry, reproducible configs, and documented evaluation.

## At a glance

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/At_a_glance.svg"
    alt="VRAXION at-a-glance diagram (SVG)"
    width="980"
  />
</p>

**Open SVG:** https://github.com/Kenessy/VRAXION/blob/main/docs/assets/At_a_glance.svg

Text summary (if the SVG fails to render):
- **Recursive latent refinement:** iterate internal state/embeddings via feedback, so “depth” accumulates in a stable internal loop.
- **Topological entropy reduction:** apply pressure that encourages deterministic logic paths (reduce noise / redundancy while preserving capability).
- **Opacity risk management:** silent reasoning increases audit risk, so telemetry and statistical signatures are treated as first-class engineering concerns.

## Core thesis: loops as logic

Transformer systems excel at retrieval and interpolation. VRAXION focuses on a complementary constraint: **explicit recurrent circuitry** where a computation is represented as a looped procedure.

In this framing:
- Accuracy is necessary, but not sufficient.
- The mechanism matters because mechanisms can be repeated.
- A useful loop converges to the same answer *for the same reasons* under controlled perturbations (noise, resets, longer contexts, harder inputs).

## Auto-Annealing: accuracy, then order

VRAXION uses conventional gradient training to reach functional accuracy, then continues with a second phase intended to reduce redundancy while keeping performance intact.

We use the intuition of **orbit and drag**:
1. Reach a working solution (high orbit)
2. Apply controlled pressure to remove excess degrees of freedom (drag)
3. Settle into a lower-cost configuration that still meets accuracy targets

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/auto_annealing.svg"
    alt="Auto-Annealing diagram (SVG)"
    width="980"
  />
</p>

**Open SVG:** https://github.com/Kenessy/VRAXION/blob/main/docs/assets/auto_annealing.svg

## Current engineering milestone

This phase is about **reliability, throughput, and maintainability**. Expect breaking changes: the codebase is not a turnkey package yet.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Kenessy/VRAXION/main/docs/assets/vraxion_phases.svg"
    alt="VRAXION engineering milestones (SVG)"
    width="980"
  />
</p>

**Open SVG:** https://github.com/Kenessy/VRAXION/blob/main/docs/assets/vraxion_phases.svg

Planned milestones include (high-level):
- **INSTINCT** (beta productization of stable inference layers)
- **SCALE** (hardware optimization, latency reduction)
- **SWARM** (multi-agent protocol / distributed reasoning)
See **Chapter 11 – Roadmap** for detail.

## Wiki chapters

These chapters define the structure of the wiki. Some pages may be placeholders while the refactor stabilizes.

1. [Chapter 01 – Vision and Scope](https://github.com/Kenessy/VRAXION/wiki/Chapter-01---Vision-and-Scope)
2. [Chapter 02 – Architecture Overview](https://github.com/Kenessy/VRAXION/wiki/Chapter-02---Architecture-Overview)
3. [Chapter 03 – Circular Manifold](https://github.com/Kenessy/VRAXION/wiki/Chapter-03---Circular-Manifold)
4. [Chapter 04 – Recurrent Circuitry](https://github.com/Kenessy/VRAXION/wiki/Chapter-04---Recurrent-Circuitry)
5. [Chapter 05 – Training Pipeline](https://github.com/Kenessy/VRAXION/wiki/Chapter-05---Training-Pipeline)
6. [Chapter 06 – Auto-Annealing](https://github.com/Kenessy/VRAXION/wiki/Chapter-06---Auto-Annealing)
7. [Chapter 07 – Stability Layers (Phi-Hysteresis)](https://github.com/Kenessy/VRAXION/wiki/Chapter-07---Stability-Layers-(Phi-Hysteresis))
8. [Chapter 08 – Telemetry (Mitosis Logs)](https://github.com/Kenessy/VRAXION/wiki/Chapter-08---Telemetry-(Mitosis-Logs))
9. [Chapter 09 – Evaluation (TEI)](https://github.com/Kenessy/VRAXION/wiki/Chapter-09---Evaluation-(TEI))
10. [Chapter 10 – Failure Modes (Ghost Block)](https://github.com/Kenessy/VRAXION/wiki/Chapter-10---Failure-Modes-(Ghost-Block))
11. [Chapter 11 – Roadmap](https://github.com/Kenessy/VRAXION/wiki/Chapter-11---Roadmap)
12. [Chapter 12 – Glossary](https://github.com/Kenessy/VRAXION/wiki/Chapter-12---Glossary)
13. [Chapter 13 – Legacy Vault](https://github.com/Kenessy/VRAXION/wiki/Chapter-13---Legacy-Vault)

### Start here (recommended reading order)

- New reader: Chapters 01 → 02 → 05 → 09 → 10 → 11
- Engineering focus: Chapters 05 → 08 → 09 → 10
- Research focus: Chapters 02 → 03 → 04 → 06 → 07 → 09

## Engagement and contribution norms

- Use **Issues** for bugs, reproducible failures, and concrete tasks.
- Use **Discussions** for design notes, research questions, and open problems.
- When you reference results, include:
  - configuration + seed,
  - hardware/software environment,
  - and a minimal reproduction path.

## Legal and IP

VRAXION™ and the VRAXION logo are trademarks of Daniel Kenessy.

This wiki may contain terms and mechanism names used as project identifiers (e.g., “Circular Manifold”, “Phi-Hysteresis”, “Ghost Block”). Where the project asserts prior-art claims, those statements are intended as documentation of authorship/sequence, not as a substitute for external review or publication.

© 2026. All rights reserved.
