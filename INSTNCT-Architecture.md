# INSTNCT Architecture

**Architecture line:** INSTNCT ("instinct")

INSTNCT is the Vraxion architecture line for a gradient-free, self-wiring system. The central thesis is that a useful inference substrate can be built by growing, selecting, and governing computational structure instead of training one fixed dense topology end to end with backpropagation.

## Public Source Boundary

The repository `README.md` is the canonical public entrypoint. This wiki is a secondary explainer and archive.

Do not treat older wiki timeline entries as current implementation guidance unless the same claim is present in tracked code or current repo docs.

## Core Design Ideas

INSTNCT keeps these ideas separate:

| Layer | Role |
|---|---|
| Observation | External signal enters a bounded representation. |
| Candidate structure | The system searches for graph, rule, or operator structure that improves measurable behavior. |
| Proposal | Candidate changes are expressed as bounded updates rather than direct uncontrolled writes. |
| Agency / gate | A gate accepts, rejects, or defers updates using explicit evidence. |
| Flow / state | Accepted structure becomes part of the live substrate. |
| Evidence | Runs must emit partial state and reproducible artifacts while they run. |

The important engineering rule is that raw experimental output is not the same as promoted knowledge. A finding needs a clear scope, a reproducible artifact, and a claim boundary.

## Runtime Shape

Current public-facing descriptions should use this abstract shape:

```text
observation
  -> bounded feature or matrix representation
  -> candidate operators / graph changes
  -> proposal
  -> agency gate
  -> accepted state update
  -> auditable evidence
```

The exact implementation surface changes over time. The current public code path is whatever is tracked on `main` and documented by the repository README.

## Evidence Discipline

Vraxion evidence should satisfy:

- deterministic or replayable run setup,
- continuous partial writeout for long runs,
- explicit failure modes,
- no raw private data in public artifacts,
- scoped conclusions,
- and no promotion from one lucky run without adversarial or held-out checks.

## Claim Boundary

This architecture page does **not** claim that INSTNCT has already achieved:

- general language understanding,
- open-domain assistant readiness,
- production-trained weights,
- unrestricted autonomous self-improvement,
- final alignment guarantees,
- or consciousness.

It describes the public architecture direction and the evidence hygiene expected of the project.

## Read Next

- [Public Rust Surface](v5-Rust-Port-Benchmarks)
- [Research Archive](Timeline-Archive)
- [Day-to-Day Archive](Day-to-Day-Research-Timeline)
- [Consolidation Archive 2026-06-13](Consolidation-Archive-2026-06-13)
