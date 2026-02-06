# Provenance - Citation - Zenodo and IP SOP (v1)

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![POLICY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/policy.svg) ![GUIDE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/guide.svg)

**Stage:** Theory

This page defines a lightweight SOP for **citation, archival provenance, and disclosure posture**.

## TLDR (what readers should do)

- If you use VRAXION in research, cite the Zenodo archive DOI:
  - https://doi.org/10.5281/zenodo.18332532
- Prefer the repo’s citation metadata as the source of truth:
  - `CITATION.cff` (repo root)
- For reproducibility claims, also cite:
  - a specific GitHub release tag, and
  - the corresponding Zenodo record for that release (when available).

Primary public surfaces:
- Releases: https://github.com/VRAXION/VRAXION/releases
- Repo: https://github.com/VRAXION/VRAXION
- Pages landing: https://vraxion.github.io/VRAXION/

## Zenodo DOI states (reserved vs published)

Zenodo can show a DOI before a record is fully published.

Operational rule:
- Treat a DOI as **provisional** until it resolves to a public Zenodo landing page with metadata.

Fast check:
- Open: `https://zenodo.org/doi/<DOI>`
  - If it resolves to a public record page, it is published and citable.

## Version DOI vs concept DOI

Zenodo commonly provides two DOI “types”:

- **Version DOI:** points to a specific immutable release snapshot (best for reproducibility and benchmarks).
- **Concept DOI:** points to the family of all versions (best for “always latest”, but not pinned).

Decision rule:
- Use **Version DOI** for any claim that must be reproducible.
- Use **Concept DOI** only when you explicitly want “latest” and accept that contents evolve.

## Publication pipeline (repeatable checklist)

Goal: create an immutable evidence chain for each milestone release.

1) Create a GitHub release (tag + release notes).
2) Ensure Zenodo archiving exists for that release (ideally via GitHub integration).
3) Confirm the Zenodo record is published and the DOI resolves publicly.
4) Update `CITATION.cff` (and any citation notes) with the appropriate DOI(s).
5) Keep the wiki up to date with any protocol-level changes (canonical first).

## IP posture options (non-legal, high-level)

This section is process guidance, not legal advice.

Pick one posture before publishing new core mechanism details:

- **Patent-first:** file before public disclosure, then publish.
- **Defensive-publication-first:** publish enabling detail early to establish prior art.
- **Trade-secret-first:** keep details private and rely on secrecy/controls.

If you are unsure, treat “publish now” as choosing defensive publication by default.
