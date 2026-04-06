# INSTNCT Architecture

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-instnct-spiral.png" alt="INSTNCT spiral logo" width="320">
</p>

**Architecture line:** `INSTNCT` /ˈɪnstɪŋkt/ ("instinct")

VRAXION /vræk.ʃən/ is building **INSTNCT**: a gradient-free self-wiring architecture that learns by changing its own graph instead of training a fixed layer stack with backpropagation.

> **Core thesis**
>
> **Inference emerges as the fixed point of destructive interference.**
>
> Signal enters a recurrent substrate, competing paths suppress one another through destructive interference, and the surviving pattern is read out as inference. This is the active framing for the architecture line, not a claim that every sub-part of the thesis is already shipped or fully proved.

This page is the implementation-facing architecture surface: what the current line is, what is fixed, what is learnable, and which alternatives are validated but not yet promoted. For the broader theory line, see [Theory of Thought](Theory-of-Thought). For the current public summary, see [Vraxion Home](Home). For chronology, reversals, bug-fix history, and research protocol, see [Research Process & Archive](Timeline-Archive).

## At a Glance

- **Current mainline:** [`instnct/model/graph.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/model/graph.py) is the canonical shipped code path.
- **Main learnable object:** the hidden directed graph plus compact per-neuron parameters such as `theta`, `channel`, and `decay`/timing behavior.
- **Current mainline I/O:** fixed projection-style input/output interfaces.
- **Validated alternative:** tentacle I/O exists as a validated direction, but is not yet promoted into the shipped mainline.
- **Status rule:** if something is not shipped in code, it belongs under **Validated finding** or **Experimental branch**, not as a live default.

## Use This Page When

- you need the current architecture in one screen
- you need to know what is fixed, what is learnable, and what persists across ticks
- you need the shipped facts before reading the experiment chronology

## What Makes INSTNCT Different

Most neural systems learn by adjusting many weights inside a fixed topology. INSTNCT changes the learnable object itself: the hidden graph can be rewired, compact neuron parameters can change, and runtime state persists across ticks.

Current mainline in one sentence:

> fixed I/O projections + self-wiring hidden graph + persistent state + mutation-selection training

In practice that means:

- input is injected through a fixed interface
- signal propagates through a sparse signed recurrent graph
- neurons keep charge/state across ticks instead of resetting after one pass
- topology and compact neuron parameters are mutated and selected
- inference is read out from the resulting state pattern, not from a fixed feedforward stack

Under the current thesis, that recurrent structure is not just storage. It is a filter on propagation: incompatible paths cancel, compatible paths persist, and the residue is what gets read out.

## Architecture In One Screen

**Current mainline (projection-style I/O):**

```text
input -> input_projection -> hidden signed graph -> output_projection -> output
              persistent charge/state across ticks
```

**Validated alternative (tentacle I/O):**

```text
input -> first V neurons -> hidden graph -> last V neurons -> output
         (1:1 inject)       (mask edges     (charge = logits)
                             learn routing)
```

The tentacle line matters because it moves I/O routing from frozen projections into the evolvable mask itself. In the tested H=256 sweep, that direction beat the older holographic/projection baseline, but it is still a validated alternative rather than the shipped default. Use [Vraxion Home](Home) for the current public summary and [Research Process & Archive](Timeline-Archive) for the exact run history and status trail.

Mutation-selection loop at a glance:

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/instnct-at-a-glance-training.png" alt="Mutation-selection training loop at a glance" width="740">
</p>

## Current Shipped Facts

| Topic | Current state |
|---|---|
| Canonical code path | [`instnct/model/graph.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/model/graph.py) |
| Current first-class public recipe on `main` | [`instnct/recipes/train_english_1024n_18w.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_english_1024n_18w.py) |
| Current secondary validation recipe on `main` | [`instnct/recipes/train_wordpairs_loglik.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_wordpairs_loglik.py) |
| Mainline runtime behavior | per-neuron `theta`, persistent charge/state across ticks, nonnegative charge, temporal modulation |
| Current public evidence summary | [Vraxion Home](Home) |
| Canonical research chronology surface | [Research Process & Archive](Timeline-Archive) |

