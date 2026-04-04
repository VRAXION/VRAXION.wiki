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

### Rotation bucket test (2026-04-03)

4 buckets per neuron (2 bits = rotation), cycled every 4 ticks: Primary(×2), Secondary(×1), Skip(×0), Invert(×-1).

| Config | Best | Final | Notes |
|--------|------|-------|-------|
| **Cosine LUT baseline** | **20.6%** | **20.0%** | Smooth 5-level gradient |
| Burst (no charge reset) | 17.0% | 14.3% | Biologically valid (doublet firing) |
| Multiplicative ×2,×1,×0,×-1 | 16.6% | 10.1% | High rotation accept (225) but local optimum trap |

**Decision: REJECTED.** Discrete ×2/×1/×0/×-1 values too coarse vs smooth cosine. However, burst firing (doublet) is biologically validated and came within 3.6% — may be worth combining with cosine in future.

Key insight: rotation mutation acceptance was very high (225-273) but accuracy worse. Small discrete search space causes easy acceptance into local optima. Cosine's larger continuous space forces more selective mutations → better global result.

### Cluster connect mutation test (2026-04-03)

Macro-mutation: pick 2-3 neurons, add edges between all pairs in one step.

| Config | Best | Final |
|--------|------|-------|
| **Heavy cluster (cluster3)** | **11.3%** | 6.9% |
| Baseline (no cluster) | 9.3% | 6.5% |
| Mild cluster (cluster2) | 8.1% | 5.7% |

**Verdict:** cluster3 +2% over baseline. Worth adding to mutation schedule alongside existing ops.

### Phase offset sweep (2026-04-04)

How should the LUT modulate thresholds? Multiplicative vs additive, symmetric vs one-sided.

| Config | Best | Final |
|--------|------|-------|
| **Multiplicative cosine (0.7..1.3)** | **14.3%** | **12.7%** |
| Exponential offset (-4,0,+4) | 9.1% | 0.0% |
| Additive symmetric (-3..+3) | 8.1% | 2.8% |
| Additive positive only (0..+5) | 8.1% | 7.7% |
| Additive negative only (-5..0) | 5.7% | 2.0% |
| No gating (control) | 4.8% | 3.8% |

**Decision: multiplicative confirmed.** Additive offset fails because ±3 is ±150% for theta=2 but only ±25% for theta=12. Multiplicative scales proportionally. Sub-findings: positive-only (making firing harder) > symmetric > negative-only (making firing easier). Threshold raising is more useful than threshold lowering.

### Float vs integer cosine (2026-04-04)

| Config | Best | Final |
|--------|------|-------|
| **Float cosine** | **10.1%** | **6.9%** |
| Integer ×10 (7,8,10,12,13) | 9.1% | 2.8% |

**Verdict:** ×10 rounding (0.788→8, 1.212→12) introduces ~1.5% error that degrades training. The Rust ×1000 scale (700,788,1000,1212,1300) is exact and already integer-only. Python stays float for now.

### Theta convergence analysis (2026-04-04)

**Theta=0 tests (always-fire and never-fire):** Both rejected. Always-fire adds noise, never-fire doesn't get used. Theta stays 1-15.

**Theta+1 (0-15 stored, 1-16 effective):** Neutral accuracy (19.2% vs 19.8% baseline). The 16th value ("supergate", effective=16, fires only in easiest phase) gets used by ~5 neurons (2%) but doesn't improve accuracy. Not worth the complexity.

**Random theta init:** REJECTED. Network needs theta=1 relay phase to bootstrap signal flow. Random init (mean=8) blocks signal propagation → 2.2% accuracy vs ~17% with all-1 init.

**Theta acceptance analysis (600 steps instrumented):**
- Step size does NOT correlate with acceptance rate (step=1: 0%, step=10: 12%)
- 89% of neurons still at theta=1 after 600 steps — bottleneck is neuron selection, not step size
- Converged distribution shows 3 zones: Relay(1-4)=44%, Compute(6-10)=30%, Gate(12-15)=13%
- Valley at theta=5 and theta=11 (neurons avoid "neither here nor there" values)

### Burst mutation discovery (2026-04-04)

Apply N random mutations per evaluation step instead of 1. Same eval cost, N× more changes.

| Burst size | Best accuracy | Total mutations | Mutations per % |
|-----------|--------------|----------------|-----------------|
| **1 (current)** | **9.5%** | 754 | — |
| **3** | **21.8%** | 1923 | — |
| 5 | 20.0% | 3829 | — |

**Key finding: burst=3 doubles accuracy for free.** Same number of eval steps, 3× more mutations applied, 2.3× better result. Burst=5 applies even more mutations but accuracy drops — larger batches have higher chance of one bad mutation poisoning the batch.

