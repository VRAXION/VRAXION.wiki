# Theory of Thought

The active theoretical framing behind VRAXION /vræk.ʃən/ and [INSTNCT](INSTNCT-Architecture).

> **Inference emerges as the fixed point of destructive interference.**

This page explains the current theory line, not a blanket claim that every part of the framing is already shipped or fully proved. For the current implementation surface, see [INSTNCT Architecture](INSTNCT-Architecture). For the current public summary, see [Vraxion Home](Home). For the chronological bug-fix, discovery trail, and research protocol, see [Research Process & Archive](Timeline-Archive).

At a high level, the claim is simple: signal enters a recurrent directed substrate, many propagation paths are incompatible with one another, and most of them cancel. What remains after repeated propagation, gating, and suppression is the pattern that gets read out as inference.

INSTNCT is not trained by backpropagation through a fixed layer stack. It learns by changing its own graph and by co-evolving compact per-neuron parameters such as `theta`, `channel`, and `decay`. Fixed or task-specific projections can still exist at the I/O boundary; the main learnable object is the hidden graph plus its compact neuron state/parameter set.

---

## Scope Of Claim

- **This page is for theory.** It describes the explanatory model and the design principles behind the architecture line.
- **It is not the implementation contract.** Current shipped behavior lives on [INSTNCT Architecture](INSTNCT-Architecture) and in the code path linked from [Home](Home).
- **It is not the evidence ledger.** Result promotion, benchmark status, and experiment labels live on [Vraxion Home](Home), [INSTNCT Architecture](INSTNCT-Architecture), [Research Process & Archive](Timeline-Archive), and [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks).

---

## Structured Chaos

The central design tension is simple: the network needs enough disorder to explore, and enough structure to stay searchable.

In the initialization and control sweeps run so far, overly structured starts usually underperformed random starts:

| Init strategy | Best accuracy | vs random 5% baseline |
|--------------|--------------|----------------------|
| Random 5% density | 22.4% | baseline |
| 4-way tree scaffold | 15.6% | -30% |
| Control neurons (meta-learned) | 15.8% | -29% |

The practical lesson is not "structure is always bad." The lesson is narrower: when the starting scaffold is too prescriptive, evolution spends too much time trapped near the initial design instead of discovering its own routing.

But pure chaos is not enough either. In the parameter sweeps run so far, wide continuous spaces consistently lost to compact, discrete, or fixed alternatives. A mutate-evaluate-keep loop has no gradient to follow. If one mutation barely changes the functional role of a neuron, the search signal becomes too weak.

The resolution is **structured chaos**:

- keep the search space bounded
- make each parameter step semantically meaningful
- leave topology mutation free to explore within those rails

The structure comes from compact encodings such as channels, bounded thresholds, and sparse masks. The chaos comes from the random mutation process operating inside that bounded space. Evolution gets handrails without getting a cage.

This principle was not designed up front. It emerged empirically across the core parameter sweeps and was later named the **Navigable Infinity Principle**.

---

## Navigable Infinity

> Infinity = chaos. Navigable infinity = structured chaos.

The key idea is not that continuous spaces are impossible in principle. It is that they are a poor fit for this specific training regime.

INSTNCT does not take gradients through a smooth objective surface. It mutates one small part of the system, evaluates the result, and keeps or rejects the change. That kind of search works best when one mutation traverses a meaningful fraction of the available state space.

Representative sweeps:

| Parameter | Discrete / fixed | Continuous / wider | Winner | Margin |
|-----------|------------------|--------------------|--------|--------|
| Threshold (`theta`) | int4 [1-15]: **15.6%** | float32: 13.5% | Discrete | +16% |
| Amplitude (`rho`) | fixed 0.3: **14.5%** | float learnable: 14.1% | Fixed | +3% |
| Phase gating | channel int3 [0-7]: **23.8%** | float freq+phase: 16.2% | Discrete | +47% |
| Wave pattern | binary 2-level: **21.4%** | uint8 256-level: 16.2% | Binary | +32% |
| Decay rate | fixed interval: **stable** | float per-neuron: unstable | Fixed | — |

Across the core sweeps tested so far, the compact/discrete side kept winning. Not because discrete is metaphysically superior, but because it is easier for mutation-selection to navigate.

Why this helps:

