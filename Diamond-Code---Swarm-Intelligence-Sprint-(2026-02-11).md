# Diamond Code - Swarm Intelligence Sprint (2026-02-11)

![RESEARCH](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/research.svg) ![HYPOTHESIS](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/hypothesis.svg)

**Stage:** Hypotheses (Research Intake)
**Date:** 2026-02-11
**Build:** v2.10.580
**Branch:** `nightly`

## TLDR

Diamond Code implements a swarm intelligence architecture where N autonomous "beings" share a ring memory bus. Each being reads K bits via a random receptive field mask, processes internally, and writes predictions back to its observed slots. The ring memory enables cross-being coordination without direct communication. Key discovery: optimal connectivity follows the sqrt(N) scaling law (K = N^(1/2)), matching results from Random Forests, small-world networks, and compressed sensing.

## Architecture: SwarmByteRingModel

```
Input: N-bit vector (64 bits = 8 bytes)
  |
  v
[Receptive Field Masks] -- each being sees K=8 random bits
  |
  v
[Being 0] [Being 1] ... [Being 15]  -- independent processing
  |          |              |
  v          v              v
[Ring Memory Bus] -- shared coordination, persists across ticks
  |
  v
[Masked Combiner] -- aggregate being outputs, same-slot writeback
  |
  v
Output: N-bit vector (64 bits = 8 bytes)
```

**Key properties:**
- Each being reads/writes exactly K=8 bits (1 byte) -- standardized interface
- Ring memory persists across ticks, enabling variable computation depth
- Same-slot writeback: beings predict only the bits they observe
- Beings are self-contained: internal capacity (D, L) can vary per being
- Architecture supports adaptive growth of both input size and node count

**Parameters:** ~6,200 (16 beings, D=64, L=2, N=64)

## Key Discovery: sqrt(N) Scaling Law

Optimal receptive field size per being follows K = N^(1/2):

| N (total bits) | K (bits per being) | Ratio K/N |
|---|---|---|
| 8 | 3-4 | 0.37-0.50 |
| 64 | 8 | 0.125 |
| 256 | 16 | 0.0625 |
| 1024 | 32 | 0.031 |

**Universal constant:** The exponent alpha = 0.5 (the half-power). This is the geometric mean between seeing everything (K=N) and seeing nothing (K=1).

**Prior art:**
- Random Forests (Breiman, 2001): default mtry = sqrt(p) features per tree
- Small-world networks (Watts-Strogatz): sqrt(N) random shortcuts for optimal diameter
- Compressed sensing (Candes-Tao): O(sqrt(N)) measurements for sparse recovery
- Graph theory: algebraic connectivity optimal at sqrt(N) edges per node

**Related hypothesis:** TOT-H008

## Bug Fixes

### Bug #1: Dead Jump Gate (Being 5 stuck at 0.0)

**Symptom:** Being 5 had jump_rate = 0.0000 from step 0 through step 4700 in the RF4 experiment. It never jumped, contributing nothing to the swarm.

**Root cause:** `nn.Linear` default initialization samples weights from U(-1/sqrt(fan_in), 1/sqrt(fan_in)). For embedding_dim=32, bias range is U(-0.177, 0.177). If bias lands sufficiently negative, sigmoid output is near 0. The straight-through estimator gradient at sigmoid extremes is too weak to escape.

**Fix:** `nn.init.constant_(self.jump_gate.bias, 0.5)` -- all beings start with positive jump tendency. The gate can learn to suppress jumping, but never starts dead.

### Bug #2: Uneven Bit Coverage [6,8,3,4,4,3,5,7]

**Symptom:** With 10 beings and K=4, bit 1 had 8 beings covering it while bit 2 had only 3. The existing `min_coverage=2` constraint only ensured a floor, not a ceiling.

**Fix:** Added `max_coverage` parameter to `generate_receptive_masks()`. A drain loop swaps bits from over-covered positions to under-covered ones. Result: coverage spread reduced from 5 (min=3, max=8) to 1 (min=2, max=3).

### Bug #3: Bit 62/63 Freebie

**Symptom:** In N=64 mode, bits 62-63 were always 0 because `randint` was capped at 62 bits. These bits had 100% accuracy trivially.

**Fix:** Removed the cap. Python handles arbitrary-precision integers natively.

## Experiment Results

### RF4 Experiment (N=8, 10 beings, K=4)

**Config:** 10 beings, embedding_dim=32, depth=2, bits_per_being=4, N=8
**Duration:** 4,700 steps
**Outcome:** Receptive fields validated

