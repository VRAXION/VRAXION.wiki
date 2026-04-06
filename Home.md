# VRAXION Wiki

> **VRAXION** /vræk.ʃən/ ("VRAK-shun") — **INSTNCT** /ˈɪnstɪŋkt/ ("instinct")

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-home-hero.jpg" alt="VRAXION front-door illustration" width="740">
  <br>
  <em>The engineering of the "I"</em>
</p>

VRAXION is building **INSTNCT**: a gradient-free self-wiring architecture that learns by changing its own directed graph instead of running backpropagation through a fixed topology.

> **Core thesis**
>
> **Inference emerges as the fixed point of destructive interference.**
>
> Signal enters a structured recurrent substrate, incompatible propagation paths cancel through destructive interference, and the surviving pattern — the fixed point — is read out as inference. This generalizes the older loop-era framing without claiming that every result on `main` has already proved the full thesis.

This is the lean technical reference for the public stack. Use [Pages](https://vraxion.github.io/VRAXION/) for the polished front door, the repo [README.md](https://github.com/VRAXION/VRAXION/blob/main/README.md) for the code-facing front door, and this wiki for the fastest orientation to what is current.

For the canon chronology, latest findings, and inline evidence trail, start with [Timeline & Archive](Timeline-Archive).

## At a Glance

- **Current canonical public release:** [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0) (`stable`)
- **Next public milestone:** preparation toward `v5.0.0 Public Beta`
- **Internal code path:** [`instnct/`](https://github.com/VRAXION/VRAXION/tree/main/instnct) (repo path, not the release label)
- **Current mainline:** [`instnct/model/graph.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/model/graph.py) is the canonical shipped code path on `main`.
- **Current recipe candidate on `main`:** [`instnct/recipes/train_english_1024n_18w.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_english_1024n_18w.py) is still the strongest public English recipe candidate.
- **Public lane policy:** English is the only first-class public lane on `main`; task-memory and GPU remain secondary validation surfaces.
- **Best validated evidence right now:** voltage medium leak remains the strongest schedule result at `22.11%` peak / `21.46%` plateau.
- **Best edge-quality signal right now:** sign+mag + magnitude resample reached `18.69%` at `155` edges (`q=0.121`), but is still unpromoted.
- **Best task-memory signal right now:** word-pair log-likelihood eval reached `23.8%`, beating bigram cosine at `18.8%`.
- **Current next target:** context-dependent task learning is now the main active build target, especially windowed input injection and word-pair memory probes.
- **Current chronology surface:** [Timeline & Archive](Timeline-Archive) is the latest-first canon history and inline evidence surface.
- **Rust/v5 lane:** `instnct-core` now covers the core mutation/evolution infrastructure; Rust validation, design, and benchmark details live on [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks).

## Use This Page When

- you need the current public stack in one screen
- you need the distinction between shipped code, validated evidence, and active experimental work
- you need the right next page without reconstructing it from issue traffic

Use this stack map to jump by question, not by page name.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-public-stack-map.png" alt="VRAXION public stack hierarchy" width="740">
</p>

## What VRAXION Is

VRAXION is both a company and an engineering effort built around one architecture line: passive I/O projections, a self-wiring signed hidden graph, persistent internal state across ticks, and mutation-selection training instead of backpropagation through the graph.

The current architecture page is [INSTNCT Architecture](INSTNCT-Architecture).

INSTNCT core anatomy at a glance:

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/instnct-at-a-glance-core.png" alt="INSTNCT core anatomy at a glance" width="740">
</p>

## Long-Horizon Mission

VRAXION exists to advance machine consciousness as an engineering reality, and to ensure that the underlying mechanisms can endure beyond any single institution, deployment, or era.

In public technical terms, that long-horizon goal is framed as recursive verification, self-checking, and self-refinement that can be instrumented rather than treated as a black box.

This is an ambition and a research direction, not a claim of achieved sentience. The active public standard remains the same: architecture claims, evidence claims, and shipped code must stay distinguishable.

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/long-horizon-mission.jpg" alt="Long-horizon mission illustration" width="592">
  <br>
  <em>Through destructive topological interference, signal resolves into inference.</em>
</p>

## Current Public Stack

- Architecture line: `INSTNCT`
- Current first-class public recipe on `main`: [`instnct/recipes/train_english_1024n_18w.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_english_1024n_18w.py) (`8` ticks, triangle-derived `2 add / 1 flip / 5 decay`)
- Current secondary validation recipe on `main`: [`instnct/recipes/train_wordpairs_loglik.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_wordpairs_loglik.py)
- Current public evidence summary lives here on `Home`, with implementation-facing promotion status on [INSTNCT Architecture](INSTNCT-Architecture).
- Mainline implementation includes per-neuron `theta` / `decay` and nonnegative charge dynamics.
- Retired exploratory surfaces and bulky raw dumps are tracked through [Timeline & Archive](Timeline-Archive), not active `main`.

Anything not actually shipped in the canonical code path must be labeled as a **Validated finding** or **Experimental branch**, not as a live default.

## Strongest Current Signals

| Topic | Label | Why it matters |
|---|---|---|
| Charge ReLU | Current mainline | Nonnegative charge dynamics already ship in the forward path |
| triangle-derived `2 add / 1 flip / 5 decay` schedule | Validated finding | Promoted into the current English recipe candidate on `main`, not `graph.py` defaults |
| sign+mag + magnitude resample | Validated finding | Best edge-quality result in the current edge-format sweep; not yet promoted into the current recipe candidate |
| voltage medium leak schedule | Validated finding | Strongest schedule result so far |
| window=2 input superposition | Validated finding | Strongest current task-learning input result so far; not yet promoted into the canonical recipe |
| word-pair log-likelihood eval | Validated finding | Strongest current task-memory evaluation surface so far; not yet promoted into the canonical mainline |
| context-dependent task learning | Experimental branch | Main active build target now, not current mainline |
| CSR skip-inactive (Rust v5) | Validated finding | 8.7x speedup at H=256, 19x at H=512 — evaluation is no longer the bottleneck |
| learnable int8 W beats fixed W (Rust v5) | Validated finding | 3-seed mean `16.7%` with `0.6pp` spread — the Rust language lane now has a reproducible projection result |

Use [INSTNCT Architecture](INSTNCT-Architecture) for implementation-facing promotion status, [Timeline & Archive](Timeline-Archive) for historical carry-over, and [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) for Rust validation history.

<details>
<summary>Status Taxonomy</summary>

- **Current mainline**: what is actually shipped in code on `main`.
- **Validated finding**: an experiment-backed result that has not been promoted into the canonical code path yet.
- **Experimental branch**: an active build target or design direction, not a live default.

If code and docs disagree, **code wins for Current mainline**.

</details>

## Current Verification Surfaces

- [INSTNCT Architecture](INSTNCT-Architecture) — implementation-facing shipped / validated / experimental status
- [Timeline & Archive](Timeline-Archive) — latest-first chronology, bug/fix chain, and inline evidence
- [Engineering Protocol](Engineering) — evidence discipline and run contract
- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) — Rust lane validation, parity, design, and benchmark details
- [`README.md`](https://github.com/VRAXION/VRAXION/blob/main/README.md) — code-facing entry point for the current repo surface

## Start Here

- [INSTNCT Architecture](INSTNCT-Architecture) — architecture line and public status
- [Theory of Thought](Theory-of-Thought) — computational theory, destructive interference, and resonator framing
- [Timeline & Archive](Timeline-Archive) — new latest-first chronology plus inline evidence and stable archive leaves
- [`README.md`](https://github.com/VRAXION/VRAXION/blob/main/README.md) — repo front door
- [Engineering Protocol](Engineering) — run contract and evidence discipline
