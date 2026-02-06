# Chapter 13 - Legacy Vault

![LEGACY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/legacy.svg) ![DEPRECATED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/deprecated.svg)

**Stage:** Theory

This chapter is the pressure-release valve for the Wiki: it preserves historical experiments, deprecated terminology, and superseded protocols **without** letting them pollute the canonical narrative.

The goal is not to “hide” old work — it is to keep the active surface clean and decision-complete.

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
- Any legacy link should be labeled clearly (e.g., “Legacy / historical only”).
- Legacy content is **not canonical**: do not cite it as a current protocol.

---

## Secret hygiene (never regress)

Do not place secrets (API keys, tokens, private credentials) in:
- the Wiki
- issues
- PR descriptions
- committed files