1. **Coverage per mutation.** Changing one channel value out of 8 explores a real chunk of the space. Tiny movement inside a large float domain usually does not.
2. **Role changes are legible.** `theta=1` behaves like a relay; higher `theta` behaves more like a gate. The steps mean something.
3. **Combinatorics stay searchable.** Channel × threshold × polarity is still large, but not so large that every mutation becomes effectively invisible.
4. **Functional zones can emerge.** In the successful threshold sweeps, neuron roles clustered into relay / compute / gate regions instead of spreading uniformly.

The theory claim here is therefore modest and specific:

> For INSTNCT-style mutation-selection, compact parameter spaces are more navigable than wide continuous ones.

---

## Destructive Interference

The core computational claim is that INSTNCT computes by **cancellation**, not by a forward activation cascade through a fixed weight stack.

One token-processing pass looks like this:

1. **Inject.** The input is encoded and projected into the recurrent substrate.
2. **Propagate.** Signal spreads through the directed graph for a fixed tick window.
3. **Collide.** Excitatory and inhibitory contributions meet on shared targets; some reinforce, many cancel.
4. **Gate.** Temporal channels or wave phases create timing lanes so that not every path competes on the same tick.
5. **Read out.** The surviving state pattern is projected to the output/readout surface and interpreted as inference.

The intuition is that useful computation happens because incompatible paths destroy one another, leaving behind a smaller surviving pattern. In this framing, the answer is not the sum of everything that fired. It is the residue that remains after conflicting paths have been suppressed.

In one current integer-style implementation, the spike decision collapses to a simple thresholded comparison:

```text
charge * 10 >= (theta + 1) * PHASE_BASE[(tick + 9 - channel) & 7]
```

That one comparison combines:

- `charge` — accumulated incoming signal
- `theta` — firing threshold / selectivity
- `channel` — temporal lane preference
- `PHASE_BASE` — the modulation schedule that makes some ticks easier or harder

The page-level theory claim is not that this exact formula is eternal. The claim is that timing, cancellation, and sparse recurrent routing are the main computational ingredients.

---

## Resonator Framing

The resonator idea is the shortest intuitive picture for the destructive-interference thesis.

Instead of imagining INSTNCT as a fixed feedforward stack, the resonator framing treats it as a structured medium:

- signal enters the recurrent substrate
- paths spread, collide, reinforce, or cancel
- timing and inhibition shape which paths survive
- the surviving residue is what gets read out as inference

No quantum claim is needed here. The intended picture is classical interference inside a discrete, spike-style medium.

### The Resonator Metaphor

One way to picture the system is as a room:

- input neurons are the speakers
- excitatory paths are the reflective surfaces
- inhibitory paths are the dampeners
- reciprocal loops are tuned filters
- ticks are how long the signal is allowed to bounce
- readout is where you place the microphone

The point of the metaphor is simple: topology is not just storage. Topology shapes what survives.

### What The Current Line Actually Borrows

The active architecture does not need every strong version of resonator theory to be proved in order to use the framing productively.

What the current public line actually borrows from it:

- destructive interference is a useful explanation for cancellation-style computation
- compact recurrent structure matters more than dense weight precision
- timing, gating, and sparse routing are first-class computational ingredients
- topology can be treated as part of the learnable object, not just the container

This section is an explanatory lens, not a separate evidence surface. If the metaphor and the promoted evidence diverge, the evidence board wins.

---

## What This Page Does Not Claim

- It does **not** claim that every sub-part of the theory has already been promoted into the shipped mainline.
- It does **not** claim that random initialization always wins in every future regime; it claims that random/chaotic starts beat the tested structured starts so far.
- It does **not** claim that all continuous parameters are useless forever; it claims that they have underperformed in the mutation-selection sweeps run so far.
- It does **not** replace the implementation or chronology surfaces. If a claim here and [INSTNCT Architecture](INSTNCT-Architecture), [Research Process & Archive](Timeline-Archive), or [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) disagree, those evidence surfaces win.
- It does **not** claim that every biology-aligned or FlyWire-aligned resonator prediction is already promoted into shipped defaults.

---

## Related Evidence

- [INSTNCT Architecture](INSTNCT-Architecture) — current implementation surface and status labels
- [Vraxion Home](Home) — current public evidence summary and surface policy
- [Research Process & Archive](Timeline-Archive) — protocol, latest-first chronology, fixes, reversals, and archive trail
- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) — Rust lane parity, validation, performance, and language-eval notes
