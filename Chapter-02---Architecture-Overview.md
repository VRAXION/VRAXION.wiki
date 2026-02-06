# Chapter 02 - Architecture Overview

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![SPEC](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/spec.svg) ![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![ENGINEERING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/engineering.svg)

**Stage:** Theory

This page is a stable **architecture overview**. It defines the core objects, the hard laws, and the lifecycle posture VRAXION is built around.

## TLDR (what VRAXION is)

VRAXION is a research + engineering program pursuing **repeatable internal mechanisms** (recurrence/loops) and **artifact-backed evaluation**:

- Mechanism-first: the internal procedure matters, not just the output.
- Stability-first: progress is accepted only under explicit contracts (objective + fail gates + reproducible artifacts).
- Scaling-first doctrine: growth must preserve semantics, keep global bandwidth bounded, and increase resolution locally (not via global reshuffles).

If you're new, read:
- [[Chapter 01 - Vision and Scope]]
- [[Chapter 03 - Static Keyspace and router_map]]
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

## Core objects (definitions)

These terms show up across the wiki. They are intentionally short and operational.

- **`k` (experts per sample):** active experts per sample / step. Early systems work usually starts with `k=1` (top-1) for determinism and attribution.
- **`router_map`:** explicit mapping `address -> expert_id`. This is the anchor for stable semantics under growth.
- **`L`:** routed address-space length. In the protocol, `L = len(router_map)` is treated as truth.
- **`N`:** expert count (number of experts/nodes available).
- **Bus / sketch (fixed-width interface):** a bounded global communication surface where many writers superpose contributions and readers accept approximation. Collisions/interference are the cost of compression.
- **Traffic pressure:** how much and how unevenly workload hits regions of the address space (hot arcs, imbalance, collision pressure).

## The three laws (architecture breaks if violated)

These are the invariants VRAXION treats as non-negotiable. If any is violated, scaling becomes “role reshuffle by accident” or “compute explosion by default”.

### 1) Stable semantics under growth

**Meaning:**
- Coordinates/addresses keep their meaning even when experts are added or removed.
- Membership change must move only a bounded, local subset of addresses/keys.

**What breaks if violated:**
- Role reshuffles masquerade as learning.
- Comparison across checkpoints becomes invalid because “the same coordinate” no longer refers to the same thing.

**Where enforced in the wiki:**
- [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) (stable coordinate semantics, deterministic invariants)
- [[Chapter 03 - Static Keyspace and router_map]] (keyspace posture, routing options)

### 2) Bounded global bandwidth

**Meaning:**
- The global interface stays fixed width (bounded per-step bandwidth).
- Avoid designs that scale cost like `O(N * D)` by concatenating or globally mixing across all nodes per step.

**What breaks if violated:**
- Compute cost grows with swarm size; the system becomes unscalable by construction.
- “More experts” becomes “more global compute”, so you lose the ability to grow capacity cheaply.

**Where enforced in the wiki:**
- [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) (bounded global bandwidth)
- [[Chapter 09 - Evaluation (Measurement Doctrine)]] (telemetry required to catch fake scaling)

### 3) Multi-resolution capacity (local refinement)

**Meaning:**
- When collision pressure rises, scale by **local refinement**:
  - refine only the overloaded region (hot arc),
  - add resolution/pages/hierarchy within that region,
  - keep the global interface bounded.

**What breaks if violated:**
- You end up widening the global interface for every problem (cost blow-up), or
- you “fix” congestion by reshuffling keys (semantic instability).

**Where enforced in the wiki:**
- [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)) (local refinement, multi-resolution vocabulary)
- [[Chapter 03 - Static Keyspace and router_map]] (diagnose failures before scaling)

## Lifecycle mechanics (checkpoint-time only)

VRAXION treats structural edits as **checkpoint-time tools**, not runtime behavior (v0/v1 posture).

Conceptual mechanics:

- **Split / mitosis:** clone a parent expert into a new highest-index expert slot, then redirect a selected subset of addresses to the new expert (local capacity increase without global reshuffle).
- **Prune / merge:** remove only the highest-index expert, remap its addresses into a kept expert, and delete its tensors (shrink without renumber cascades).

Canonical protocol:
- [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

Engineering baseline (artifacts + fail gates):
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

<details>
<summary>Conceptual lenses (optional)</summary>

These are optional mental models. Use them to reason, not to claim implementation.

### Swarm brain (distributed mesh)

Treat the system as one logical brain-volume spread across `N` experts. Decide what is sharded:
parameters, memory slots, routing tables, hidden state, and/or compute.

### Signal matching (function approximator)

Treat “memory + routing” as signal processing: experts collectively reconstruct a target from bounded interfaces. Fidelity is residual error after compression.

### Visualization mapping (do not conflate variables)

Many demos conflate:
- increasing point count (sampling resolution) with increasing swarm capacity.

In VRAXION terms:
- increasing **resolution** behaves like increasing `L`,
- increasing **capacity** behaves like changing `N` and utilization without breaking semantics.

</details>

---

## Next (recommended)

- [[Chapter 03 - Static Keyspace and router_map]] (how stable semantics are anchored)
- [[Chapter 09 - Evaluation (Measurement Doctrine)]] (how to measure scaling without confounds)
- [[Chapter 12 - Glossary]] (quick definitions and cross-links)
