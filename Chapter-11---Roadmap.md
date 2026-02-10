# Chapter 11 - Roadmap

![ROADMAP](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/roadmap.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/status.svg)

## Public tracking (clean + consolidated)

The public-facing tracking surface is intentionally curated:

- Roadmap (Project): https://github.com/orgs/VRAXION/projects/4
- Releases: https://github.com/VRAXION/VRAXION/releases
- Public Update issues: https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update

The roadmap focuses on milestones and bundled "Public Updates" rather than mirroring every internal micro-ticket.

## Proof of progress

Public proof is:

- merged PRs on `main`
- tagged Releases with curated notes
- supporting Wiki pages and Pages landing

<details>
<summary>Chapter 1 "Ticket-Highway" gap analysis (2026-02-05)</summary>

This is a policy-oriented checkpoint: are we missing any tiles in the Chapter 1 pipeline, or is the work just not promoted/visible?

High-confidence conclusions:
- The "guardrails + reproducibility" half of Chapter 1 is already in place:
  - env lock + env.json
  - objective/stability contract
  - workload schema + workload_id
  - probe harness artifacts
  - VRAM breakdown
- The remaining work is the "predict → sweep → publish → limit" half:
  - VRA-35 capacity model (safe-start + max batch)
  - VRA-36 sweep envelope table
  - VRA-38/39 publication layer (named presets + final guide)
  - VRA-28 limiter consolidation (consumes the envelope; should not guess)

Promotion rule (keep backlog sane):
- Promote IDEAS → WALL only when it fills a missing Chapter 1 tile or eliminates a measurement validity risk.
- Otherwise keep it in IDEAS until it has a deterministic A/B plan and artifact-backed evidence.

Integrity note (internal):
- Source sha256: `87730A16E2CFF8BA1F183B875ED88A8BA99DB0E2234788FD65717E4149125799`

</details>

<details>
<summary>Feb 2026 Sprint outcomes (2026-02-08 to 2026-02-10)</summary>

34 sessions across 3 days. Key outcomes:

**Training / Model:**
- AGC diagnostic campaign completed (TOT-H007 E3): AGC unnecessary for single-being training
- AGC OFF bug identified: warmup floor clamp locks scale at 0.01
- Architecture migrated: GRU -> think_proj (7,759 -> 2,820 params)
- Generalization confirmed: 64.8% on assoc_clean without AGC
- Loss oscillation confirmed intrinsic to model, not AGC-related

**Swarm:**
- Fibonacci halving topology validated (107/107 tests)
- Ant ratio frontier surface created (VRA-78)
- Volume weighting fix applied to frequency separation

**Codebase:**
- Platinum Code consolidation to ~95% (Golden Code <-> Golden Draft alignment)
- Dashboard logging protocol standardized and made mandatory
- Log format locked: `step N | loss X.XXXXXX | acc=X.XXXX RD:X.XXXX traction=X.XXXX shard=0/0`

**Infrastructure:**
- CPU vs GPU profiled: CPU sufficient for tiny models (<5K params)
- RTX 4070 Ti SUPER capacity baselined

**Visualization:**
- Celestial pins 3D training visualization finalized
- 3-zone explorer UI (loss landscape, attention heatmap, weight distribution)

Full session record: [Session Log - Feb 2026 Sprint](Session-Log---Feb-2026-Sprint)

</details>

## Related

- Pages: https://vraxion.github.io/VRAXION/
- Wiki home: [[Home]]
- Versioning: [[Versioning]]
- Release Notes: [[Release Notes]]
- GPU Chapter #1: [GPU Chapter 01: Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

