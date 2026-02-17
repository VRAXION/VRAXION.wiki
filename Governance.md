<!-- GOVERNANCE_HUB_V1 -->

# Governance

[![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg)](Governance) [![POLICY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/policy.svg)](Governance) [![PROTOCOL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/protocol.svg)](Governance)

**Stage:** Theory
This page consolidates all wiki governance: canonical rules, consolidation pipeline, versioning, provenance/IP, and page templates.

---

## Wiki Policy (canonical rules)

The **GitHub Wiki is the canonical documentation** for VRAXION's narrative, protocols, hypotheses, and onboarding. Repo files (README/docs/*.md) are implementation artifacts.

### Canonical Rule (non-negotiable)
- A reader MUST be able to understand "what VRAXION is doing and why" by staying inside the Wiki.
- Repo links are allowed only as **optional evidence**, never as required reading.
- If a repo doc is important, mirror its essential content inline in the Wiki.

### Structure Rule
- Prefer fewer pages with collapsible sections over many tiny pages.
- Use GitHub-supported `<details>` blocks for long optional content.

### Home Page Stability
- Home is an intentionally stable "front door". Edit only for core narrative/contract/navigation changes.
- Status/progress belongs in [[Chapter 11 - Roadmap]] / [[Release Notes]] / [[Hypotheses]].
- Enforcement: Home contains the sentinel `HOME_LOCKED_V2`; CI enforces required headings.

### Agent Update Workflow
When work completes (ticket/PR), agents SHOULD:
1. Update the Wiki first (protocol/hypothesis/runbook impact),
2. Then link the PR/issue as evidence (optional),
3. Only then consider repo doc changes (if strictly necessary).

### Drift Rule
If the Wiki and repo docs disagree, treat it as a bug:
- Update the Wiki to reflect the intended truth.
- Add an explicit note if repo behavior differs ("implementation mismatch").
- Fix repo behavior later via a dedicated ticket.

### Secret Hygiene
NEVER paste API keys, credentials, or private tokens into the Wiki, issues, PR descriptions, or committed files. Secrets live in local environment variables or non-tracked secret stores.

---

## Consolidation Pipeline (Theory / Workbench / Hypotheses)

VRAXION maintains a 3-stage consolidation pipeline so the wiki can grow without becoming a status feed.

### Stage Definitions

| Stage | Purpose | Rules |
|-------|---------|-------|
| **Theory** | Consolidated, evergreen doctrine. Self-contained, stable definitions and contracts. | No "current/active/latest" phrasing. No TODOs in main flow. External links collapsed as optional evidence. |
| **Workbench** | Mid-stage consolidation. Drafts being promoted into Theory. | MUST include "Open questions" and "Next actions". Links to Issues/Roadmap for execution. |
| **Hypotheses** | Exploratory ideas and intakes. Non-evidence by default. | MUST include epistemic boundary. Use M/E tagging where useful. |

### Promotion Flow

**Hypotheses → Workbench** requires:
- Test plan + explicit falsifier
- Minimum artifact contract
- Tracking link (issue/PR)

**Workbench → Theory** requires:
- Stable definitions/invariants
- Self-contained explanation (readable without repo links)
- Confounds + failure modes documented
- No time-sensitive status phrasing

**Theory → LOCKED** (rare): only for front-door surfaces where drift is costly (e.g., `Home.md`).

### Promotion Checklist

1. Stage label is explicit.
2. Page has a clear one-line purpose.
3. Definitions and terms are anchored (or link to [[Glossary]]).
4. Evidence posture is explicit (objective + gates + artifacts).
5. Failure/confound posture is explicit.
6. Navigation links are present (forward + backward).

### M/E Tagging (optional shorthand)

- **Maturity:** M0 (captured) → M1 (structured) → M2 (tested) → M3 (production-ready) → M4 (production-stable)
- **Evidence:** E0 (speculation) → E1 (anecdotal) → E2 (single reproducible) → E3 (multi-seed confirmed) → E4 (peer-reviewed) → E5 (widely replicated)

---

## Versioning

VRAXION uses a three-part version: **`MAJOR.MINOR.BUILD`**

Source of truth: `VERSION.json` (repo root).

| Component | Increments when | Resets |
|-----------|----------------|--------|
| `BUILD` | Every merged "ticket completion" PR (fast/beta cadence) | Never |
| `MINOR` | Curated public updates (BUILD unchanged) | Never |
| `MAJOR` | Lifetime milestones (MINOR resets to 0; BUILD unchanged) | MINOR → 0 |

