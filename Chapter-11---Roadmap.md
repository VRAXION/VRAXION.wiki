# Chapter 11 - Roadmap

![ROADMAP](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/mono/roadmap.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/mono/status.svg)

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

## Related

- Pages: https://vraxion.github.io/VRAXION/
- Wiki home: [[Home]]
- Versioning: [[Versioning]]
- Release Notes: [[Release Notes]]
- GPU Chapter #1: [GPU Chapter 01: Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1))

