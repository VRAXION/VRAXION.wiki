# Research Intake - Swarm/Bus Postmortem (2026-02-05)

This page ingests a postmortem/synthesis memo that distilled the SWARM + hash/sketch-bus
brainstorming into a small set of invariants and kill-fast probe ideas.

## Inputs / Integrity

- Source file: `S:\AGENT B FOLDER FOR INCOMING DATA\deep-research-report (6).md`
- Source sha256: `257426DADD2B4AD6424FEF4B80C6C86CBAE0D6C39C7CCB3D9EEC5E20F2E995C4`
- Repo archival import (verbatim + metadata):
  - `Golden Draft/docs/research/deep_research_swarm_bus_postmortem_2026-02-05.md`
  - PR: https://github.com/Kenessy/VRAXION/pull/29

## What's the idea? (plain English)

The memo converges on three invariants for a growing swarm:

1) **Stable semantics under growth**
   - Adding nodes must not globally reshuffle roles/keys.

2) **Bounded global bandwidth**
   - Avoid O(N*D) concat/mix as N grows; use a fixed-size aggregator (a sketch/bus).

3) **Multi-resolution capacity (local refinement)**
   - If the base bus is too crowded/collides, add resolution locally (paged/hierarchical)
     rather than widening the global interface.

## Hard corrections (what NOT to believe)

- A fixed-width interface cannot "never overflow information". What we can guarantee is:
  **stable coordinate meanings** and **bounded resources**.
- Phi/golden spiral is *not required* for addressing/refinement.
  - Phi can be useful as a controller constant (hysteresis), not a routing law.
- Any wiring/routing that depends directly on N (e.g. phi-jumps as N changes) risks breaking
  the stable-semantics invariant unless keys are anchored and changes are local.

## VRAXION mapping (what we already have)

VRAXION already contains primitives that match the invariant-first approach:

- Ring address space + `router_map` to decouple address -> expert from naive modulo routing.
- Offline growth/shrink tools (mitosis split, prune/merge) designed to avoid ID cascades.
- Participation telemetry (entropy/max-share/active experts) usable as deterministic gates.

## Actionable probe seeds (E1)

1) **Stable routing under growth (HRW / consistent hashing adapter)**
   - Define `route(key, node_set)` so when a node joins/leaves, only a small fraction of keys move.
   - Metric: key-move fraction under membership changes.

2) **Hierarchical sketch bus (2-3 level resketch / "zoom")**
   - Base bus: hash node messages into M buckets.
   - Refinement: deterministically choose a subset/region and resketch into another bus of the same size.
   - Metrics: collision pressure + context-quality vs cost.

Prototype status:
- A first CPU probe for sketch-bus tradeoffs exists: `Golden Draft/tools/sketch_bus_probe.py`
  - PR: https://github.com/Kenessy/VRAXION/pull/27

## Links / Prior Art

- Chord (consistent hashing in DHTs): https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
- Rendezvous (HRW) hashing: https://en.wikipedia.org/wiki/Rendezvous_hashing
- Deep Sets (perm-invariant set functions): https://arxiv.org/abs/1703.06114

Related intake:
- [[Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05|Research Intake - Swarm Scaling Deep Research (2026-02-05)]]
