# Versioning

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![GUIDE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/guide.svg) ![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg)

**Stage:** Theory

VRAXION uses a three-part version: `MAJOR.MINOR.BUILD`.

Source of truth (repo root):

- `VERSION.json`

This cadence tracker does **not** replace historical public release tags (for example `v1.0.0` was a canonical snapshot release).

## Rules (decision complete)

- `BUILD` increments on every merged "ticket completion" PR (fast/beta cadence).
- `MINOR` increments only for curated public updates (BUILD unchanged).
- `MAJOR` increments only for lifetime milestones (MINOR resets to 0; BUILD unchanged).

## How to read it

- `MAJOR` = era-level milestone
- `MINOR` = curated public update series (bundles of changes)
- `BUILD` = continuous merged progress counter

## Examples

- `2.10.574` (MAJOR=2, MINOR=10, BUILD=574)
- After one merged ticket completion: `2.10.575`
- After a curated public update: `2.11.575` (BUILD unchanged)
