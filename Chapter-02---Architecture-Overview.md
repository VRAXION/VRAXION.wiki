# Chapter 02 - Architecture Overview

> **Superseded (2026-02-16):** This page describes the pre-Diamond Code architecture (router_map, experts, mitosis). For the current architecture, see [[Diamond Code v3 Architecture]]. Retained for historical reference.

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![SPEC](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/spec.svg) ![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![ENGINEERING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/engineering.svg)

**Stage:** Theory (legacy)  
This page defines the stable architecture contract in one place.

## TLDR (what VRAXION is)

VRAXION is a recurrent-systems program that treats useful computation as a repeatable internal loop.  
Scaling is accepted only when it preserves semantics, keeps global bandwidth bounded, and is validated by artifacts.

## Core objects (definitions)

- `k` (experts per sample): active experts per step (start with `k=1` for attribution and stability).
- `router_map`: explicit mapping `address -> expert_id`.
- `L`: address-space resolution (`L = len(router_map)` in protocol terms).
- `N`: expert count (capacity knob).
- Bus/sketch interface: fixed-size global surface where collisions are controlled approximation.
- Traffic pressure: how unevenly workload hits addresses (hot arcs and collapse pressure).

## The three laws (architecture breaks if violated)

1) **Stable semantics under growth**  
Coordinates must keep meaning as membership changes. Growth is local, not global remap.

2) **Bounded global bandwidth**  
Avoid per-step global concat patterns that scale like `O(N·D)`.

3) **Multi-resolution capacity**  
When collision pressure rises, refine locally (split hot regions / hierarchy), not by semantic reshuffle.

## Lifecycle mechanics (checkpoint-time only)

- **Split (mitosis):** clone a parent expert and redirect a bounded local subset of addresses.
- **Prune/merge:** remove highest-index expert, remap its addresses deterministically, delete tensors.

Canonical policy:
- [Scaling Protocol (Resolution over Reshuffling) (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))
- [GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

## Diagnose before scaling

- **Aliasing/collision failure:** increase `L`, multi-hash/top-k, or add hierarchy.
- **Hotspot overload:** local split/override on hot arcs.
- **Routing collapse:** add load-balancing constraints and track utilization entropy/max-share.

<details>
<summary>Conceptual lenses (optional)</summary>

- **Swarm brain lens:** treat experts as one distributed cognitive volume.
- **Signal reconstruction lens:** treat routing + memory as bounded approximation.
- **Visualization caution:** separate resolution (`L`) effects from capacity (`N`) effects.

</details>

## Next

- [[Chapter 03 - Static Keyspace and router_map]]
- [[Chapter 09 - Evaluation (Measurement Doctrine)]]
- [[Chapter 12 - Glossary]]
