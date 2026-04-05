# Research Intake — Dimensionality and Hebbian Dynamics

> **Hidden raw archive page.** This page preserves theory-side research framing and source context that is too specific for canon prose. Use [Timeline & Archive](Timeline-Archive) for chronology and [Theory of Thought](Theory-of-Thought) or [Validated Findings](Validated-Findings) for promoted claims.

> *Date: 2026-02-20*
> *Subject: The Theoretical Floor of 'D' (Embedding Dimension) vs Biological Intrinsic Dimensionality*

---

## 🧠 Core Concept: The Dimensionality Gap

The architecture relies on an embedding dimension of `D=6180`. When ablating `D` against simple 8-bit inputs (e.g., `NUM_BITS=8`), the performance surface flatlines down to `D=2048`. This reveals a fundamental architectural boundary between artificial backpropagation and biological neural architectures.

Biological brains do not utilize a dense, fixed-width bus. They utilize sparse, distributed manifolds requiring a fraction of the dimensionality.

### Biological Intrinsic Dimensionality (The "Biological D")

Neuroscience measures **Intrinsic Dimensionality**, which encodes complex concepts across orthogonal vectors:

┌───────────────────────────┬────────────────────────────────────────────────────────┐
│ System                    │ Equivalent 'D' (Intrinsic Dimensionality)              │
├───────────────────────────┼────────────────────────────────────────────────────────┤
│ **Human Visual Cortex**   │ `D ≈ 35`. Sufficient for perfect object classification.│
│ **Rat Spatial Memory**    │ `D ≈ 3 to 8`. Low-D topology in hippocampus.           │
│ **Primary Motor Cortex**  │ `D ≈ 10 to 20`. Reaching/grasping manifolds.           │
│ **VRAXION (Baseline)**    │ `D = 6180`. Massively over-parameterized.              │
│ **LLaMA-3 (8B)**          │ `D = 4096`. High semantic precision.                   │
└───────────────────────────┴────────────────────────────────────────────────────────┘

---

## ⚙️ The Mechanics: Backpropagation vs. Hebbian Learning

Why does AI require `D ≈ 4000+` when human biology thrives on `D ≈ 35`?

### 1. The Global Mechanism: Artificial Backpropagation
Backpropagation relies on global calculus (the chain rule) flowing backward through generic, fully-connected matrices.
*   **The Flaw:** Gradients suffer degradation.
*   **The Fix:** Massive, redundant pipes (`D=6180`) ensure that tiny error signals are statistically shielded and don't collapse or cancel out before reaching the input layers.

### 2. The Local Mechanism: Biological Hebbian Learning
*“Neurons that fire together, wire together.”*
*   **The Advantage:** Learning is local. If Neuron A precursors Neuron B, the chemical synapse strengthens instantaneously. The brain does not send perfect error signals backwards; it updates weights organically during the forward pass.
*   **The Wiring:** The physical structure is highly specialized. Because the hardware wiring itself is 3D and sparse, the math required to route the signal (`D`) can remain tiny.

---

##  The Bottleneck Math: The 8-Bit Eye-Dropper

Attempting to test `D=2048` against an 8-bit input (`SEQ_LEN=16`) is mathematically flawed.

*   **Input Cap:** `NUM_BITS = 8` (1 Byte) provides exactly **256** unique states.
*   **The Projection:** Mapping 256 unique concepts into a 2048-dimensional space leaves the space massively empty. 
*   **Conclusion:** The network is structurally immune to compression loss or hash collisions under these conditions. To stress `D`, the intake sequence (`SEQ_LEN`) *must* be widened so that hundreds of bytes compress into the `D` vector simultaneously (Superposition/Grammar Array).

---

## 💡 Implementation: The Hebbian Cousin in VRAXION

We do **not** run raw asynchronous Hebbian math on the GPU. Dense matrix hardware (Nvidia) requires synchronous, batched operations (Backpropagation) for speed. Sparse, asynchronous Hebbian updates cause catastrophic hardware stalling.

**The Hybrid Compromise (LHAM):**
The Long-term Hebbian Associative Memory (LHAM) acts as an optimized, artificial Hebbian memory system while keeping the main loop strictly on GPU backprop.

1.  **Associative Retrieval (Firing Together):** The LHAM uses Cosine Similarity search. If a current Query state strongly matches a stored Key state, they are linked.
2.  **EMA Weight Updates (Wiring Together):**
    `values[idx] = (1.0 - w) * values[idx] + w * write_content`
    The LHAM updates its memory payload via Exponential Moving Average instead of backpropagating deep gradients. It locally averages the new experience into the old experience—mathematically mirroring Hebbian long-term potentiation.

**Status:** `D=6180` is locked as the baseline. It acts as the insurance policy (the Universal Bus) guaranteeing semantic stability during later integration of language and high-entropy multi-byte states.