<details>
<summary>Examples</summary>

- `2.10.574` — MAJOR=2, MINOR=10, BUILD=574
- After one merged ticket: `2.10.575`
- After a curated public update: `2.11.575` (BUILD unchanged)

This cadence tracker does not replace historical public release tags (e.g., `v1.0.0` was a canonical snapshot release).

</details>

---

## Provenance & Citation

### Cite VRAXION

- Zenodo archive DOI: https://doi.org/10.5281/zenodo.18332532
- Source of truth: `CITATION.cff` (repo root)
- For reproducibility: cite a specific GitHub release tag + corresponding Zenodo record.

### Zenodo DOI Types

- **Version DOI:** immutable release snapshot (use for reproducible claims).
- **Concept DOI:** family of all versions (use when "latest" is acceptable).
- Fast check: `https://zenodo.org/doi/<DOI>` — if it resolves to a public record, it's published and citable.

### Publication Pipeline

1. Create a GitHub release (tag + release notes).
2. Ensure Zenodo archiving exists for that release.
3. Confirm DOI resolves publicly.
4. Update `CITATION.cff` with appropriate DOI(s).
5. Update the Wiki with any protocol-level changes (canonical first).

### IP Posture (process guidance, not legal advice)

Pick one posture before publishing new core mechanism details:

| Posture | Action |
|---------|--------|
| Patent-first | File before public disclosure, then publish. |
| Defensive-publication-first | Publish enabling detail early to establish prior art. |
| Trade-secret-first | Keep details private; rely on secrecy/controls. |

If unsure, treat "publish now" as choosing defensive publication by default.

---

## Page Templates

Copy/paste skeletons for consistent pages along the consolidation line.

<details>
<summary>Theory page template (consolidated)</summary>

**Badges (example):**
`![CANONICAL](...) ![SPEC](...)`

**Stage:** Theory

**Rules (non-negotiable):**
- No "current/active/latest" phrasing.
- No TODO blocks in the main flow.
- External links only as optional evidence (prefer collapsed).

**Recommended headings:**
- `## TLDR`
- `## Definitions`
- `## Invariants / contracts`
- `## Failure modes / common confusions`
- `## Next (stable links)`

</details>

<details>
<summary>Workbench page template (consolidating)</summary>

**Badges (example):**
`![DRAFT](...) ![NOTE](...)`

**Stage:** Workbench

**Required headings (exact):**
- `## What survives triage`
- `## Open questions`
- `## Next actions (links to Issues/Project)`
- `## Promotion checklist (to become Theory)`

**Guidance:** Put TODOs here, not in Theory pages. Link to Roadmap/Issues; don't duplicate ticket detail.

</details>

<details>
<summary>Hypotheses page template (wild)</summary>

**Badges (example):**
`![RESEARCH](...) ![NOTE](...) ![DRAFT](...)`

**Stage:** Hypotheses

**Required content:**
- Epistemic boundary line near the top.
- M/E tagging convention (if listing hypotheses).

**Recommended headings:**
- `## What survives triage`
- `## Hypotheses`
- `## References`

</details>

---

## Wiki Structure Map

**30 pages total** (down from 34; Wave 1 + Wave 2 consolidation). 5 pages merged into Governance, 4 merged into Engineering, 6 archived as stubs.

| Stage | Count | Pages |
|-------|-------|-------|
| Theory | 9 | Home, Ch01 Vision, Diamond Code v3, Scaling Protocol, Engineering, Glossary, Legacy Vault, Governance (this page), Proven Findings |
| Workbench | 1 | Workbench - Consolidation Queue |
| Hypotheses | 5 | Hypotheses, Theory of Thought, 3x Research Intakes |
| Dynamic | 7 | Roadmap, Release Notes, 3x Session Logs, Ant Ratio Frontier, Diamond Code Sprint |
| Archived | 6 | Ch02 Architecture Overview, Ch03 Static Keyspace, GPU Ch01, Ch09 Evaluation, Ch10 Failure Modes, Ch08 Telemetry (all stubs) |
| Meta | 1 | Wiki Graph (consolidation tracker) |

Live consolidation tracker: [[Wiki Graph]]

### Execution Links

- Roadmap board: https://github.com/orgs/VRAXION/projects/4
- Issues: https://github.com/VRAXION/VRAXION/issues
- Public Update issues: https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update
- Workbench queue: [[Workbench - Consolidation Queue (v1)]]