## What Is Fixed vs Learnable

| Component | Current status |
|---|---|
| `input_projection` | Fixed projection-style input interface on current mainline. Tentacle/SDR-heavy alternatives exist as validated findings, not shipped defaults. |
| `output_projection` | Fixed projection-style output interface on current mainline. Output alternatives are tracked as evidence, not promoted defaults. |
| Hidden graph / mask | Learnable recurrent structure. This is the main object evolution changes. |
| `theta` | Learnable per-neuron firing/selectivity control on mainline. |
| `channel` | Learnable per-neuron temporal lane on mainline. |
| `polarity` | Learnable excitatory/inhibitory sign. |
| `decay` / timing behavior | Mainline uses a baked compact runtime form; broader variants belong on the evidence board. |
| Charge / state | Runtime state that changes while the model runs and persists across ticks. |

The architecture rule of thumb is simple:

> keep the recurrent structure and compact neuron roles learnable; keep the public surface explicit about what is fixed, what is validated, and what is still experimental.

## Related Theory

The architecture page and the theory page are intentionally different:

- [Theory of Thought](Theory-of-Thought) explains the framing: structured chaos, navigable infinity, and destructive interference.
- This page explains the implementation-facing architecture line.
- [Vraxion Home](Home) summarizes the current public evidence surface.
- [Research Process & Archive](Timeline-Archive) carries the research protocol, chronology, and older validated carry-over.

If the theory page and the current implementation or chronology surfaces ever feel misaligned, the implementation-facing surface and chronology win for promotion status.

## Evidence Around This Line

| Topic | Why it matters | Status |
|---|---|---|
| Charge ReLU / nonnegative charge | Current forward path already uses nonnegative charge dynamics | Current mainline |
| Binary Mask / multiply-free path | Binary `{0, 1}` mask already ships in the multiply-free forward path | Current mainline |
| triangle-derived fixed schedule line | Current public English recipe already rides the strongest fixed schedule branch | Validated finding |
| voltage medium leak schedule | Strongest schedule result in the older mainline evaluation line | Validated finding |
| V5 forward-pass mismatch fix | The current English recipe now delegates to the canonical rollout path instead of a divergent local forward pass | Validated finding |
| Hub-inhibitor architecture — FlyWire validation | Matches FlyWire inhibitory ratio and 2x fan-out pattern at the tested scales | Validated finding |
| Binary weight sufficiency — FlyWire validation | Topology dominated edge precision at the tested scales | Validated finding |
| Tick = diameter rule | Tick budget tracks graph diameter rather than arbitrary depth | Validated finding |
| tentacle I/O | Moves routing into the learnable mask and beat the older projection baseline in tested sweeps | Validated finding |
| window=2 input superposition | Strongest current task-learning injection result so far | Validated finding |
| word-pair log-likelihood eval | Strongest current task-memory evaluation surface so far | Validated finding |
| Zero-Theta Trap | Relay-floor theta remains load-bearing; zero blocks useful propagation | Validated finding |
| context-dependent task learning | Main active build target for stronger nontrivial tasks | Experimental branch |

For chronology, archived sweep carry-over, reversals, and run contract, use [Research Process & Archive](Timeline-Archive). For Rust-lane parity, validation, and benchmark evidence, use [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks).

## Current Verification Surfaces

- [Vraxion Home](Home) — current public evidence summary and surface policy
- [Research Process & Archive](Timeline-Archive) — protocol, chronology, fixes, reversals, and archive trail
- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) — Rust lane parity, validation checkpoints, design notes, and benchmarks
- [`README.md`](https://github.com/VRAXION/VRAXION/blob/main/README.md) — code-facing repo front door

## Read Next

- [VRAXION Home](Home)
- [Theory of Thought](Theory-of-Thought)
- [Research Process & Archive](Timeline-Archive)
- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks)
