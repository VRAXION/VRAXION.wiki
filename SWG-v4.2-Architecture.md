# INSTNCT — SWG v4.2 (Self-Wiring Graph)

> **Version:** v4.2.0 (2026-03-21)
> **Status:** Active — gradient-free training via mutation + selection
> **Code:** `v4.2/model/graph.py`

---

## Overview

**INSTNCT** (formerly PRIME C-19) is a gradient-free neural network architecture. The current version, **SWG v4.2** (Self-Wiring Graph), learns via mutation + selection. Pure numpy + random, zero dependencies. No backpropagation, no optimizer, no GPU required.

The network discovers its own wiring through evolutionary search: random edge mutations are tested, improvements kept, regressions undone. The architecture evolved from v4.0 (ring-buffer pointer network) through v4.1 (chain ensemble) to v4.2 (PassiveIO + crystal pruning).

## Architecture

```
Input (V tokens)
    |
    v
 [W_in]  Fixed random projection (V x H), not learned
    |
    v
 Hidden layer (H = V * 3 neurons)
    |  mask (H x H): ternary {-0.6, 0, +0.6}
    |  THE ONLY LEARNABLE STRUCTURE
    |  Updated via mutation + selection
    |
    |  Capacitor dynamics (6 ticks):
    |    charge += act @ mask
    |    charge *= retention
    |    act = max(charge - threshold, 0)
    |
    v
 [W_out] Fixed random projection (H x V), not learned
    |
    v
Output (V logits)
```

### Key Design Decisions

