# v5 Rust Port — Benchmarks & Design Decisions

This page records the performance benchmarks and design decisions made during the v5.0.0-beta Rust port of the INSTNCT forward pass. Every claim here has been measured on the target hardware (Ryzen 3900X, Windows 11).

## Integer Type Selection

| Type | H=256 ns/token | Relative | Why |
|------|----------------|----------|-----|
| `u32` | 27,000 | **1.0x (baseline)** | Native register width, zero overhead |
| `u8` | 67,500 | 2.5x slower | CPU zero-extends every load to fill 32-bit register |

**Decision:** Use `u32` for charge, threshold, phase table. Use `i32` for activation and incoming signal (needs negative for inhibitory). Use `u16` for neuron indices in topology (memory savings, rarely computed on). Use `u8` only for channel (1-8, rarely read in hot path).

**Applies to ARM too:** Raspberry Pi 4 (Cortex-A72) has 32-bit native ops. u8 still requires zero-extend.

## Loop Pattern: for vs while

| Pattern | H=256 | H=1024 | Why |
|---------|-------|--------|-----|
| `for i in 0..n` | **27 us** | **260 us** | Compiler knows trip count, enables auto-vectorization |
| `while i < n { i += 1 }` | 54 us | 520 us | Compiler can't prove monotonic increment, no SIMD |

**Decision:** Always use `for` range loops. The 2x speedup comes from LLVM auto-vectorization which requires provable trip count.

## Scatter-Add: chunks(4) vs plain loop

| Pattern | H=256 | H=1024 |
|---------|-------|--------|
| `chunks(4).zip()` | **27 us** | **260 us** |
| Plain `for` over edges | 35 us | 340 us |

**Decision:** Use `chunks(4)` for the scatter-add loop. The compiler recognizes the chunk pattern and emits SIMD gather-scatter.

## Memory Layout: SoA vs Bitpacked

Benchmark date: 2026-04-03.

**Bitpacking scheme:** Pack threshold (4 bits) + channel (4 bits) + polarity (1 bit) into a single `u32` per neuron. Keep charge and activation as separate arrays (they mutate every tick).

| H | SoA ns/token | Packed ns/token | SoA faster | Packed smaller |
|---|-------------|-----------------|------------|----------------|
| 256 | 51,192 | 55,520 | **8.5%** | 1.42x (4.2 vs 3.0 KB) |
| 1024 | 838,238 | 848,240 | **1.2%** | 1.42x (17 vs 12 KB) |
| 4096 | 18,502,587 | 18,860,622 | **1.9%** | 1.42x (68 vs 48 KB) |

**Decision:** Keep SoA (Structure of Arrays). The 1.42x memory savings is irrelevant at these sizes (everything fits L1 cache). The shift+mask extract overhead is real. Bitpacking is appropriate for serialization/network transfer, not for the hot path.

**Why SoA wins for SIMD:** Each forward-pass stage touches only one or two fields:
- Decay loop: only `charge[]`
- Input loop: only `activation[]`
- Scatter loop: `activation[]` reads, `incoming[]` writes
- Accumulate: `charge[]` + `incoming[]`
- Spike decision: `charge[]` + `threshold[]` + `channel[]` + `polarity[]` → `activation[]`

Bitpacking forces unpacking all fields even when only one is needed.

## Phase Gating (formerly Wave Gating)

Renamed from "wave gating" to "phase gating" (2026-04-03) for precision: it is phase-shifted threshold modulation, not a generic "wave".

### Current implementation: Cosine LUT

Each neuron has a channel (1-8). A cosine LUT modulates the firing threshold per tick. Different channels prefer different ticks, creating temporal specialization.

**Fixed-point trick:** LUT stores `multiplier * 1000` as `u32`. Hot path is pure integer: `charge * 1000 >= threshold * phase_multiplier`. No float in the forward pass.

**LUT dimensions:** `[[u32; 8]; 9]` — 9 channels (0=no gating) x 8 ticks per period. 288 bytes total.

