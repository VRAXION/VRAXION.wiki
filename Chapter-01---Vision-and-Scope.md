# Chapter 01 - Vision and Scope

> VRAXION is built around a simple wager: when a system can rerun its own internal procedure, it becomes something you can stabilize, instrument, and evolve.

## Vision

VRAXION exists to explore recurrent neural systems that learn **repeatable internal mechanisms**, not just one-off outputs.

Success looks like this:
- A recurrent loop that converges reliably under noise, resets, longer contexts, and harder inputs
- Internal organization that is stable enough to measure and debug
- Training that reduces wasted motion after learning so inference cost remains predictable

This is a research program. The purpose of the wiki is to document what is real, what is expected, and what is still unknown.

---

## Scope

This wiki covers what VRAXION is actively trying to build and validate.

| In scope | Out of scope |
|---|---|
| Recurrent memory and routing architectures | “Turnkey” production package claims |
| Stability mechanisms and failure-mode analysis | General-purpose chatbot UX |
| Training control loops (annealing, governors, stabilizers) | Benchmark chasing as a primary goal |
| Telemetry, logging, reproducibility standards | Hosting, model serving, and commercial API operations |

**Repository reality check:** This public repository is a research snapshot and may omit run instructions and experimental details. It is not presented as production-ready.

---

## Current Kernel Snapshot (PRIME C-19)

The current disclosed core system (codename: PRIME C-19) is built around:
- A continuous pointer moving on a circular memory ring
- A local circular kernel (Gaussian or Von Mises) that reads a neighborhood around the pointer
- A recurrent update (for example, GRU-style) applied to the readout, then written back into the same neighborhood
- Pointer stabilizers (inertia, deadzone, walk probability, optional hysteresis) intended to reduce chaotic motion and flip-flopping
- Wrap-aware interpolation so motion across the ring seam remains smooth

This description is intentionally concrete because it is part of the project’s defensive publication and prior-art record.

---

## Research Posture (What is claimed vs what is proven)

VRAXION separates engineering facts from research hypotheses.

**Implemented and measurable**
- Kernel behavior, control loops, and runtime knobs should be observable via logs and telemetry.
- When something fails, the failure should have a signature and a reproduction path.

**Disclosed hypothesis (not proof)**
- A sufficiently stable recurrent loop that predicts its own next-state error may produce measurable self-monitoring behavior.
- This hypothesis remains unproven and is treated as a research direction, not a product claim.

---

## Canonical Interfaces and Architectural Locks

Some choices are “locked” because changing them later invalidates existing checkpoints and expert specialization. When a lock changes, it is a new model variant.

Canonical locks live in:
- `DECISIONS.md` (architectural locks and rationale)
- `CONTROL_BOARD.md` (runtime knobs and configuration surface)
- `GPT_CHECK_GUIDE.md` (engineer audit map of the kernel)

---

## Phases and Roadmap Vocabulary

VRAXION uses two labels:
- **Project Phase**: readiness and delivery level (used on the Home page)
- **Milestone / Engineering Track**: internal build steps (as shown in the roadmap graphic and supporting docs)

If older documents mention TP6 or legacy phase numbering, treat that as internal naming for the current kernel line.

---

## Licensing, Commercial Use, and Citation

- The public release is under **PolyForm Noncommercial 1.0.0**.
- Commercial use requires a separate written license agreement.
- Commercial licensing contact: `kenessy.dani@gmail.com`

If you use PRIME C-19 in research, cite the Zenodo record:
- https://doi.org/10.5281/zenodo.18332532

Links:
- License: https://github.com/Kenessy/VRAXION/blob/main/LICENSE
- Commercial terms: https://github.com/Kenessy/VRAXION/blob/main/COMMERCIAL_LICENSE.md
- Defensive publication: https://github.com/Kenessy/VRAXION/blob/main/DEFENSIVE_PUBLICATION.md
- Architectural locks: https://github.com/Kenessy/VRAXION/blob/main/DECISIONS.md
- Control board: https://github.com/Kenessy/VRAXION/blob/main/CONTROL_BOARD.md
- Kernel audit guide: https://github.com/Kenessy/VRAXION/blob/main/GPT_CHECK_GUIDE.md

---

## Where to go next

- If you want the conceptual overview: [[Chapter 02 - Architecture Overview]]
- If you want the working memory model: [[Chapter 03 - Circular Manifold]]
- If you want the core loop mechanics: [[Chapter 04 - Recurrent Circuitry]]
- If you want the training path and stability controls: [[Chapter 05 - Training Pipeline]] and [[Chapter 07 - Stability Layers (Phi-Hysteresis)]]