| Decision | Value | Why |
|----------|-------|-----|
| PassiveIO | W_in/W_out fixed random | Halves learnable edges, +44pp accuracy (v4.2 finding) |
| Mask values | Ternary {-DRIVE, 0, +DRIVE} | DRIVE = 0.6, only sign matters (float perturbation rejected, [#112](https://github.com/VRAXION/VRAXION/issues/112)) |
| NV_RATIO | 4 | Hidden neurons per vocab unit (1024/256 for English) |
| Ticks | 6 | Signal propagation steps per forward pass |
| Threshold | 0.03 (per-neuron, learnable) | Sweep: theta=0.03 + scale=1.0 beats theta=0.1 + scale=3.0 ([#113](https://github.com/VRAXION/VRAXION/issues/113)) |
| INJ_SCALE | 1.0 | Previous 3.0 hack removed — scale=1 + low theta is superior ([#113](https://github.com/VRAXION/VRAXION/issues/113)) |
| Density | 4% init (or empty start) | Empty start preferred for English training |
| DRIVE | 0.6 | Edge weight magnitude (GAIN=2 x CHARGE_RATE=0.3) |

### PassiveIO

W_in and W_out are fixed random projections (unit-norm columns/rows, INJ_SCALE=1.0). They inject input into hidden space and read output from hidden space. They are NOT learned — only the hidden-to-hidden mask evolves.

> **Note:** Earlier versions used INJ_SCALE=3.0 as a hack to overcome the default threshold (0.5). Sweep [#113](https://github.com/VRAXION/VRAXION/issues/113) showed that scale=1.0 + theta=0.03 outperforms scale=3.0 + theta=0.1. The hack is removed.

This was the single biggest architectural improvement: +44pp accuracy at V=16 compared to the previous split-I/O architecture where input/output neurons were part of the mutable mask.

## Training Pipeline

### v2.13.0 Canonical Recipe

```
1. EMPTY START
   - All edges zero, grow from nothing
   - No random init, no density seeding

2. GROWTH PHASE (add_only)
   - Each step: pick random empty cell, add edge (+/-DRIVE)
   - Evaluate: if score improves -> accept, else -> undo
   - No flip, no drive parameter, no burst add
   - Continue for budget steps (scales with V)

3. CRYSTALLIZE (pass-based, at end or mid-training)
   - Shuffle all alive edges
   - Try removing each one exactly once
   - If score doesn't drop -> accept removal
   - Repeat passes until full pass removes zero
   - Removes ~50% of edges at score parity
   - Zero parameters needed

4. (Optional) GROW-CRYSTAL CYCLES
   - grow(half_budget) -> crystallize -> grow(half_budget)
   - +4.6% on V=64 vs continuous growth
   - Crystal frees space for better edges
```

### What Works (2026-03-21 sweeps)

| Approach | Finding | Evidence |
|----------|---------|----------|
| **Flip mutation** | **Best structural mutation** | +1.89% in 200 steps on English 1024n ([#112](https://github.com/VRAXION/VRAXION/issues/112)) |
| **Scale=1.0 + theta=0.03** | Beats the old 3.0 hack | 12.91% vs 11.01% from empty ([#113](https://github.com/VRAXION/VRAXION/issues/113)) |
| **Per-neuron theta** | Learnable threshold | Checkpoint theta converges to mean=0.33 with high variance |

> **Flip reversal:** On small synthetic tasks (V=32), flip was harmful (-15.5%). On real English text with 1024 neurons, flip is the **single best mutation**. The difference: English has many "wrong-sign" edges from random init that flip corrects.

### What Does NOT Work

| Approach | Finding | Evidence |
|----------|---------|----------|
| **Weight perturbation (float)** | Noise, no benefit | ±0.1: -0.50%, ±0.3: -0.59% ([#112](https://github.com/VRAXION/VRAXION/issues/112)) |
| **Theta blink (dark matter)** | Zero effect | Dark neurons have no edges → theta irrelevant ([#115](https://github.com/VRAXION/VRAXION/issues/115)) |
| **INJ_SCALE=3.0** | Hack, inferior to scale=1 | scale=3: 11.01% vs scale=1: 12.91% ([#113](https://github.com/VRAXION/VRAXION/issues/113)) |
| **Drive parameter** | Harmful, over-adds edges | Uniform random beats evolved drive by +13% on V=16 |
| **Frequent crystal (budget-counted)** | Budget waste if crystal eats growth budget | Crystal every 1K steps with shared budget: -45% on V=64. But FREE crystal mid-training: +4.9% (see Grow-Crystal Cycle) |
| **Random init** | Worse than empty start | Empty start consistently matches or beats seeded density |
| **Batch remove** | No benefit after single-crystal | 35,000 batch-remove attempts (N=2..20): 0 accepts post-crystal |

## Benchmark Results

### Permutation Learning (add_only + crystal_end, overnight sweep)

| V | Avg Score | Max | Edges (post-crystal) | Budget |
|---|-----------|-----|---------------------|--------|
| 16 | 99.7% | 99.9% | ~550 | 8K |
| 32 | 98.9% | 99.9% | ~1400 | 16K |
| 64 | 96.7% | 99.9% | ~3500 | 32K |
| 128 | 92.4% | 95.6% | ~10K | 64K |

### Grow-Crystal Cycle (V=64, 32K adds)

| Schedule | Score | Edges | Takeaway |
|----------|-------|-------|----------|
| No crystal | 95.05% | 4347 | Baseline |
| 1 crystal | **99.91%** | 3553 | **First crystal = biggest jump (+4.9%)** |
| 2 crystals | 99.96% | 3214 | Marginal score gain, fewer edges |
| 4 crystals | 99.46% | 2836 | Score noise, continued compression |
| 8 crystals | **99.98%** | 2537 | Best score (within noise) |
| 16 crystals | 99.97% | 2331 | Pure compression |
| 32 crystals | 99.97% | **2191** | Maximum compression (50% of no-crystal) |

**Key insight — crystal has two distinct effects:**

1. **Score breakthrough (1st crystal):** Removes dead-weight edges that block growth. Frees space for better edges in the next growth phase. The first crystal is worth +4.9% on V=64. This is analogous to **sleep** — the brain prunes weak synapses overnight, making room for stronger ones.

2. **Compression (subsequent crystals):** Score already at 99.9%+, but each cycle removes more edges. The network encodes the same knowledge in fewer synapses. 4347 edges (no crystal) vs 2191 edges (32 crystals) = same score, half the synapses. This is **iterative distillation** — same capability, cheaper inference.

**When to crystallize:**

| Phase | Strategy | Why |
|-------|----------|-----|
| **Training plateau** | 1 crystal mid-training | Breaks through plateau, +4.9% on V=64 |
| **End of training** | 1 crystal | Clean up dead weight before deploy |
| **Deploy optimization** | Iterative grow-crystal until convergence | Minimize synapses for cheapest inference |

### Crystal Pruning Statistics

- Removes ~50% of edges across all scales
- Score maintained or slightly improved after pruning
- Post-crystal plateau is a TRUE local minimum (batch remove confirms 0 further removal possible)
- Pass-based crystal outperforms random-pick crystal: more pruning, fewer attempts, zero parameters

### Network Topology (post-crystal)

Crystal produces uniformly connected networks with no hubs:

| Neurons | Avg Degree | Std | CV | Fanout |
|---------|-----------|-----|-----|--------|
| 48 | 22.8 | 4.8 | 0.21 | 47.5% |
| 96 | 28.4 | 4.4 | 0.15 | 29.6% |
| 192 | 35.4 | 5.1 | 0.14 | 18.4% |

- **CV 0.14-0.21** = very uniform (biological brains CV>1.0, internet CV>2.0)
- **Zero isolated neurons, zero hubs** — every neuron participates equally
- **Fanout decreases with scale** — healthy sparse scaling (neurons don't need to know everyone)

### Neighborhood Probe (exact, deterministic)

Search efficiency at different training stages (V=16, seed=42):

| Checkpoint | Improve Rate | Expected Trials | Actual Accept |
|------------|-------------|-----------------|---------------|
| 0 (init) | 48.3% | 2.1 | - |
| 100 | 42.4% | 2.4 | 31% |
| 500 | 18.5% | 5.4 | 19% |
| 1000 | 8.4% | 11.9 | 2.6% |

Key finding: landscape starts "soft" (~50% improving neighbors), hardens as training progresses. The gap between theoretical improve rate and actual accept rate comes from the mutation policy testing multi-edge changes when single-edge would suffice.

## Methods

### crystallize()

```python
def crystallize(self, evaluate_fn, eps=1e-6, verbose=False):
    """Pass-based crystal pruning.
    Shuffles alive edges, tries removing each exactly once per pass.
    Repeats until full pass removes zero edges.
    Returns total edges removed."""
```

- **Input:** evaluation function (callable, returns float score)
- **Output:** number of edges removed
- **Stop condition:** full pass with 0 removals
- **Typical passes:** 6-15 (V=16), 10-32 (V=64)
- **Cost:** ~1-5x growth time depending on V

### Mutation Operators

| Op | What | Accept Rate (synthetic) | Accept Rate (English 1024n) |
|----|------|------------------------|---------------------------|
| add | Random empty cell -> +/-DRIVE | 18-47% | 1% (threshold=0.001) |
| flip | Reverse edge sign | 0-8% | **23%** (+1.89% delta) |
| rewire | Move existing edge to new dest | 5-18% | TBD |
| remove | Delete edge | 1-13% | TBD |
| theta | Perturb neuron threshold ±0.05 | N/A | Low (theta stable) |
| decay | Perturb neuron decay ±0.03 | N/A | Low |

**Current policy:** Mixed swarm with 18 parallel workers, 13 mutation types ([#114](https://github.com/VRAXION/VRAXION/issues/114)). Flip is the dominant improving mutation on English text. add_only was the previous canonical policy for synthetic tasks.

## Theoretical Limits

### Information-Theoretic Minimum

A permutation of V elements requires log2(V!) bits. Each ternary edge carries log2(3) = 1.585 bits.

| V | Min edges (theory) | Crystal plateau | Ratio |
|---|-------------------|-----------------|-------|
| 16 | 28 | ~548 | 20x |
| 32 | 74 | ~850 | 11x |
| 64 | 187 | ~3200 | 17x |

The gap is structural: the network needs edges for signal propagation through ticks, not just information storage.

### Scaling

- Edges scale as ~O(V^1.19) (sub-quadratic)
- Growth accept rate starts ~50%, independent of V
- Improvement delta per edge scales as ~O(1/V) (vanishing delta at large V)
- Forward pass: O(edges * ticks)

## English Language (Next-Byte Prediction)

First test on real natural language (FineWeb-Edu, 100MB educational text).

### Setup
- **768 neurons** (I/O=256), pattern encoding (256 bytes as random 256-dim fingerprints)
- **Sequential**: bytes fed one by one, persistent charge/state carries context (recurrent)
- **18 parallel workers**, add_only, 4000 steps
- Train: 3x80 bytes, Eval: 2x80 bytes

### Results
- **31.5% eval accuracy** (80x random baseline of 0.39%), 5924 synapses @ 5650 steps
- Earlier checkpoint: 11.4% @ 274 synapses (all edges important)
- **Random sampling** from 100MB text prevents overfitting (delta-based eval)
- **18 parallel workers**, 100% accept rate
- **Staircase learning**: long plateaus (600-800 steps) + sudden breakthroughs
- **Generation**: outputs "the the the..." (learned dominant bigram, no context diversity yet)

### Edge Importance (ranked all 274 edges individually)
- **272/274 actively useful**, 0 harmful, 2 neutral
- Removing bottom 10% (27 edges) causes proportional -1.3% eval loss
- **No dead weight** — unlike permutation tasks where 50% is prunable

### Key Insight: Crystal Behavior is Task-Dependent

| Task | Difficulty | Crystal removes | Why |
|------|-----------|----------------|-----|
| Permutation (V=64) | Easy | ~50% | Network over-grows, many redundant edges |
| English next-byte | Hard | ~0% | Network uses every edge it builds |

Crystal is a **deploy optimization for easy tasks**, not a universal pruning tool. On hard tasks, the network is already lean because the search pressure keeps every edge that helps.

### Sparse Forward (v2.13.1)
- O(edges) instead of O(H^2), auto-switches below 10% density
- Enables 10K+ neurons without memory/compute explosion
- Verified: max diff vs dense = 1.19e-6

### Parallel Training
- 18 workers on 24-core CPU = sweet spot (77 candidates/sec at 768 neurons)
- Each step: all workers try random add from same master, best accepted
- Speculative execution model (not shared-memory mutation)

## RESOLVED: Threshold + Scale Rebalancing

> **Previously:** threshold=0.5 blocked all recurrent dynamics because W_in signal (~0.09) was far below threshold. INJ_SCALE=3.0 was added as a hack.

**Resolution (2026-03-21):** Per-neuron learnable theta (init=0.03) + INJ_SCALE=1.0 eliminates the problem. Sweep [#113](https://github.com/VRAXION/VRAXION/issues/113) confirmed scale=1 + low theta outperforms the hack. Checkpoint theta converges to mean=0.33 with std=0.29, showing neurons find diverse operating points through evolution.

| Config | Scale | Theta | Eval% (100 steps, empty) |
|--------|-------|-------|--------------------------|
| Old hack | 3.0 | 0.1 (fixed) | 11.01% |
| **New** | **1.0** | **0.03 (learnable)** | **12.91%** |
| Aggressive | 5.0 | 0.1 | 11.71% |
| Super-sensitive | 1.0 | 0.003 | 10.80% |

## Sweep Results (2026-03-21)

Three sweeps ran on English next-byte prediction (1024 neurons, 256 I/O, FineWeb-Edu 100MB):

### Weight Mutation ([#112](https://github.com/VRAXION/VRAXION/issues/112))

200 steps each, 18 workers, threshold=0.001, from pruned checkpoint (3771 edges, 16.62% baseline):

| Config | Eval% | Delta | Accept rate |
|--------|-------|-------|-------------|
| Weight ±0.1 | 16.11% | -0.50% | 49% |
| Weight ±0.3 | 16.03% | -0.59% | 48% |
| **Weight FLIP** | **18.51%** | **+1.89%** | **23%** |
| Baseline (add) | 16.16% | -0.45% | 1% |

**Decision:** Ternary weights confirmed. Only sign matters (±0.6), float perturbation is noise.

### INJ_SCALE ([#113](https://github.com/VRAXION/VRAXION/issues/113))

100 steps each, empty start, fair comparison:

| Config | Scale | Theta | Eval% |
|--------|-------|-------|-------|
| A (old hack) | 3.0 | 0.1 | 11.01% |
| **B (winner)** | **1.0** | **0.03** | **12.91%** |
| C | 1.0 (drive=1.0) | 0.03 | 11.36% |
| D | 5.0 | 0.1 | 11.71% |
| E | 1.0 | 0.003 | 10.80% |

**Decision:** INJ_SCALE=3.0 removed. Scale=1.0 + theta=0.03 is the new default.

### Theta Blink ([#115](https://github.com/VRAXION/VRAXION/issues/115))

Tested oscillating theta for unconnected ("dark matter") neurons: fixed vs blink vs phi-rotation.

**Result:** All configs produced identical results. Dark neurons have no incoming edges → charge ≈ 0 → theta is irrelevant. The bottleneck for inactive neurons is having no edges, not their threshold.

## Files

| File | Purpose |
|------|---------|
| `v4.2/model/graph.py` | Core: SelfWiringGraph class, train(), crystallize() |
| `v4.2/model/graph_v3.c` | C port (sparse float, MT19937 PRNG) — split-I/O, needs PassiveIO update |
| `v4.2/lib/utils.py` | Cyclic training support |
| `v4.2/lib/data.py` | Data loading utilities |
| `v4.2/tests/` | Unit tests + experimental probes |

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v4.0 | 2026-02 | INSTNCT ring-buffer pointer network |
| v4.1 | 2026-02 | Chain ensemble (tick-mixed), binary byte encoding |
| v4.2 | 2026-03 | PassiveIO, drive parameter, 3-phase mutation |
| v4.2 (v2.12.583) | 2026-03-15 | Branch merge: PassiveIO + ticks=6 + save/load |
| v4.2 (v2.13.0) | 2026-03-20 | Crystal pruning, empty-start training, add_only policy |
| v4.2 (v2.13.1) | 2026-03-20 | Sparse forward, parallel training, English next-byte probe |
| v4.2.0 | 2026-03-16 | Release: fully optimized + pure C port (3.8× speedup) |
| v4.2.0+ | 2026-03-21 | Weight flip wins (+1.89%), INJ_SCALE=1.0 discovery, theta blink disproved, issues cleanup |

## Related

- [[Diamond Code v3 Architecture]] — Previous architecture (gradient-based, LCX memory)
- [[Proven Findings]] — Evidence-backed findings (mostly Diamond Code era)
- [[Release Notes]] — Full version history
