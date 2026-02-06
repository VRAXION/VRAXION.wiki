# Hypotheses

![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/status.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg)

**Stage:** Hypotheses

This page tracks hypotheses and their current status. Treat everything here as
**hypothesis** unless backed by reproducible configs + artifacts.

Legend (internal shorthand):
- **Maturity:** M0 (captured) → M4 (production-stable)
- **Evidence:** E0 (speculation) → E5 (widely replicated)

Protocol anchors (read before proposing new scaling ideas):
- [Wiki Policy (Wiki is canonical)](Wiki-Policy---Wiki-Is-Canonical-(v1))
- [Scaling Protocol (Resolution over Reshuffling)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

## How to tag hypotheses (labels)

Use small labels to make scanning and triage easier.

Convention:
- Start each hypothesis with: `HYPOTHESIS` + `M*` + `E*`
- Add workflow labels only when useful: `IN PROGRESS` / `PARKED` / `BLOCKED`

Example (inline):

<img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/hypothesis.svg" alt="HYPOTHESIS" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/m0.svg" alt="M0" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/e0.svg" alt="E0" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/in_progress.svg" alt="IN PROGRESS" height="18" />

## Active / Near-horizon

### VRA-43 — Memory Stability via Deterministic Consistency + Noise Anneal

<img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/hypothesis.svg" alt="HYPOTHESIS" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/m0.svg" alt="M0" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/e0.svg" alt="E0" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/in_progress.svg" alt="IN PROGRESS" height="18" />

**Verdict:** PARTIAL KEEP (geometry parked).

**Keep (E1 probes):**
- **Deterministic 2-view consistency** (output-level first; avoid EMA teachers at E1).
- **Deterministic noise anneal** (step-scheduled gradient noise or early-dropout schedule).

**Park (inspiration only for now):**
- RiemannInfer-style geometry/path planning (inference-time, multi-stage, heavy).
- Curvature-triggered sharpness gating (speculative control loop).
- Anchor/prototype atlas (risk of assignment/routing instability).

**Next actions:** define + run two kill-fast A/B probes (E1), then promote only on
replicated wins (E2+).

Research intake:
[Research Intake - VRA-43 Deep Web Research (2026-02-05)](Research-Intake---VRA-43-Deep-Web-Research-2026-02-05)

Key references:
- RiemannInfer (Scientific Reports, 2026-01-29): https://www.nature.com/articles/s41598-026-37328-x
- Mean Teacher: https://arxiv.org/abs/1703.01780
- FixMatch: https://arxiv.org/abs/2001.07685
- Virtual Adversarial Training (VAT): https://arxiv.org/abs/1507.00677
- Gradient noise: https://arxiv.org/abs/1511.06807
- Dropout: https://jmlr.org/papers/v15/srivastava14a.html

### Swarm Scaling Invariants - Stable Routing + Sketch Bus Compression

<img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/hypothesis.svg" alt="HYPOTHESIS" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/m0.svg" alt="M0" height="18" /> <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/e0.svg" alt="E0" height="18" />

**Verdict:** CAPTURED (needs E1 probes).

Protocol: [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1))

**Keep (candidate probes):**
- **Stable routing under growth:** membership changes should only move a small fraction
  of routing keys (consistent hashing / HRW-style invariance).
- **Sketch bus compression:** allow "most nodes participate" cheaply by hashing node
  messages into a fixed-size bus; tune bucket count to trade off interference vs cost.
- **Multi-resolution / recursive hashing ("zoom")**: build a base sketch, then resketch
  a deterministic subset for 2-3 refinement levels.

Research intake:
[Research Intake - Swarm Scaling Deep Research (2026-02-05)](Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05)

Related intake:
[Research Intake - Swarm/Bus Postmortem (2026-02-05)](Research-Intake---Swarm-Bus-Postmortem-2026-02-05)

Clarifications:
- Phi is a reasonable controller constant (hysteresis / anti-resonance), but not an addressing law.
- Signed hashing is useful for unbiased sketching; unsigned hashing is better when you want "consensus accumulation" semantics.

Key references:
- Chord (consistent hashing): https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
- Rendezvous (HRW) hashing: https://en.wikipedia.org/wiki/Rendezvous_hashing
- Deep Sets (perm-invariant global summaries): https://arxiv.org/abs/1703.06114