### Candidate: Walsh-basis boolean layers

Benchmark date: 2026-04-03. Status: **under consideration**, not yet implemented.

Instead of cosine-derived channel values, decompose the 8 channels into 3 independent boolean layers (Walsh basis):

```
8-tick period:              tick 0  1  2  3  4  5  6  7
Layer 0 (period 8, 1 cyc):   +  +  +  +  -  -  -  -
Layer 1 (period 4, 2 cyc):   +  +  -  -  +  +  -  -
Layer 2 (period 2, 4 cyc):   +  -  +  -  +  -  +  -
```

3 bits per neuron select layer membership. 2^3 = 8 combinations = 8 channels. Precomputed into a `[8][8]` LUT for identical hot-path cost.

**Advantages over cosine:**
- Mathematically guaranteed orthogonal (Walsh basis), not approximate (cosine phase shift)
- 3 independently evolvable bits instead of one opaque u8 channel number
- Flipping 1 bit gives a neighboring pattern (smooth mutation landscape)
- LUT built from bit logic, no float math even at construction time

**Benchmark results (Cosine LUT vs Walsh LUT vs Walsh inline):**

| H | Cosine LUT (current) | Walsh LUT | Walsh inline (no LUT) |
|---|---------------------|-----------|----------------------|
| 256 | 43.8 us | 45.8 us (+4.5%) | 56.9 us (+30%) |
| 1024 | 696 us | 687 us (-1.4%) | 766 us (+10%) |
| 4096 | 16.9 ms | 17.0 ms (+0.7%) | 17.3 ms (+2.2%) |

**Key finding:** Walsh LUT matches cosine LUT speed exactly. Walsh inline (runtime bitmask without LUT) is 10-30% slower due to branching overhead. If Walsh is adopted, the LUT approach is mandatory.

### Accuracy test results (2026-04-03)

| Config | Final accuracy | Best accuracy | Notes |
|--------|---------------|---------------|-------|
| **Cosine LUT (current)** | **12.9%** | **13.1%** | Smooth 0.70-1.30 gradient |
| Walsh 3-bool (8 combos) | 5.9% | 7.5% | Binary 0.7/1.3 only |
| Walsh 2-bool (4 combos) | 6.1% | 6.1% | Binary 0.7/1.3, fewer patterns |

Test conditions: H=256, 1800 BUILD steps, 12 workers, identical init seed.

**Decision: REJECTED.** Walsh binary amplitude (hard 0.7 or 1.3, no intermediate values) is too coarse. The cosine LUT's smooth gradient (0.70, 0.79, 1.00, 1.21, 1.30) provides finer temporal selectivity that the training loop relies on. Walsh-basis topology is elegant but the binary on/off threshold modulation destroys the smooth signal the network needs.

If revisited: use Walsh layer membership to select cosine harmonics (smooth values), not binary majority voting.

## Forward Pass Performance Summary

| Platform | H=256 ns/token | Language |
|----------|----------------|---------|
| Python (graph.py) | ~400,000 | Python |
| Rust (instnct-core) | ~27,000 | Rust |
| C (instnct/edge/) | ~14,000 | C |

Rust is 15x faster than Python, 2x slower than C. The C version uses hand-tuned integer tricks (`(wave * 77) >> 8`). Rust can close the gap with further optimization.

## Crate Structure (as of 2026-04-03)

```
instnct-core/src/
  lib.rs                — crate root, public API surface (8 exports)
  parameters.rs         — hyperparameter registry (LIMIT_/NEURON_/GLOBAL_*)
  topology.rs           — ConnectionGraph (edge list + HashSet)
  propagation/
    mod.rs              — integer-only forward pass (~430 lines)
    tests.rs            — 16 unit tests (~650 lines)
```

All modules private, selectively re-exported via `pub use` at crate root.

Lint policy: `#![forbid(unsafe_code)]`, `#![deny(missing_docs, unreachable_pub)]`.
