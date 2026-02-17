# Legacy Vault

![LEGACY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/legacy.svg) ![DEPRECATED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/deprecated.svg)

**Stage:** Theory

This page is the pressure-release valve for the Wiki: it preserves historical experiments, deprecated terminology, and superseded protocols **without** letting them pollute the canonical narrative.

The goal is not to "hide" old work — it is to keep the active surface clean and decision-complete.

---

## What belongs in the Legacy Vault

- Deprecated experiments and dead ends (kept for evidence and learning)
- Superseded terminology (old names, old mental models)
- Retired protocols (replaced by newer canonical rules)
- Historical notes that are valuable but no longer operational

---

## How to archive something (minimum template)

When parking content here (or creating a new legacy page), include:

- **Date** archived
- **Why** it was archived (what failed / what changed)
- **What replaced it** (link to the new canonical page)
- **Evidence links** (issues/PRs/artifacts) if they exist

---

## Linking policy (keep readers safe)

- Active pages may link to legacy content only as **optional context**, ideally inside `<details>` blocks.
- Any legacy link should be labeled clearly (e.g., "Legacy / historical only").
- Legacy content is **not canonical**: do not cite it as a current protocol.

---

## Secret hygiene (never regress)

Do not place secrets (API keys, tokens, private credentials) in:
- the Wiki
- issues
- PR descriptions
- committed files

---

## Archived Pages

| Date | Page | Why Archived | Replaced By | Extracted Content |
|------|------|-------------|-------------|-------------------|
| 2026-02-17 | [[Chapter 02 - Architecture Overview]] | Pre-Diamond Code architecture (router_map, experts, mitosis) superseded by LCX hash memory | [[Diamond Code v3 Architecture]] | Three-laws principle → "Design Principles" section in Architecture hub |
| 2026-02-17 | [[Chapter 03 - Static Keyspace and router_map]] | Static keyspace / router_map replaced by LCX SimHash routing | [[Diamond Code v3 Architecture]] | Minimal-disruption principle + diagnostic taxonomy → "Design Principles" section in Architecture hub |
| 2026-02-17 | [GPU Chapter 01 - Capacity Guardrails](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) | Leaf consolidated into Engineering hub. Golden Draft tool refs (VRA-35 verification, future ticket roadmap) removed as stale | [[Engineering]] | Capacity contracts, FAIL gates, VRAM budget, field evidence → Engineering §1. VRA-35 section + Golden Draft tool paths not extracted |
| 2026-02-17 | [[Chapter 09 - Evaluation (Measurement Doctrine)]] | Leaf consolidated into Engineering hub | [[Engineering]] | Budget modes, two-curve principle, sweep protocol → Engineering §2 |
| 2026-02-17 | [[Chapter 10 - Failure Modes (Ghost Block)]] | Leaf consolidated; FAIL gates deduplicated into single canonical list, TODO removed | [[Engineering]] | Ghost Block taxonomy, symptom table, response discipline → Engineering §3 |
| 2026-02-17 | [[Chapter 08 - Telemetry (Mitosis Logs)]] | LEGACY system superseded by Grafana + InfluxDB (2026-02-16). Principles extracted | [[Engineering]] | Telemetry purpose + quality principles → Engineering §4 |
