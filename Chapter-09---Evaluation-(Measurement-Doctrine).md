# Chapter 09 - Evaluation (Measurement Doctrine)

![CANONICAL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/canonical.svg) ![PROTOCOL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/protocol.svg) ![EVIDENCE REQUIRED](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/evidence_required.svg) ![TELEMETRY](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/telemetry.svg) ![FAIL GATES](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/fail_gates.svg)

**Stage:** Theory

This page defines measurement doctrine so “bigger” doesn’t become “confounded”.

## Non-optional: pick a budget mode

Every sweep MUST declare which budget it holds fixed. Mixing budget modes produces fake conclusions.

- **iso-VRAM:** hold peak VRAM under a fixed cap (fast to operationalize; best for GPU capacity envelopes).
- **iso-params:** hold total parameters fixed (useful when comparing architectures or allocations).
- **iso-FLOPs/step:** hold runtime compute per step fixed (best when arguing “efficiency under constant compute”).

Rule:
- Pick exactly one budget mode per sweep and state it explicitly in the run summary.

## Required telemetry (per run)

At minimum, every run record MUST include:

- **Objective metric** (rankable scalar) for the sweep’s goal
- **Throughput** (samples/s, and tokens/s if defined)
- **Peak VRAM** (reserved and allocated) and the guardrail threshold used
- **Step-time distribution** (median + p95)
- **Stability gates** (PASS/FAIL + which gate triggered on FAIL)

When routing/experts matter, also log:
- **Expert usage distribution** (entropy, max-share/dominance, active-expert count)
- **Overflow/drop metrics** if per-expert capacity is enforced

## Two curves: systems-first, then intelligence

Treat evaluation as two curves, in order:

1) **Systems curve (fast path):** determine what is even runnable and stable under the chosen budget.
   - Throughput, peak VRAM, step-time tails, FAIL gates.

2) **Quality curve (slow path):** only after systems stability is established, measure task quality under a fixed step budget.
   - Quality metrics MUST be accompanied by the same artifact contract and stability gates.

Terminology rule (to prevent misreads):
- A systems frontier (VRAM/speed/gates) is not an intelligence frontier.
- A single synthetic task score can be a useful capability proxy, but it is not a general IQ claim.

If a run is unstable (fails gates), it is not evidence of progress.

## Sweep protocol

Use a two-stage sweep posture:

- **Coarse sweep:** 1 seed × short steps to map the shape and eliminate dead regions.
- **Confirmation:** rerun the best 2–3 cells with 3–5 seeds, full artifacts, and unchanged budget mode.

If results do not replicate across seeds under the same contract, treat the claim as unconfirmed.

<details>
<summary>Tie-in to GPU Chapter 01</summary>

[GPU Chapter 01 - Capacity Guardrails (ChanWidth=1)](GPU-Chapter-01---Capacity-Guardrails-(ChanWidth-1)) is the baseline for:
- an objective scalar for GPU capacity work,
- hard FAIL gates,
- and a minimum artifact bundle.

For any other evaluation, the same pattern applies:
- define the objective,
- define the gates,
- define the required artifacts,
before running.

</details>