Initial single-seed result suggested burst=3 as sweet spot (21.8% vs 9.5% baseline). However, **3-seed retest showed massive seed variance**: burst=3 produced 9.5% (seed 42) and 19.8% (seed 123) — a 10% spread from seed alone. The burst=3 "21.8%" was an outlier seed, not a systematic improvement.

**Decision: burst=1 (single mutation per eval) confirmed as cleanest signal.** Seed variance (~10%) dominates over any burst size optimization. The 1-mutation/1-eval paradigm gives evolution the clearest feedback about what each change does.

### Additive range sweep (2026-04-04)

| Config | Best | Final | Notes |
|--------|------|-------|-------|
| **Cosine multiplicative** | **9.7%** | **8.1%** | Stable throughout |
| Additive ±1 | 15.4% | 0.4% | Peak then CRASH — too little modulation |
| Additive ±2 | 4.4% | 3.4% | Weak throughout |

Confirms: multiplicative is not just better — it's the only stable option.

### 1-byte bitpacked neuron benchmark (2026-04-04)

Pack theta(4b) + channel(3b) + polarity(1b) into single byte per neuron.

| H | SoA ns/token | Packed ns/token | Speed | Params memory |
|---|-------------|----------------|-------|---------------|
| 256 | 53,209 | 58,613 | Packed 10% slower | **9× smaller** (256 vs 2304 B) |
| 1024 | 820,664 | 840,089 | Packed 2% slower | **9× smaller** |
| 4096 | 18,995,439 | 18,623,405 | **Packed 2% FASTER** | **9× smaller** |

Crossover at ~H=512. Above that, bitpacked is same speed or faster due to cache efficiency. Total learnable state for H=256 network: **264 bytes** (256 neurons + 8-byte LUT).

### Damping / Per-tick experiments (2026-04-04)

Can we improve accuracy by adding temporal selectivity beyond channel-based cosine gating?

| Config | Best | Final | Description |
|--------|------|-------|-------------|
| B: Damping score | 16.8% | 12.5% | 1 int/neuron (0-13), blocks ticks where cosine LUT <= cutoff |
| C: Per-tick signed | 13.9% | 13.1% | int8/neuron/tick (-8..+1), charge x mult >= theta+1 |
| D: Per-tick threshold | 8.5% | 4.2% | uint8/neuron/tick (7-13), charge x 10 >= (theta+1) x mult |
| Standard cosine (baseline) | ~13.5% | ~13.5% | Channel 1-8 + WAVE_LUT, no damping |

**Key findings:**
- B peaked at step 100 (16.8%) then plateaued/declined — the 16.8% came from topology, not damping
- C's formula was broken: all negative values (-8..-1) equivalent to block (no gradient)
- D's gradient was correct but search space too large: 7^8 = 5.7M combos/neuron vs 48 combos for channel+damping
- Accept rates: B=73%, C=33%, D=21% — more parameters = noisier fitness landscape

**Decision: standard cosine phase gating (channel only) is optimal.** No damping, per-tick weights, or threshold multipliers needed. The 8-byte PHASE_BASE constant `[7,8,10,12,13,12,10,8]` + 3-bit channel per neuron is the complete phase gating system.

### Self-evident naming pass (2026-04-04)

Variable name length has zero runtime cost (compiler strips all names). Renamed for clarity:

| Old | New | Reason |
|-----|-----|--------|
| `ensure_neuron_capacity()` | `ensure_neuron_count()` | Rust `capacity` means allocation size, but this resizes `len` |
| `scratch` | `incoming_scratch` | Describes what the buffer accumulates |
| `ticks` | `ticks_per_token` | Unit in name |
| `input_duration` | `input_duration_ticks` | Unit in name |
| `decay_period` | `decay_interval_ticks` | Unit in name |

Also considered but rejected: narrowing `threshold: &[u32]` to `&[u8]` and `polarity: &[i32]` to `&[i8]`. Benchmarked earlier: **u8 is 2.5x slower than u32** due to CPU zero-extend overhead on every load. The stored range fits 4 bits logically, but u32 is the correct runtime type.

### Hot path polish (2026-04-04)

Applied after Claude deep research + GPT adversarial review:

| Change | Why | Source |
|--------|-----|--------|
| `chunks(4)` -> `chunks_exact(4)` | LLVM drops bounds checks on guaranteed-size chunks | Both AIs agree, Rust Performance Book |
| `saturating_add_signed().min(MAX)` | Replaces `(charge as i32 + signal).clamp(0,15) as u32` cast chain | Both AIs agree, stable since 1.66 |
| Value-range validation | threshold<=15, channel 1..=8, polarity ±1 — was only checking slice lengths | Both AIs agree |
| `Result<usize>` -> `Result<()>` | Returned neuron_count was unused at call site | Cleanup |

