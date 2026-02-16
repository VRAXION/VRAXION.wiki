# Workbench - Consolidation Queue (v1)

![DRAFT](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/draft.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg) ![STATUS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/status.svg)

**Stage:** Workbench

This page is the mid-ground: items under consolidation into Theory. The wiki is not the ticket system, so detailed work lives in Roadmap/Issues; this page stays short and points to the right surfaces.

## What survives triage

The workbench holds:
- drafts being promoted into stable doctrine (Theory),
- missing doctrine tiles identified by the Roadmap gap analysis,
- “needs verification” items that require artifacts before promotion.

Canonical stage system:
- [[Wiki Consolidation - Theory Workbench Hypotheses (v1)]]

## Open questions

- Which hypotheses/intakes have enough structure to become a Workbench page (test plan + artifacts)?
- Which Theory pages need a “double-explained” pass (common confusions + failure signatures)?
- Which evidence contracts need to be mirrored inline (to keep the wiki self-contained)?

## Next actions (links to Issues/Project)

Authoritative tracking surfaces:
- Roadmap (board): https://github.com/orgs/VRAXION/projects/4
- Issues: https://github.com/VRAXION/VRAXION/issues
- Public Update issues: https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update

Current priority ticket pack (Eval/IQ ladder v0):
- VRA-79: https://github.com/VRAXION/VRAXION/issues/69
- VRA-80: https://github.com/VRAXION/VRAXION/issues/70
- VRA-81: https://github.com/VRAXION/VRAXION/issues/71
- VRA-82: https://github.com/VRAXION/VRAXION/issues/72
- VRA-83: https://github.com/VRAXION/VRAXION/issues/73
- VRA-84: https://github.com/VRAXION/VRAXION/issues/74

Recommended workflow:
1) Open an issue or Roadmap card for the consolidation item.
2) Implement/verify with artifacts (as required by the relevant contract).
3) Promote content into Theory and leave provenance behind.

## Feb 2026 Sprint triage items

Sourced from 34-session sprint (Feb 8-10, 2026). Full record: [Session Log - Feb 2026 Sprint](Session-Log---Feb-2026-Sprint)

**Ready for immediate work:**

- **AGC OFF bug fix** (`agc.py` warmup floor clamp)
  - The warmup floor clamp locks AGC scale at 0.01 even when AGC is disabled
  - Fix: remove or gate the floor clamp behind `agc_enabled` flag
  - Verification: probe run with AGC OFF should show scale = 0.0 (not 0.01)
  - Status: still open in Diamond Code (band clamp [0.5, 1.0] workaround in place)

- ~~**Architecture migration chapter** (GRU -> think_proj)~~ — Superseded by [[Diamond Code v3 Architecture]]

**Candidates for Workbench pages:**

- **Swarm chapter** (Fibonacci halving + volume weighting)
  - 107/107 tests, ant ratio frontier exploration, volume weighting fix
  - Needs: consolidated measurement artifacts, failure mode analysis

- **Dashboard protocol promotion**
  - Currently enforced via CLAUDE.md; should become a Workbench page with formal spec
  - Log format, launch sequence, parser contract, failure signatures

## Feb 14-16 Sprint triage items

Sourced from Diamond Code v3 consolidation sprint. Full record: [Session Log - Feb 14-16, 2026](Session-Log-Feb-14-16-2026)

**Promoted to Theory (done):**

- ~~Score Margin telemetry~~ → [[Proven Findings]] PF-009
- ~~LCX architecture decision (one level + grow)~~ → [[Proven Findings]] PF-004
- ~~Phase A/B learning pattern~~ → [[Proven Findings]] PF-006
- ~~Jump gate instability~~ → [[Proven Findings]] PF-008
- ~~batch x tt multiplicative scaling~~ → [[Proven Findings]] PF-007

**Still open:**

- **Wire `resize_lcx()` into controls.json** for live slot expansion from Grafana
- **Automatic plateau detection** for stage advancement (Alpha → Beta → Gamma...)
- **num_bits expansion testing** (8 → 62) — Phase B must work first
- **AMP/fp16 probe** for ~2 GB VRAM savings
- **Grafana INPUT/OUTPUT visualization panels**

## Promotion checklist (to become Theory)

A Workbench page is ready to promote into Theory when it has:

- A clear TLDR + definitions
- A measurement/evidence posture (objective + gates + artifacts)
- A failure/diagnostic section
- No TODO blocks in the main flow
- External links only as optional evidence (prefer collapsed)
