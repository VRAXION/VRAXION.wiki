<!-- Canonical source for the mirrored GitHub wiki page. Sync with tools/sync_wiki_from_repo.py. -->

# Theory of Thought

The theoretical foundations behind VRAXION /vræk.ʃən/ and [INSTNCT](INSTNCT-Architecture).

> **Inference emerges as the fixed point of destructive interference.**

A token enters the network. The signal fans out through thousands of directed edges. Excitatory and inhibitory paths collide. Most of them cancel out. What survives — the pattern that remains after everything incompatible has been destroyed — is the answer.

This is not learned by gradient descent. There is no loss function, no backpropagation, no weight matrix. The network learns by changing its own wiring: adding edges, removing edges, adjusting neuron parameters, and keeping only the changes that improve the result. The topology itself is the model.

---

## Structured Chaos

The central design tension: the network needs enough disorder to explore, and enough structure to converge.

**Too much structure kills learning.** When you hand the network a carefully designed starting topology — tree scaffolds, hub-and-spoke patterns, hand-wired circuits — it consistently does worse than starting from random noise:

| Init strategy | Best accuracy | vs random 5% baseline |
|--------------|--------------|----------------------|
| Random 5% density | 22.4% | baseline |
| 4-way tree scaffold | 15.6% | -30% |
| Control neurons (meta-learned) | 15.8% | -29% |

Why? Because the evolution loop needs room to explore. A structured starting point constrains the search to a small neighborhood of the initial design. Random initialization gives evolution the entire space to work with.

**But pure chaos is equally bad.** If you give each parameter a continuous floating-point range (say, threshold as a float from 0.0 to 15.0), the mutation-selection loop cannot make progress. It has no gradient signal — it just makes one random change, evaluates the result, and keeps or discards it. In a continuous space, the probability of stumbling onto a better value by random perturbation approaches zero as the space grows.

**The resolution: structured chaos.** Give evolution discrete, bounded, low-dimensional parameter spaces with clear semantic meaning. The structure comes from the encoding (8 channels, 16 threshold levels, binary polarity). The chaos comes from the random mutation process operating within that structure. Evolution gets handrails without getting a cage.

This principle was not designed up front. It emerged empirically across every parameter type in the system and was later formalized as the **Navigable Infinity Principle**.

---

## Navigable Infinity

> Infinity = chaos. Navigable infinity = structured chaos.

Think of it this way: if you have a dial that goes from 0.000000 to 1.000000, there are effectively infinite positions. A blind search (mutate, evaluate, keep-or-discard) will never find the optimum — there are too many positions to try. But if the dial has 8 clicks (like a channel selector), one random click covers 12.5% of the entire space. Eight tries and you have sampled everything.

This is the core insight. A mutation-selection loop — which is what INSTNCT uses instead of gradient descent — needs parameter spaces that are small enough to search exhaustively but rich enough to express useful structure.

**Validated across ALL parameter types in the system:**

| Parameter | Discrete | Continuous | Winner | Margin |
|-----------|----------|-----------|--------|--------|
| Threshold (theta) | int4 [1-15]: **15.6%** | float32: 13.5% | Discrete | +16% |
| Amplitude (rho) | fixed 0.3: **14.5%** | float learnable: 14.1% | Fixed | +3% |
| Phase gating | channel int3 [1-8]: **23.8%** | float freq+phase: 16.2% | Discrete | +47% |
| Wave pattern | binary 2-level: **21.4%** | uint8 256-level: 16.2% | Binary | +32% |
| Decay rate | fixed interval: **stable** | float per-neuron: unstable | Fixed | — |

Every single time, discrete beat continuous. Not by a little — by 16% to 47% relative improvement.

**Why this happens:**

1. **Coverage per mutation.** A channel has 8 values. One random mutation samples 12.5% of the search space. A float32 has 4 billion values — one mutation samples effectively 0%. Discrete parameters let evolution actually explore.

2. **Each value means something different.** Theta=1 is a "relay" neuron (fires easily, passes signal through). Theta=15 is a "gate" neuron (fires rarely, blocks most signal). Each discrete step changes the neuron's functional role. With float, the difference between 6.73 and 6.74 changes nothing meaningful.

3. **The combinatorics stay manageable.** Channel (8 options) x theta (16 options) = 128 combinations per neuron. That is a space evolution can systematically explore. A per-tick float multiplier gives 7^8 = 5.7M combinations per neuron — a space where random search is hopeless.

4. **Structure emerges on its own.** After training, theta values cluster into 3 functional zones: relay (1-4, 44% of neurons), compute (6-10, 30%), gate (12-15, 13%). There is a valley at theta=5 and theta=11 — neurons avoid "neither here nor there" values. This clustering was not designed. It was discovered by evolution exploring the discrete space.

---

## Destructive Interference

The core computation mechanism. INSTNCT does not compute by activation (like feedforward nets) or by energy minimization (like Hopfield nets). It computes by **cancellation**.

Here is what happens when the network processes one token:

1. **Inject.** The token is encoded as a sparse signal and fed into the input neurons.
2. **Propagate.** The signal fans out through the directed graph for a fixed number of ticks (typically 12). Each neuron accumulates incoming charge from its source neurons.
3. **Collide.** Excitatory neurons send +1, inhibitory neurons send -1. These signals meet at shared targets. Some reinforce, most cancel.
4. **Gate.** Phase gating (8-channel cosine modulation) controls *when* each neuron can fire. Different neurons fire at different ticks, creating temporal lanes. This prevents everything from cancelling at once — it forces the network to build sequential processing chains.
5. **Read out.** After the tick window closes, the surviving activation pattern is the inference. Everything that was inconsistent has been destroyed. What remains is the answer.

**The spike decision** is where all four learned parameters converge:

```
charge * 10  >=  (theta + 1) * PHASE_BASE[(tick + 9 - channel) & 7]
```

- **charge** — how much signal this neuron accumulated from its connections (topology)
- **theta** — how much signal it needs before it fires (threshold)
- **channel** — which tick in the 8-tick cycle it prefers to fire on (temporal lane)
- **PHASE_BASE** — the cosine-shaped multiplier that makes some ticks easier and some harder

One comparison. Four learned parameters. A binary output: fire or stay silent. The network learns by evolving these parameters so that the right neurons fire at the right time for the right inputs.

---

## Related Evidence

- [Validated Findings](Validated-Findings) — full evidence table with recipe links
- [INSTNCT Architecture](INSTNCT-Architecture) — the active implementation
- [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks) — integer-only forward pass performance
- [Timeline & Archive](Timeline-Archive) — chronological discovery log