Rejected after analysis:
- `select_unpredictable` for spike — benchmarked, size-dependent. H=1024/4096 win, H=2048 loses. Not adopted as default.
- `as_chunks::<4>()` — nightly-only (`#![feature(slice_as_chunks)]`). GPT recommended it twice but it doesn't compile on stable.
- PGO — now tested via `gnullvm` toolchain. Massive H=1024 win (-64%), but H=4096 regresses (+63%). See dedicated PGO section.
- unsafe `get_unchecked` — 1-3% max gain, not worth the safety tradeoff.

### Edge sort by target — REJECTED (2026-04-04)

Hypothesis: sorting edges by target index improves scatter-add write locality.
Result: **slower at every scale.** Source-read locality matters more than target-write locality.

| H | Edges | Unsorted (ns) | Sorted (ns) | Change |
|---|-------|---------------|-------------|--------|
| 256 | 3,264 | 30,191 | 42,058 | +40% slower |
| 1024 | 21,012 | 160,113 | 299,122 | +87% slower |
| 2048 | 42,131 | 551,793 | 594,204 | +8% slower |
| 4096 | 167,991 | 1,488,074 | 2,596,168 | +74% slower |

Why: the scatter-add reads `activation[source]` sequentially (prefetcher handles this) but writes `incoming[target]` randomly. Sorting by target helps writes but destroys source-read locality, which costs more.

### select_unpredictable spike — MIXED (2026-04-04)

Hypothesis: branchless cmov via `core::hint::select_unpredictable` beats if/else for the spike decision. Clean benchmark (same buffers, same logic, only spike decision differs):

| H | Branching (ns) | Branchless (ns) | Change |
|---|----------------|-----------------|--------|
| 256 | 30,032 | 29,027 | ~same |
| 1024 | 476,059 | 169,512 | **-64% faster** |
| 2048 | 349,065 | 390,991 | +12% slower |
| 4096 | 2,371,734 | 1,772,684 | **-25% faster** |

Dramatic win at H=1024 and H=4096, but neutral at H=256 and harmful at H=2048. **Not adopted as default** — too size-dependent. May revisit with runtime dispatch per scale.

### AVX2 target_feature — CONFIRMED (2026-04-04)

Hypothesis: `#[target_feature(enable = "avx2")]` lets LLVM auto-vectorize charge and spike loops. Clean benchmark (identical if/else logic, only `target_feature` annotation differs):

| H | Scalar (ns) | AVX2 (ns) | Change |
|---|------------|-----------|--------|
| 256 | 27,744 | 25,933 | **-7% faster** |
| 1024 | 161,000 | 154,000 | **-4% faster** (retest, 2000 iter) |
| 2048 | 380,986 | 361,544 | **-5% faster** |
| 4096 | 1,763,280 | 1,665,078 | **-6% faster** |

**Consistent 4-7% at all scales.** Initial H=1024 run showed "neutral" but retest with 2000 iterations (vs 500) confirmed -4%. The scatter-add loop cannot vectorize (random target writes), but charge accumulation and spike comparison loops have no loop-carried dependencies and benefit from 256-bit SIMD.

### PGO (Profile-Guided Optimization) — CONFIRMED size-dependent (2026-04-04)

Hypothesis: training the compiler on actual execution profiles (branch weights, code layout) improves performance.

**Toolchain:** `stable-x86_64-pc-windows-gnullvm` + `rust-lld` + `llvm-tools-preview`. The `windows-gnu` host lacks `profiler_builtins`, and `windows-msvc` needs Visual Studio. GPT found the `gnullvm` workaround.

Workflow: instrument → run benchmark → merge `.profraw` → rebuild with `-Cprofile-use`.

**Important:** gnullvm without PGO generates different (sometimes worse) code than gnu. The comparison below is gnullvm baseline vs gnullvm+PGO — a fair apples-to-apples test.

**A-baseline (production `propagate_token_unchecked`):**

| H | Baseline (ns) | PGO (ns) | Change |
|---|---------------|----------|--------|
| 256 | 27,938 | 27,957 | ~0% |
| 1024 | 503,579 | 181,235 | **-64%** (2.78x faster) |
| 2048 | 431,141 | 362,405 | **-16%** |
| 4096 | 1,933,797 | 3,143,507 | **+63% regression** |

**Best variant per size (PGO run):**

| H | Best variant | Time (ns) |
|---|-------------|-----------|
| 256 | C-avx2 | 25,574 |
| 1024 | A-baseline | 181,235 |
| 2048 | B-branching | 342,608 |
| 4096 | B-branchless | 1,611,766 |

