<!-- Canonical source for the mirrored GitHub wiki page. Sync with tools/sync_wiki_from_repo.py. -->

# Theory of Thought

The theoretical foundations behind VRAXION /vræk.ʃən/ and [INSTNCT](INSTNCT-Architecture).

> **Inference emerges as the fixed point of destructive interference.**

Signal enters a structured recurrent substrate, incompatible propagation paths cancel through destructive interference, and the surviving pattern — the fixed point — is read out as inference.

---

## Structured Chaos

The central design tension in INSTNCT: the network needs enough disorder to explore, and enough structure to converge.

**Too much structure** kills learning. Structured initialization (tree scaffolds, hand-wired topologies) consistently underperforms random initialization:

| Init strategy | Best accuracy | vs random 5% baseline |
|--------------|--------------|----------------------|
| Random 5% density | 22.4% | baseline |
| 4-way tree scaffold | 15.6% | -30% |
| Control neurons (meta-learned) | 15.8% | -29% |

Evolution needs chaos to explore the search space. But pure chaos — random continuous parameters — is also a dead end. The mutation-selection loop has no gradient signal. It makes one random change, evaluates the result, and keeps or discards it. This process cannot navigate a continuous space efficiently.

**The resolution: structured chaos.** Provide discrete, bounded, low-dimensional parameter spaces that evolution can systematically sample. The structure comes from the parameter encoding; the chaos comes from the random mutation-selection process operating within that structure.

This principle emerged empirically across every parameter type in the system and was formalized as the **Navigable Infinity Principle**.

---

## Navigable Infinity

> Infinity = chaos. Navigable infinity = structured chaos.

A mutation-selection loop cannot navigate a continuous parameter space — the probability of finding a better value by random perturbation shrinks to zero as the space grows. The mutation needs "handrails": discrete values with clear semantic meaning that the evolutionary search can systematically explore.

**Validated across ALL parameter types:**

| Parameter | Discrete | Continuous | Winner | Ratio |
|-----------|----------|-----------|--------|-------|
| Threshold (theta) | int4 [1-15]: **15.6%** | float32: 13.5% | Discrete | +16% |
| Amplitude (rho) | fixed 0.3: **14.5%** | float learnable: 14.1% | Fixed | +3% |
| Phase gating | channel int3 [1-8]: **23.8%** | float freq+phase: 16.2% | Discrete | +47% |
| Wave pattern | binary 2-level: **21.4%** | uint8 256-level: 16.2% | Binary | +32% |
| Decay rate | fixed interval: **stable** | float per-neuron: unstable | Fixed | — |

**Why discrete wins:**

1. **Finite search space.** Channel has 8 values per neuron. One mutation samples 12.5% of the space. Float has infinite values — one mutation samples 0%.

2. **Semantic structure.** Theta=1 means "relay" (fires easily). Theta=15 means "gate" (fires rarely). Each discrete value has a clear functional role. Float 6.73 vs 6.74 has no semantic difference.

3. **Factorized combinatorics.** Channel (8 options) x theta (16 options) = 128 combinations per neuron. Per-tick float multiplier = 7^8 = 5.7M combinations. Evolution needs small, factorized search spaces.

4. **Convergence zones emerge.** Theta converges to 3 natural clusters: relay (1-4, 44%), compute (6-10, 30%), gate (12-15, 13%). Valley at 5 and 11 — neurons avoid "neither here nor there" values. This structure is discovered, not designed.

**The formula:**

```
search_efficiency = mutations_per_percent_of_space * semantic_gradient_per_step
```

Discrete parameters maximize both terms. Continuous parameters minimize both.

---

## Destructive Interference

The core computation mechanism. INSTNCT does not compute by activation (like feedforward nets) or by energy minimization (like Hopfield nets). It computes by **cancellation**.

1. A token is injected into the input neurons as a sparse signal.
2. The signal propagates through the recurrent graph for a fixed number of ticks.
3. Excitatory (+1) and inhibitory (-1) signals collide at each neuron.
4. Incompatible paths cancel. Compatible paths reinforce.
5. After the tick window, the surviving activation pattern is the inference.

**Phase gating** (the 8-channel cosine modulation) adds temporal structure to this process. Different neurons fire at different ticks within the period, creating temporal lanes that prevent premature cancellation. A relay neuron (theta=1, channel=3) fires early when its phase window opens. A gate neuron (theta=15, channel=7) fires late and only when heavily driven. The network self-organizes into a temporal pipeline where signal flows through structured phase windows.

**The spiking forward pass:**

```
for each tick:
    1. charge decay (leak)
    2. input injection (first N ticks only)
    3. scatter-add: incoming[target] += activation[source]
    4. charge accumulation: charge += incoming, clamp [0, 15]
    5. spike decision: charge * 10 >= (theta + 1) * phase_multiplier?
         YES → fire (activation = polarity), reset charge
         NO  → silent (activation = 0)
```

The spike decision is where all four learned parameters (topology, theta, channel, polarity) converge into a single binary decision: fire or not. The network learns by evolving the graph structure and neuron parameters so that the right neurons fire at the right time for the right inputs.

---

## Related Evidence

- [Validated Findings](Validated-Findings) — full evidence table
- [INSTNCT Architecture](INSTNCT-Architecture) — the active implementation
- [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks) — integer-only forward pass performance
- [Project Timeline](Release-Notes) — chronological discovery log
