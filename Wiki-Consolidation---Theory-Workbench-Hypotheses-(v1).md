# Wiki Consolidation - Theory Workbench Hypotheses (v1)

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![POLICY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/policy.svg) ![GUIDE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/guide.svg)

**Stage:** Theory

This page defines VRAXION’s documentation “consolidation line”: how content moves from wild ideas into stable doctrine without letting the wiki become a status feed.

## TLDR

- **Theory** pages are consolidated, self-contained doctrine (evergreen, rarely edited).
- **Workbench** pages are mid-ground consolidation (drafts being promoted into theory).
- **Hypotheses** pages are wild ideas and intakes (non-evidence by default; tagged with M/E).

Status/progress lives in:
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]
- [[Hypotheses]]

## The three stages (definitions)

### Theory (consolidated)

Theory pages:
- are **self-contained** (external links only as optional evidence, usually collapsed),
- avoid “current/active/latest” phrasing and dates-as-truth,
- do not contain TODO blocks in the main flow,
- define contracts, invariants, and measurement doctrine.

Common badges: `CANONICAL`, `SPEC` / `PROTOCOL`, `EVIDENCE REQUIRED`.

### Workbench (consolidating)

Workbench pages:
- are drafts under consolidation into doctrine,
- explicitly list **open questions** and **next actions**,
- link out to Roadmap/Issues for task execution (the wiki is not the ticket system).

Common badges: `DRAFT` / `WIP` (+ domain tags).

### Hypotheses (wild)

Hypotheses pages:
- capture early ideas and research intakes,
- must include an epistemic boundary (“treat as hypothesis unless backed by artifacts”),
- should tag entries with M/E chips where useful.

Common badges: `HYPOTHESIS` (plus M/E chips inline), `NOTE`, `DRAFT`.

## Promotion flow (how content moves)

Promotion is how we “push the line forward” without rewriting history.

### Hypotheses → Workbench

Promote when you have:
- a test plan (what would falsify it),
- expected artifacts (logs/metrics/configs),
- a minimal measurement contract (objective + gates), even if it delegates to a baseline.

Leave behind provenance:
- Keep the original hypothesis/intake page.
- Add a short note: “Promoted to: …” with a link to the workbench page.

### Workbench → Theory

Promote when the content can be made:
- stable and self-contained (definitions + invariants + failure modes),
- readable without external links (repo links only optional evidence),
- non-time-sensitive (no live status claims).

Leave behind provenance:
- Keep the workbench draft, but replace the top with “Promoted to: …” and collapse the rest.

### Theory → LOCKED (rare)

LOCKED is reserved for “front door” pages where drift is dangerous (e.g., Home).
Most Theory pages should remain editable, but evergreen.

## Promotion checklist

Use this checklist before promoting content into Theory:

1) **Self-contained:** a reader can understand it without leaving the wiki.
2) **Definitions:** core terms are defined (or linked to [[Chapter 12 - Glossary]]).
3) **Contracts:** measurement/evidence posture is explicit (objective + gates + artifacts).
4) **Failure modes:** common confusions and failure signatures are addressed.
5) **No drift hooks:** no dates/“current status” claims.
6) **Navigation:** it links to the next stable page(s) and back to Home/Sidebar.

## Current map (this wiki today)

| Stage | Pages |
|---|---|
| Theory | [[Home]]; [[Chapter 01 - Vision and Scope]]; [[Chapter 02 - Architecture Overview]]; [[Chapter 03 - Static Keyspace and router_map]]; [Scaling Protocol (v1)](Scaling-Protocol---Resolution-Over-Reshuffling-(v1)); [GPU Chapter 01](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)); [[Chapter 08 - Telemetry (Mitosis Logs)]]; [[Chapter 09 - Evaluation (Measurement Doctrine)]]; [[Chapter 10 - Failure Modes (Ghost Block)]]; [[Chapter 12 - Glossary]]; [[Versioning]]; [[Provenance - Citation - Zenodo and IP SOP (v1)]]; [Wiki Policy](Wiki-Policy---Wiki-Is-Canonical-(v1)); [[Chapter 13 - Legacy Vault]] |
| Workbench | [[Workbench - Consolidation Queue (v1)]] |
| Hypotheses | [[Hypotheses]]; [Research Intake - VRA-43 (2026-02-05)](Research-Intake---VRA-43-Deep-Web-Research-2026-02-05); [Research Intake - Swarm Scaling (2026-02-05)](Research-Intake---Swarm-Scaling-Deep-Research-2026-02-05); [Research Intake - Swarm/Bus Postmortem (2026-02-05)](Research-Intake---Swarm-Bus-Postmortem-2026-02-05) |

Progress surfaces (dynamic, not part of the consolidation line):
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]

## Promotion queue (links to Roadmap/Issues)

The authoritative queue is the Roadmap board and Issues list:
- Roadmap (board): https://github.com/orgs/VRAXION/projects/4
- Issues: https://github.com/VRAXION/VRAXION/issues
- Public Update issues: https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update

Workbench landing page:
- [[Workbench - Consolidation Queue (v1)]]

