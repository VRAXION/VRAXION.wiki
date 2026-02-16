# Chapter 03 - Static Keyspace and router_map

> **Superseded (2026-02-16):** The static keyspace / router_map system has been replaced by LCX hash-bucketed memory with SimHash routing. See [[Diamond Code v3 Architecture]]. Retained for historical reference.

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![SPEC](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/spec.svg) ![SCALING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/scaling.svg) ![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg)

**Stage:** Theory (legacy)

This page consolidates VRAXION’s **stable semantics doctrine**: the coordinate system is discrete, the mapping is explicit, and growth/shrink is checkpoint-time only (v0/v1).

## Repo-truth: static keyspace

VRAXION’s stability posture assumes a **stable discrete address space**:

- Addresses live in `[0, L-1]` where `L = len(router_map)`.
- `router_map[address] -> expert_id` defines ownership and anchors “what a coordinate means”.

Operational implication:
- If you want semantics to remain stable, the **address** stays stable first. Capacity changes must be layered on top without globally remapping meanings.

Canonical protocol anchor:
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

## Guardrails (hard)

These are v0/v1 non-negotiables:

- **No runtime demand paging in v0/v1.** Structural edits belong at deterministic boundaries (checkpoint-time) until restore semantics are redesigned and versioned.
- **Growth without global reshuffle.** Do not adopt routing rules that remap most keys when `N` changes.
- **Edits must be auditable.** If you change assignments, emit deterministic metadata and compare byte-for-byte where possible.

## Routing & placement options (minimal disruption)

When membership changes (experts join/leave), we want “minimal disruption”: only a small fraction of keys move, the rest keep their mapping.

| Approach | Membership-change behavior | Pros | Cons | Best fit in VRAXION |
|---|---|---|---|---|
| Modulo hashing (`key % N`) | Catastrophic reshuffle when `N` changes | Simple, fast | Breaks stable semantics | Avoid as a base mapping (ok only if `N` is fixed forever) |
| Consistent hashing (ring + replicas) | Small fraction of keys move on membership change | Proven, flexible, weights/replicas | More moving parts, tuning | Conceptual grounding; good when you need weights/heterogeneous nodes |
| HRW / Rendezvous hashing | Minimal disruption under membership change | Deterministic; simple mental model; generalizes to top-k | Naive lookup scales with node count | Good base mapping for arbitrary sets or smaller `N`, or when you want top-k routing |
| Jump Consistent Hash | Minimal movement under `N -> N+1` for dense bucket IDs | O(1), no tables | Assumes dense bucket IDs `0..N-1` | Best default if experts are dense IDs and you want functional routing |
| CRUSH placement | Minimal movement + policy/failure domains | Locality + constraints | Complex | Later, if multi-machine placement/failure domains become first-class |

Rule: pick one mapping primitive, then measure:
- key-move fraction under membership change
- load imbalance (max share / entropy)
- lookup cost and operational complexity

## Layered routing (recommended synthesis)

The stable pattern is **base mapping + sparse local overrides**:

- **Layer A (global stable mapping):** a base `route(key, membership)` rule.
- **Layer B (local refinement):** sparse overrides that redirect only hot coordinates/arcs.

Conceptual pseudocode:

```text
route(address):
  base = base_route(address, membership)  # table or functional mapping
  if address in override_map:
    return override_map[address]
  return base
```

How this interacts with checkpoint-time tools:

- **Mitosis (split):** add a new expert, then redirect only the selected arc/addresses (Layer B edits).
- **Prune/merge:** remove only the highest-index expert; remap its addresses into a kept expert; delete tensors; rewrite any overrides pointing to the removed expert.

Note: in v0/v1, `router_map` can be treated as the “effective mapping” after overrides. If/when VRAXION adopts a functional base mapping for unbounded keyspaces, the layered pattern becomes literal (function + sparse map).

## Diagnose failure before scaling

Different failures can look similar in symptoms. Diagnose first, then scale.

### 1) Aliasing / collision failure (resolution loss)

**Symptom shape:**
- Many distinct phenomena share the same coordinates; collisions/interference rise.

**What to measure:**
- collision pressure (bucket occupancy / dominance)
- stability signatures (drift, regression under fixed seeds)

**Likely fixes:**
- increase resolution (`L`) or introduce multi-resolution refinement (paged/hierarchical)
- add multi-hash/top-k routing only if you can keep semantics stable and logs deterministic

### 2) Hotspot overload (local pressure)

**Symptom shape:**
- A small region (hot arc) absorbs disproportionate traffic; a few experts dominate.

**What to measure:**
- max-share (dominance)
- active expert count
- normalized entropy over expert usage

**Likely fixes:**
- local mitosis (split only the hot arc)
- local overrides / capacity reallocation (bounded scope)

### 3) Routing collapse (entropy loss)

**Symptom shape:**
- Router mostly selects a few experts; effective `N` becomes small.

**What to measure:**
- expert usage entropy / max-share / active experts
- drop/overflow rate if per-expert capacity is enforced

**Likely fixes:**
- explicit load-balancing constraints (importance/load losses, capacity factor, token dropping policy)
- revise routing objective so “using capacity” is rewarded, not punished

<details>
<summary>Deep references (prior art)</summary>

Stable routing under growth:
- Consistent hashing: https://dl.acm.org/doi/10.1145/258533.258660
- Chord DHT: https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
- HRW / rendezvous hashing: https://www.microsoft.com/en-us/research/publication/using-name-based-mappings-increase-hit-rates/
- Jump consistent hash: https://arxiv.org/abs/1406.2294
- CRUSH: https://ceph.io/assets/pdfs/weil-crush-sc06.pdf

Sketching / fixed-width interfaces:
- Count-Min sketch: https://dimacs.rutgers.edu/~graham/pubs/html/CormodeMuthukrishnan04CMJalg.html
- CountSketch: https://www.sciencedirect.com/science/article/pii/S0022000003000572
- Feature hashing: https://arxiv.org/abs/0902.2206

Canonical VRAXION protocol:
- [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

</details>