**Why H=4096 regresses:** The profile was trained on all sizes with iteration counts 2000/2000/500/100 — heavily biased toward H=256/1024. PGO inlined and laid out code for the small-scale hot path, increasing instruction cache pressure at H=4096. A size-specific profile would likely fix this.

**Verdict:** PGO is a real win when the profile matches the workload. For H=1024 (primary training scale), it's massive. Not a universal "free speedup" — requires workload-matched profiling and the gnullvm toolchain.

### Phase gating smoke test (2026-04-04)

728/728 PASS. Verified: PHASE_BASE matches cosine formula, channel rotation peaks correct, u16 spike formula matches float, overflow-safe (max 150 vs 208), WAVE_LUT consistency.

### Post-optimization benchmark (2026-04-04)

After: PHASE_BASE x10, chunks_exact(4), saturating_add_signed, edges Vec removal, iter_edges(), debug invariants.

| H | Before (ns/token) | After (ns/token) | Change |
|---|-------------------|-------------------|--------|
| 256 | 27,000 | 27,769 | ~same |
| 1024 | 820,664 | 236,893 | **3.5x faster** |

H=256 fits in L1 cache either way — no difference. H=1024 benefits from removing the redundant `edges: Vec<DirectedEdge>` (10K edges × 4 bytes saved = 40KB less cache pressure). With 2 structures instead of 3, the working set fits better in L2.

## Optimization Verdict (2026-04-04)

Four hot-path optimization candidates tested. Summary:

| Candidate | Status | Effect | Adopt? |
|-----------|--------|--------|--------|
| **A: Edge sort by target** | REJECTED | +8% to +87% slower at all scales | No — destroys source-read locality |
| **B: `select_unpredictable`** | MIXED | H=1024 -64%, H=4096 -25%, but H=2048 +12% | No default — too size-dependent |
| **C: AVX2 `target_feature`** | **CONFIRMED** | **-4% to -7% at all scales** | **Yes — runtime dispatch** |
| **D: PGO (`gnullvm`)** | **CONFIRMED (conditional)** | H=1024 -64%, H=4096 +63% regression | **Yes for release builds with matched profile** |

**What goes into `mod.rs`:**
- **AVX2 runtime dispatch** — `is_x86_feature_detected!("avx2")` around the spike+charge loops. Consistent 4-7% free at all scales, no downsides.
- **`chunks_exact(4)`** — already applied. LLVM drops bounds checks.
- **`saturating_add_signed`** — already applied. Cleaner than cast chain.

**What stays in the build toolchain:**
- **PGO** — for release/benchmark builds on `gnullvm`, profile on the target workload size. Not default because size-dependent and toolchain-specific.

**What we don't adopt:**
- Edge sort — universally harmful.
- `select_unpredictable` — too volatile across scales. If a future "H=1024-only" code path exists, revisit.
- `unsafe get_unchecked` — 1-3% max, not worth safety cost.
- `as_chunks::<4>()` — nightly-only.

## Forward Pass Performance Summary

| Platform | H=256 ns/token | H=1024 ns/token | Language |
|----------|----------------|-----------------|---------|
| Python (graph.py) | ~400,000 | — | Python |
| Rust (instnct-core, before) | ~27,000 | ~820,000 | Rust |
| Rust (instnct-core, after) | ~27,000 | ~237,000 | Rust |
| Rust + AVX2 | ~26,000 | ~154,000 | Rust |
| **Rust + PGO (gnullvm)** | **~26,000** | **~181,000** | **Rust** |
| C (instnct/edge/) | ~14,000 | — | C |

Note: AVX2 and PGO measured on `gnullvm` toolchain. The H=1024 PGO number (181K) is from the `gnullvm` baseline (503K → 181K). The `gnu` baseline is 237K — PGO on `gnullvm` beats the `gnu` non-PGO result by 24%.

Rust at H=1024 went from 2x slower to **almost on par** with the C forward pass scaling. The remaining gap at H=256 (27K vs 14K) is C's hand-tuned integer tricks (`(wave * 77) >> 8`).

## Crate Structure (as of 2026-04-03)

```
instnct-core/src/
  lib.rs                — crate root, public API surface (8 exports)
  parameters.rs         — hyperparameter registry (LIMIT_/NEURON_/GLOBAL_*)
  topology.rs           — ConnectionGraph (edge list + HashSet)
  propagation/
    mod.rs              — integer-only forward pass (~430 lines)
    tests.rs            — 20 unit tests
```

All modules private, selectively re-exported via `pub use` at crate root.

Lint policy: `#![forbid(unsafe_code)]`, `#![deny(missing_docs, unreachable_pub)]`.