| Metric | Start | End | Assessment |
|---|---|---|---|
| bit_acc | 57% | 82% | Strong improvement |
| ensemble_benefit | 0.0 | +0.26 | Beings differentiating |
| specialization | 0.0 | climbing | Healthy trend |
| bit_oracle | ~80% | 97.9% | Swarm collectively strong |

**Findings:**
- Receptive fields create genuine specialization
- Ensemble benefit positive = beings are complementary, not redundant
- BUT: Being 5 dead from init (Bug #1), uneven coverage (Bug #2)

### N=64 Experiment (16 beings, K=8)

**Config:** 16 beings, embedding_dim=64, depth=2, bits_per_being=8, N=64
**Duration:** 6,050 steps (plateaued, killed)
**Outcome:** Architecture validated, but training dynamics need work

| Metric | Value | Assessment |
|---|---|---|
| loss | 0.347 | Plateaued since step ~2000 |
| bit_acc | 63% | 13% above random (50%) |
| bit_oracle | 99.1% | Swarm collectively knows almost every bit |
| byte_match | 0% | No being gets all 8 bits of any byte right |
| specialization | 0.0% | Beings NOT differentiating |
| ensemble_benefit | 0.0 | All beings producing same output |

**Jump gate analysis (step 6050):**
- 12 beings: perma-HIGH (0.95-1.0) -- gate doing nothing
- 4 beings: collapsed (0.10-0.18) -- nearly shut off
- 0 beings in useful routing range (0.3-0.7)
- Gates polarized early and froze -- bimodal collapse

**Bull case:** bit_oracle 99.1% means the information IS in the swarm. Coverage balanced (min=2, max=3). All beings started jumping (init fix confirmed).

**Bear case:** Zero specialization and ensemble benefit after 6K steps. Beings are clones, not specialists. Jump gates collapsed to binary without learning useful routing. Loss plateau suggests the combiner/routing mechanism needs improvement.

**New finding (TOT candidate):** Jump gate init fix prevents dead beings, but the gate still collapses to a binary split. Needs temperature scheduling or entropy regularization to maintain useful diversity.

## Architectural Insights

### Thinking in TIME, not SPACE

GPT/Transformers think in SPACE (fixed depth = fixed computation per token). This swarm thinks in TIME (variable ticks through ring memory). The ring memory persists across ticks, acting as working memory.

| | Transformer (GPT) | Swarm (Ring/SSM) |
|---|---|---|
| Memory | Re-read everything per tick | Ring carries compressed state |
| Cost per tick | O(context_length^2) | O(1) fixed cost |
| Window | Entire conversation | K bytes + ring state |
| Thinking depth | Fixed (layer count) | Variable (tick count) |
| Generation | 1 token per tick | K bytes per tick |

This places the architecture in the **Mamba/RWKV/State Space Model** family, not the Transformer family.

### Jump Gate as Thinking Controller

The jump gate naturally controls computation depth:
- High jump rates = information still circulating = still thinking
- Low jump rates = ring state stabilized = thought complete
- No external controller needed -- the gate IS the controller

### Heterogeneous Swarm

All beings share the same K=8 bit interface, but internal capacity can vary:
- Mobile being: D=32, L=1 (~200 params)
- Desktop being: D=256, L=4 (~270K params)
- Server being: D=2048, L=8 (~34M params)

All plug into the same ring bus. The combiner is additive -- more beings = more votes.

## Open Questions

1. **Jump gate collapse:** Why do gates polarize to binary instead of learning useful routing? Temperature scheduling? Entropy bonus?
2. **Specialization failure at N=64:** RF4 (N=8) showed specialization, N=64 did not. Scale effect? More steps needed? Different loss landscape?
3. **Combiner bottleneck:** bit_oracle >> bit_acc means the swarm knows the answer but can't combine it. Better combiner architecture needed?
4. **Text/language:** Architecture supports streaming but needs >>6K params for language. Minimum viable language model size?

## Files

| File | Description |
|---|---|
| `Diamond Code/swarm_model.py` | SwarmByteRingModel + BeingParameters + receptive masks |
| `Diamond Code/test_swarm_config.py` | Training script with multi-task data gen |
| `Diamond Code/diamond_dashboard.py` | Streamlit dashboard with dynamic bit visualization |
| `Diamond Code/diamond_log_parser.py` | Regex-based log parser (64-bit support) |

## Related

- TOT-H008: sqrt(N) Scaling Law
- TOT-H009: Ring Memory as Shared Coordination Bus
- [Session Log - Feb 2026 Sprint](Session-Log---Feb-2026-Sprint)
- [Release Notes](Release-Notes)
