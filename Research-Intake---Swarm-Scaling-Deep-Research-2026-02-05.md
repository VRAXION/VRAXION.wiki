# Research Intake - Swarm Scaling Deep Research (2026-02-05)

This page is a condensed, decision-oriented intake of an incoming deep research report
about scaling VRAXION from a "choir" of experts into a "swarm" that can grow/shrink
without role reshuffles, and can communicate cheaply without excluding most nodes.

## Inputs / Integrity

- Incoming report file: `deep-research-report (5).md`
  - Source sha256: `CEC62AC1C40AD59D33B3C2B429B5C2D5D13AA0D569489B79562F1A4950609956`
- Repo import (verbatim + metadata header): `Golden Draft/docs/research/deep_research_swarm_scaling_2026-02-05.md`
  - PR: https://github.com/Kenessy/VRAXION/pull/28

Note: the imported report preserves its original citation markers verbatim; some
markers may not be portable outside the agent/tooling context.

## Executive Summary (What Survives Triage)

### What we already have (codebase reality)

VRAXION already contains key ingredients for "swarm scaling":

- **Stable routing keyspace via ring addresses** and a decoupling layer:
  - `AbsoluteHallway` defines `router_map` as an explicit "address -> expert" mapping.
  - Link: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Code/vraxion/instnct/absolute_hallway.py
- **Participation telemetry** (entropy / max-share / active experts) that can act as
  an operational definition of "minimum influence".
- **Offline growth/shrink primitives** that preserve identity invariants:
  - Mitosis (expert split): https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/vraxion_mitosis_split.py
  - Prune/merge (highest-id-only): https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/tools/vraxion_prune_merge.py
  - Modularize checkpoint (meta + lifecycle): https://github.com/Kenessy/VRAXION/blob/main/Golden%20Draft/tools/modularize_checkpoint.py
- **Fast/slow governor mechanism** (Schmitt-trigger style) already exists:
  - `BrainstemMixer`: https://github.com/Kenessy/VRAXION/blob/main/Golden%20Code/vraxion/brainstem.py

So the gap is not "invent everything", it is: **define invariants + communication
protocols that remain stable as the swarm grows**.

### What we should optimize for (the invariance problem)

When membership (N experts/nodes) changes, we want:

- **Stable semantics:** old keys keep mapping to the same experts as much as possible.
- **Local change:** adding/removing one node should reassign only a small fraction
  of keys ("minimal disruption"), instead of globally reindexing roles.

This is the core reason to prefer **consistent hashing / HRW (rendezvous hashing)**
style routing over any rule like `key % N` or "golden jump based on N".

## Adversarial Notes / Failure Modes

- **Global rewrites are catastrophic:** any routing scheme that changes the meaning of
  most keys when N changes will cause role reshuffles and forgetting.
- **"Everybody participates" is expensive unless compressed:** if we insist on
  avoiding top-k exclusion, we need a compression operator that is cheap and stable.

## Actionable Ideas (E1-Probe Friendly)

### 1) Stable Routing Under Growth (Keyspace Invariance)

Goal: define `route(key, node_set)` such that when a node joins/leaves, only a small
fraction of keys move.

Two implementation directions:

1) **Explicit table (what we already have):** keep `router_map` for bounded keyspaces.
2) **Functional routing for growth:** implement HRW/consistent hashing for unbounded
   keyspaces, with deterministic membership changes.

**Primary evaluation metric:**
- "Key-move fraction" when adding one node: fraction of keys whose assigned node
  changes (should be small).

### 2) Sketch Bus / Multi-Resolution ("Recursive Hashing" / Zoom)

Plain language:
- Instead of mixing messages from all nodes directly (expensive), we hash them into
  a fixed-size "bus" with `M` buckets.
- Multiple nodes collide into the same bucket; collisions are the cost of
  compression. We tune `M` to trade off cost vs interference.

**Multi-resolution / recursive hashing (the user's "zoom" idea):**
- Level 0: build a base sketch/bus over all nodes.
- Level 1+: select a deterministic subset/region of the sketch (e.g., highest-energy
  buckets, or a fixed slice keyed by the query), and resketch/rehash into another
  bus of the same size to "zoom" and refine.
- Repeat for a small fixed depth. This gives multiple resolutions without changing
  the base bus size.

Prototype status:
- A CPU-only probe exists as a first sanity check: `Golden Draft/tools/sketch_bus_probe.py`
  - PR: https://github.com/Kenessy/VRAXION/pull/27

## Recommended Next Steps (Ticket Seeds)

1) IDEAS: **"HRW / Consistent Hashing Routing Adapter"**
   - Focus: membership-change invariance; key-move fraction; stable identities.
2) IDEAS: **"Hierarchical Sketch Bus (Multi-Resolution) Probe"**
   - Extend the existing probe to implement 2-3 levels of recursive resketching and
     quantify interference vs context-quality.

## Prior Art (External)

- Chord (consistent hashing in DHTs): https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
- Rendezvous (HRW) hashing (overview): https://en.wikipedia.org/wiki/Rendezvous_hashing
- Deep Sets (permutation-invariant set functions): https://arxiv.org/abs/1703.06114
- CommNet (multi-agent communication via shared vector): https://arxiv.org/abs/1605.07736

## Related

- [[Research-Intake---Swarm-Bus-Postmortem-2026-02-05|Research Intake - Swarm/Bus Postmortem (2026-02-05)]]
