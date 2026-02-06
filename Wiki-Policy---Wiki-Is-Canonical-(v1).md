# Wiki Policy --- Wiki Is Canonical (v1)

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![POLICY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/policy.svg) ![PROTOCOL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/protocol.svg)

**Stage:** Theory

This page is a **written rule** for all agents/contributors working on VRAXION.

## Canonical Rule (Non-Negotiable)

- The **GitHub Wiki is the canonical documentation** for VRAXION's narrative, protocols, hypotheses, and onboarding.
- Repo files (README/docs/*.md) are **implementation artifacts**. They may exist, but the Wiki must remain readable without them.
- A reader MUST be able to understand "what VRAXION is doing and why" by staying inside the Wiki.

## No-File-Linking Rule (Self-Contained Pages)

- Wiki pages MUST be **self-contained**:
  - Repo links are allowed only as **optional evidence** ("Implementation reference"), never as required reading.
  - If a repo doc is important (contracts, schemas), mirror its essential content inline in the Wiki.
- If a page includes a repo link, it MUST also include a short inline summary so the link is not a dependency.

## Structure Rule (Dense, Navigable, Not Fragmented)

- Prefer fewer pages with collapsible sections over many tiny pages.
- For long content, use GitHub-supported collapsibles:

<details>
<summary>Example: Collapsible section</summary>

This content is optional to read on first pass.

</details>

## Home Page Stability Rule (Locked)

- The Wiki Home page is an intentionally stable “front door”.
- Edit Home only for:
  - changes to core narrative/definitions/contracts, or
  - structural navigation changes that can’t be expressed elsewhere.
- Status/progress belongs in:
  - [[Chapter 11 - Roadmap]]
  - [[Release Notes]]
  - [[Hypotheses]]

Enforcement:
- Home contains the sentinel `HOME_LOCKED_V2`.
- CI enforces the sentinel + required headings to prevent accidental drift.

## Consolidation Line (Theory → Workbench → Hypotheses)

VRAXION maintains a 3-stage consolidation pipeline so the wiki can grow without becoming a status feed.

Definitions:
- **Theory:** consolidated, evergreen doctrine (self-contained; rarely edited).
- **Workbench:** mid-ground consolidation (drafts being promoted into theory; explicit open questions + next actions).
- **Hypotheses:** wild ideas + intakes (non-evidence by default; tagged with M/E).

Rules:
- Theory pages MUST avoid “current/active/latest” phrasing, dates-as-truth, and TODO blocks in the main flow.
- Workbench pages MUST include “Open questions” and “Next actions” (and link to Roadmap/Issues for execution).
- Hypotheses pages MUST include an epistemic boundary and should use M/E tagging where useful.

Promotion rule (how something becomes Theory):
- It must be self-contained (readable without repo links).
- It must define key terms (or link to [[Chapter 12 - Glossary]]).
- It must state its evidence posture (objective + gates + artifacts), even if it delegates to a baseline.
- It must address common confusions/failure modes.

Status/progress belongs in:
- [[Chapter 11 - Roadmap]]
- [[Release Notes]]
- [[Hypotheses]]

Canonical map:
- [[Wiki Consolidation - Theory Workbench Hypotheses (v1)]]

Optional internal shorthand (avoid bureaucracy):
- **Maturity:** M0 (captured) → M4 (production-stable)
- **Evidence:** E0 (speculation) → E5 (widely replicated)

## Agent Update Rule (Workflow)

- When work completes (ticket/PR), agents SHOULD:
  1) Update the Wiki first (protocol/hypothesis/runbook impact),
  2) Then link the PR/issue as evidence (optional),
  3) Only then consider repo doc changes (if strictly necessary).

## Drift Rule (Avoid Wiki/Repo Contradictions)

- If the Wiki and repo docs disagree, treat it as a bug:
  - Update the Wiki to reflect the intended truth,
  - Add an explicit note in the Wiki if repo behavior differs ("implementation mismatch"),
  - Prefer fixing repo behavior later via a dedicated ticket.

## Secret Hygiene Rule

- NEVER paste API keys, credentials, or private tokens into:
  - the Wiki
  - issues
  - PR descriptions
  - committed files

If a secret is required for automation, it must live in local environment variables or non-tracked secret stores.

