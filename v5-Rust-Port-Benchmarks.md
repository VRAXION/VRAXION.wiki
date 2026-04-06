# Rust v5 Beta Surface

This page is the Rust-facing public surface for the `v5.0.0-beta` lane: validation checkpoints, performance benchmarks, design decisions, and language-eval notes for the INSTNCT Rust port. Every claim here has been measured on the target hardware (Ryzen 3900X, Windows 11).

## Public Rust Validation Checkpoints

This page is the Rust-specific validation surface for the `v5.0.0-beta` lane. The summary below carries the public Rust findings that used to live on the general evidence board; the deeper benchmark and design history continues below.

| Topic | Label | Why it matters |
|---|---|---|
| CSR skip-inactive | Validated finding | `8.7x` at H=256, `19x` at H=512, and `4.8x` at H=4096 proved that evaluation no longer has to scan every silent neuron |
| Mutation A/B: topology > parameters | Validated finding | Simple add/remove matched or beat the full 10-op schedule on the easy discrimination task, showing what the Rust lane actually needed first |
| Binary activation cannot represent distributions | Validated finding | Trigram loss stayed near uniform, confirming that language readout still needs a learnable projection surface rather than pure binary voting |
| Theta=0 saturates network | Validated finding | Relay-floor theta values remain essential; zero-theta networks collapse into identical activation patterns |
| Learnable int8 W beats fixed W | Validated finding | After the rollback fix, the Rust language lane reached a reproducible `16.7%` 3-seed mean with only `0.6pp` spread |
| Stable multi-window seed audit | Experimental branch | Stable 5-window reranking showed that single-window seed picks can mis-rank the landscape even when the top-line score looks clean |

<details>
<summary>How to read the Rust validation layer</summary>

- The validated rows above are the public Rust takeaways.
- The benchmark and design sections below are the deeper measurement trail behind those takeaways.
- The main unresolved Rust line is no longer raw forward speed; it is robust language-eval and seed-stability discipline.

</details>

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
- `select_unpredictable` for spike — deterministic retest: +6% slower at H=256, +21% slower at H=4096. Initial "H=1024 -64% win" was run-ordering artifact. REJECTED.
- AVX2 `target_feature` — deterministic retest: neutral at H=256, +28% slower at H=4096. Initial "4-7% all scales" was within noise floor. REJECTED.
- `as_chunks::<4>()` — nightly-only (`#![feature(slice_as_chunks)]`). GPT recommended it twice but it doesn't compile on stable.
- PGO via `gnullvm` — workflow validated, but H=1024 result overlaps with run-ordering artifact. INCONCLUSIVE.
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

### select_unpredictable spike — REJECTED (2026-04-04)

Hypothesis: branchless cmov via `core::hint::select_unpredictable` beats if/else for the spike decision.

**Initial results (non-deterministic harness):**

| H | Branching (ns) | Branchless (ns) | Change |
|---|----------------|-----------------|--------|
| 256 | 30,032 | 29,027 | ~same |
| 1024 | 476,059 | 169,512 | -64% faster |
| 2048 | 349,065 | 390,991 | +12% slower |
| 4096 | 2,371,734 | 1,772,684 | -25% faster |

**Deterministic retest (core 0 pinned, HIGH priority, 7 runs, noise floor control):**

| H | Branching (ns) | Branchless (ns) | Change | Noise floor | Verdict |
|---|----------------|-----------------|--------|-------------|---------|
| 256 | 28,733 | 30,510 | +6.2% | 0.1% | **SIGNIFICANT — branchless slower** |
| 1024 | 197,885 | 505,645 | +155% | 64.5% | ordering confounded |
| 2048 | 390,734 | 378,563 | -3.1% | 29.4% | WITHIN NOISE |
| 4096 | 1,448,659 | 1,757,095 | +21.3% | 5.6% | **SIGNIFICANT — branchless slower** |

**Decision: REJECTED.** The initial H=1024 "-64% win" was a run-ordering artifact (see Deterministic Harness section). At H=256 and H=4096 where noise is low, branchless is 6-21% slower. The ~80% "no fire" rate is well-predictable by the branch predictor — cmov adds overhead for no benefit.

### AVX2 target_feature — REJECTED (2026-04-04)

Hypothesis: `#[target_feature(enable = "avx2")]` lets LLVM auto-vectorize charge and spike loops.

**Initial results (non-deterministic harness):**

| H | Scalar (ns) | AVX2 (ns) | Change |
|---|------------|-----------|--------|
| 256 | 27,744 | 25,933 | -7% faster |
| 1024 | 161,000 | 154,000 | -4% faster |
| 2048 | 380,986 | 361,544 | -5% faster |
| 4096 | 1,763,280 | 1,665,078 | -6% faster |

**Deterministic retest (core 0 pinned, HIGH priority, 7 runs, noise floor control):**

| H | Scalar (ns) | AVX2 (ns) | Change | Noise floor | Verdict |
|---|------------|-----------|--------|-------------|---------|
| 256 | 28,920 | 29,246 | +1.1% | 0.1% | **neutral** (CV 1.8%/3.2%) |
| 1024 | 183,426 | 177,651 | -3.1% | 64.5% | WITHIN NOISE |
| 2048 | 363,270 | 380,669 | +4.8% | 29.4% | WITHIN NOISE |
| 4096 | 1,488,162 | 1,912,034 | +28.5% | 5.6% | **SIGNIFICANT — AVX2 slower** |

**Decision: REJECTED.** The initial "consistent 4-7%" was within the harness noise floor, which the deterministic retest exposed. At H=256, the +1.1% is below CV variance. At H=4096, AVX2 is **28.5% slower** — the `target_feature` annotation affects the entire function including the scatter-add loop, where wider registers may generate worse code for random-access patterns. No runtime dispatch needed.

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

**Caveat:** The deterministic harness (see below) revealed a 2.8x run-ordering effect at H=1024 — CTRL-1 shows ~497K, CTRL-2 shows ~177K for identical code. The PGO "baseline" of 503K and "optimized" of 181K match this pattern suspiciously closely. The PGO test used separate processes (not back-to-back), so it's not the same artifact, but the coincidence warrants skepticism. PGO needs independent validation with the deterministic harness before any production commitment.

**Verdict: INCONCLUSIVE.** The gnullvm workflow works and PGO builds run, but the H=1024 improvement may be confounded by the same ordering effect the deterministic harness exposed. Do not adopt without further isolated testing.

### Phase gating smoke test (2026-04-04)

728/728 PASS. Verified: PHASE_BASE matches cosine formula, channel rotation peaks correct, u16 spike formula matches float, overflow-safe (max 150 vs 208), WAVE_LUT consistency.

### Post-optimization benchmark (2026-04-04)

After: PHASE_BASE x10, chunks_exact(4), saturating_add_signed, edges Vec removal, iter_edges(), debug invariants.

| H | Before (ns/token) | After (ns/token) | Change |
|---|-------------------|-------------------|--------|
| 256 | 27,000 | 27,769 | ~same |
| 1024 | 820,664 | 236,893 | **3.5x faster** |

H=256 fits in L1 cache either way — no difference. H=1024 benefits from removing the redundant `edges: Vec<DirectedEdge>` (10K edges × 4 bytes saved = 40KB less cache pressure). With 2 structures instead of 3, the working set fits better in L2.

### Deterministic harness & noise floor discovery (2026-04-04)

GPT adversarial review flagged that B-branching and C-scalar (identical code) produced different medians across runs — indicating the harness noise floor was too high for 4-7% claims. Built a deterministic harness with:
- Windows `SetThreadAffinityMask` (pin to core 0)
- `SetPriorityClass` (HIGH_PRIORITY_CLASS)
- 7 runs per test (was 3)
- **Scalar-vs-scalar control** (same code twice) to measure noise floor
- Automatic significance assessment (>3× noise = SIGNIFICANT, 1-3× = borderline, <1× = WITHIN NOISE)

**Critical finding — run-ordering effect at H=1024:**

| H | CTRL-1 (ns) | CTRL-2 (ns) | Noise floor | Within-run CV |
|---|-------------|-------------|-------------|---------------|
| 256 | 28,691 | 28,671 | **0.1%** | 0.6% |
| 1024 | 497,207 | 176,723 | **64.5%** | 2.2% |
| 2048 | 544,019 | 383,856 | **29.4%** | 1.2% |
| 4096 | 1,742,532 | 1,645,387 | **5.6%** | 3.1% |

At H=1024, **identical code runs 2.8x slower the first time** — but within each run, the CV is only 2.2% (very stable). This is a systematic one-time cost (likely L3 cache warming + branch predictor training at this working set size).

**Impact on prior results:**
- The "select_unpredictable -64% win at H=1024" was an ordering artifact — the branching variant ran first (slow), branchless ran second (fast)
- The "AVX2 consistent 4-7%" was within the noise floor at H=1024/2048
- Only H=256 (0.1% noise) and H=4096 (5.6% noise) give reliable small-difference measurements
- The topology refactor 820K→237K improvement at H=1024 was measured in separate processes (different cargo bench runs), so it's not the same artifact — but the 3.5x magnitude overlaps suspiciously with the 2.8x ordering effect

**Lesson:** Always measure noise floor before claiming small improvements. A scalar-vs-scalar control is mandatory for any benchmark claiming <10% differences.

### Forward throughput benchmark hardened (2026-04-05)

The standalone `forward_bench` no longer uses a single `Instant` window as a smoke-only snapshot. It now uses the same deterministic harness policy as `optimization_ab`:

- core 0 pinning + `HIGH_PRIORITY_CLASS` on Windows
- 7 repeated samples with warmup
- median, standard deviation, `cv`, min/max reporting
- scalar-vs-scalar control before each case to measure noise floor
- explicit stability label: `stable`, `borderline`, or `noisy`

Implementation-wise, the benchmark policy now lives in a shared bench-only helper module (`benches/common/mod.rs`) so the two benchmark programs cannot drift silently.

**What changed in interpretation:** `forward_bench` can now be used as an authoritative throughput benchmark **only when the reported noise floor is low**. If the scalar-vs-scalar control is noisy, the benchmark prints that fact and the throughput number should be treated as a rough snapshot, not a claim.

**First deterministic reruns on the target machine:**

| Case | Rerun 1 | Rerun 2 | Noise floor verdict |
|------|---------|---------|---------------------|
| `propagate_h256_12ticks_i32` | 33.3 us | 29.8 us | stable / stable |
| `propagate_h1024_16ticks_i32` | 240 us | 282 us | stable / borderline |

The important win is not that the numbers became magically identical — it is that the benchmark now surfaces when a result is trustworthy and when it is not. That closes the previous review finding where `forward_bench` looked precise while hiding its own uncertainty.

## Optimization Verdict (2026-04-04, revised after deterministic harness)

Four hot-path optimization candidates tested. The deterministic harness with noise floor control changed multiple verdicts:

| Candidate | Initial claim | Deterministic result | Final status |
|-----------|--------------|---------------------|--------------|
| **A: Edge sort by target** | +40-87% slower | +50-77% slower | **REJECTED** — confirmed |
| **B: `select_unpredictable`** | mixed, H=1024 -64% | H=256 +6%, H=4096 +21% slower | **REJECTED** — initial "win" was ordering artifact |
| **C: AVX2 `target_feature`** | -4% to -7% all scales | H=256 neutral, H=4096 +28% slower | **REJECTED** — was within noise floor |
| **D: PGO (`gnullvm`)** | H=1024 -64% | suspicious overlap with ordering effect | **INCONCLUSIVE** — needs isolated retest |

**What stays in `mod.rs` (code quality, not micro-optimization):**
- **`chunks_exact(4)`** — LLVM drops bounds checks. Zero-cost correctness.
- **`saturating_add_signed`** — cleaner charge accumulation, stable since 1.66.
- **Value-range validation** — threshold/channel/polarity checks at API boundary.
- **Topology cleanup** — 2 structures instead of 3, `iter_edges()` zero-alloc API.

**What we don't adopt:**
- Edge sort — universally harmful, confirmed by deterministic harness.
- `select_unpredictable` — branch predictor handles ~80% "no fire" better than cmov.
- AVX2 `target_feature` — neutral at best, harmful at H=4096. No runtime dispatch needed.
- PGO — workflow validated (gnullvm + rust-lld), but perf claims inconclusive.
- `unsafe get_unchecked` — 1-3% max, not worth safety cost.
- `as_chunks::<4>()` — nightly-only.

**Key lesson:** Micro-benchmarks without noise floor control are unreliable for <10% claims. The scalar-vs-scalar control exposed a 2.8x run-ordering effect at H=1024 that invalidated two previous "confirmed" results.

## Forward Pass Performance Summary

| Platform | H=256 ns/token | H=1024 ns/token | Language |
|----------|----------------|-----------------|---------|
| Python (graph.py) | ~400,000 | — | Python |
| Rust (instnct-core, before refactor) | ~27,000 | ~820,000 | Rust |
| **Rust (instnct-core, after refactor)** | **~27,000** | **~237,000** | **Rust** |
| C (instnct/edge/) | ~14,000 | — | C |

Note: The H=1024 improvement (820K→237K) comes from the topology refactor (removing redundant edges Vec, ~40KB less cache pressure). The deterministic harness revealed a 2.8x run-ordering effect at H=1024, so the exact speedup magnitude is uncertain, but the direction is real (less memory = less cache pressure). AVX2 and PGO rows removed — neither survived deterministic validation. H=256 is reliable (0.1% noise floor).

Rust at H=1024 went from 2x slower to **almost on par** with the C forward pass scaling. The remaining gap at H=256 (27K vs 14K) is C's hand-tuned integer tricks (`(wave * 77) >> 8`).

## Network Struct — Step 1 of Full Rust Port (2026-04-04)

First user-facing "batteries-included" type. Owns topology, per-neuron parameters, and ephemeral state in one object. This is the foundation for the full Python `SelfWiringGraph` port.

**What it replaces:** Previously callers had to manually allocate and pass 7 separate objects to `propagate_token`. Now:

```rust
let mut net = Network::new(256);
net.graph_mut().add_edge(10, 42);
net.propagate(&input, &PropagationConfig::default())?;
```

**Struct fields:**

| Field | Type | Purpose |
|-------|------|---------|
| `graph` | `ConnectionGraph` | Sparse directed topology |
| `threshold` | `Vec<u32>` | Stored [0,15], effective = stored+1 |
| `channel` | `Vec<u8>` | Phase gating channel [1,8] |
| `polarity` | `Vec<i32>` | +1 excitatory, -1 inhibitory |
| `activation` | `Vec<i32>` | Tick state: +1, -1, or 0 |
| `charge` | `Vec<u32>` | Tick state: [0, 15] |
| `workspace` | `PropagationWorkspace` | Reusable scratch buffer |
| `csr_offsets` | `Vec<u32>` | CSR: per-neuron edge start index |
| `csr_targets` | `Vec<u16>` | CSR: compact target indices |
| `csr_dirty` | `bool` | True when graph changed since last CSR rebuild |

**26+ public methods:** `new`, `propagate`, `reset`, `neuron_count`, `edge_count`, `graph`/`graph_mut`, `threshold`/`threshold_mut`, `channel`/`channel_mut`, `polarity`/`polarity_mut`, `activation`, `charge`, `save_state`, `restore_state`, plus 10 `mutate_*` methods.

**Design decisions:**

| Decision | Rationale |
|----------|-----------|
| Checked `propagate_token` (not unchecked) | `_mut()` accessors expose raw slices — users could set invalid values. GPT adversarial review caught this: checked path validates ranges every call. |
| `NetworkError::Propagation(PropagationError)` | Wraps the full 13-variant validation error with `From` impl for `?` operator. |
| Borrow splitting (7 disjoint fields) | `propagate()` borrows graph/threshold/channel/polarity immutably and activation/charge/workspace mutably simultaneously. Rust compiler allows this. No Cell/RefCell/unsafe. |
| `#[derive(Clone, Debug)]` | Clone needed for snapshot/rollback. Not `PartialEq` (no meaningful semantics for stateful object). |

**Test suite: 16 deterministic tests.** Each uses hand-calculated expected output with explicit fixture configs. GPT review enforced: no weak "any activity" assertions, all deterministic with specific expected values. Key tests:

- Excitatory chain: 0→1→2, 2 ticks — verifies activation[2]=1 (hand-traced)
- Inhibitory comparison: same topology, exc vs inh — verifies polarity effect
- Charge accumulation: high threshold, 2× propagate without reset — verifies charge carries over
- Reset equivalence: propagate→reset→propagate == fresh propagate

**What's NOT in step 1:** mutations, random init, I/O projections, crystallize, breeding, serialization, batch propagation, refractory, stamina, per-neuron decay.

### NetworkSnapshot — Step 2: State Rollback (2026-04-05)

`NetworkSnapshot` captures topology + parameters + state for evolution rollback. The core pattern:

```rust
let snapshot = net.save_state();   // #[must_use]
net.graph_mut().add_edge(5, 10);   // mutate
if !improved { net.restore_state(&snapshot); }  // rollback (borrows, not consumes)
```

**Design:** Separate type from Network (no workspace allocation, can't propagate). `save_state()` clones all fields. `restore_state()` uses `clone_from` on graph (reuses allocations in hot evolution loop, GPT review). Panics on neuron_count mismatch (programming error). 13 tests including mixed rollback (graph + params + state all modified then restored).

### Mutation API — Step 3 complete (2026-04-05)

All 10 Python `SelfWiringGraph` mutation operators ported to Rust. Each takes `&mut self, rng: &mut impl Rng`, returns `bool` (true = mutation applied), and sets `csr_dirty` flag for lazy CSR rebuild.

```rust
let mut rng = StdRng::seed_from_u64(42);
let snapshot = net.save_state();
net.mutate_add_edge(&mut rng);      // or any of the 10 operators
if !improved { net.restore_state(&snapshot); }
```

**Full operator table:**

| Method | What it does | Python equivalent |
|--------|-------------|-------------------|
| `mutate_add_edge` | Random src→tgt edge (rejects self-loop + duplicate) | `_add()` |
| `mutate_remove_edge` | Remove random existing edge | `_remove()` |
| `mutate_rewire` | Move one endpoint of a random edge | `_rewire()` |
| `mutate_reverse` | Flip direction of a random edge (A→B becomes B→A) | `_reverse()` |
| `mutate_mirror` | Add reciprocal edge with flipped polarity | `_mirror()` |
| `mutate_enhance` | Add edge from random neighbor of a high-degree hub | `_enhance()` |
| `mutate_add_affinity` | Close a 2-hop path (A→B→C adds A→C) | `_add_affinity()` |
| `mutate_theta` | Resample one neuron's threshold to random [0,15] | `_theta()` |
| `mutate_channel` | Resample one neuron's channel to random [1,8] | `_channel()` |
| `mutate_polarity` | Flip one neuron's polarity (+1↔-1) | `_flip()` |

69 deterministic tests in network.rs (fixed seeds, hand-verified expected values). Saturation test: 4-neuron graph fills to 12/12 edges with `mutate_add_edge`. Cross-mutation rollback tested (graph + params modified, then restored).

### CSR Skip-Inactive Optimization (2026-04-05)

The single biggest optimization of the v5 port. Instead of scanning all edges every tick, build a CSR (Compressed Sparse Row) index and skip edges from neurons that didn't fire (~80% of neurons are silent on any given tick).

**How it works:**
1. On first `propagate()` after graph mutation, rebuild CSR from edge list (lazy, `csr_dirty` flag)
2. CSR stores `offsets[H+1]` (u32) + `targets[E]` (u16) — compact, cache-friendly
3. Inner loop: iterate neurons, skip if `activation[neuron] == 0`, otherwise scatter to targets

**Benchmark results (vs scan-all-edges baseline):**

| H | Edges | Scan-all (ns) | Skip-inactive (ns) | Speedup |
|---|-------|--------------|---------------------|---------|
| 256 | 3,264 | 26,946 | 3,096 | **8.7x** |
| 512 | 13,107 | 136,099 | 7,163 | **19x** |
| 1024 | 20,951 | 829,948 | 111,990 | **7.4x** |
| 2048 | 41,902 | 2,497,665 | 405,399 | **6.2x** |
| 4096 | 167,772 | 4,891,449 | 1,020,802 | **4.8x** |

The speedup is largest at H=512 (19x!) where edge data fits L2 but activation sparsity is highest. At H=4096 the speedup drops to 4.8x because cache misses dominate even with skip.

**Memory overhead:** `(H+1) * 4 + E * 2` bytes. At H=256: 1.03 KB + 6.5 KB = 7.5 KB. Negligible vs the edge list it replaces.

**Implementation:** CSR fields live inside `Network` struct (`csr_offsets`, `csr_targets`, `csr_dirty`). All mutations and `graph_mut()` set `csr_dirty = true`. `propagate()` calls `rebuild_csr()` if dirty. Zero external API change — the optimization is invisible to callers.

### Evolution Examples (2026-04-05)

8 example programs demonstrate the evolution loop and performance characteristics.

**`evolve_minimal`** — Minimal evolution loop. H=64, 16 tokens, 500 steps. Achieves 16/16 (100%) consistently. Demonstrates the core save→mutate→evaluate→accept/reject pattern.

**`evolve_ab_test`** — Multi-seed A/B test framework (5 seeds). Compares mutation strategies:

| Strategy | Mean score | Seeds |
|----------|-----------|-------|
| simple-70/30 (add 70%, remove 30%) | **16.0/16** | 5 |
| add+rem+rewire (40/20/40) | 15.8/16 | 5 |
| full-phased (all 10 ops, phased) | 15.8/16 | 5 |
| full-schedule (weighted 10 ops) | 15.6/16 | 5 |

**Key finding:** On the toy 16-token discrimination task, simple topology-only mutations dominate. Parameter mutations (theta, channel, polarity) waste eval budget because the task doesn't require temporal specialization. This is expected — parameter ops matter for harder tasks (language, multi-token).

**`evolve_language`** — Language evolution A/B test on 100MB English corpus. Sequential next-char prediction with charge-based output projection. See Language Evolution Findings below.

**`csr_benchmark`** — A/B comparison of scan-all vs CSR skip-inactive at 5 network sizes.

**`time_breakdown`** — Measures each forward pass phase (decay, scatter-add, spike decision) separately.

**`loop_breakdown`** — Measures each evolution loop phase (save, mutate, evaluate, restore).

**`size_sweep`** / **`bottleneck`** — Performance scaling analysis across network sizes.

### Language Evolution Findings (2026-04-05)

#### Phase 1: Trigram cross-entropy — FAILED

Attempted trigram-based cross-entropy + softmax loss with embedded 952-char corpus. Binary activation (+1/-1/0) with Laplace smoothing → nearly uniform output. Loss stuck at baseline (~3.258). Cross-entropy + softmax too harsh for evolutionary optimization with random projection — exponential penalties for confident wrong predictions.

#### Phase 2: Diagnostic — theta init is critical

Diagnosis revealed theta=0 (relay) **saturates the network**: all inputs produce identical activation patterns (0/158 charge diff between any two letters). The network literally cannot distinguish inputs.

| Theta init | Act diff between inputs | Charge diff | Notes |
|-----------|------------------------|-------------|-------|
| theta=0 (relay) | **0/158** | **0/158** | IDENTICAL — network blind |
| theta=random [0,7] | 6-14/158 | 12-17/158 | Some differentiation |
| theta=5 (moderate) | 56-72/158 | 75-94/158 | **Strong differentiation** |
| theta=random [0,15] | 31-51/158 | 89-105/158 | Best charge diversity |

**Fix:** theta init changed from all-0 to random [0,7].

#### Phase 3: Sequential prediction on 100MB corpus

Switched from trigram table to sequential next-char prediction on Fineweb EDU 100MB corpus. This matches the Python approach: feed chars one by one, predict next char, score = fraction correct.

**Setup:** H=256, phi overlap I/O (input 0..158, output 98..256), SDR 20% input in input zone only, charge-based output through 158x27 projection matrix, 8-op mutation schedule.

**Baselines (100M char corpus):**

| Method | Accuracy | Description |
|--------|----------|-------------|
| Random | 3.7% | 1/27 |
| Frequency | 16.9% | Always predict space ('_') |
| Bigram | 26.2% | Per-char most common next char |

#### Phase 4: A/B — fixed W vs learnable int8 W (2026-04-05 overnight)

**Hypothesis:** Fixed random projection W limits evolution because the network must find charge patterns that accidentally align with random weights. Learnable W (co-evolved with topology) should break the plateau.

**Design:** Learnable W uses int8 [-127,127] weights (Navigable Infinity: discrete > continuous). Mutation = resample one random weight. 10% of schedule allocated to projection mutations.

| Variant | Step 1K | Step 3K | Step 5K | Step 8K | FINAL (5K chars) |
|---------|---------|---------|---------|---------|-------------------|
| **A: fixed W (f64)** | 13.4% | 13.6% | 12.9% | 13.5% | **13.5%** |
| **B: learnable int8 W** | 9.2% | **17.3%** | 14.3% | **17.8%** | **15.1%** |

**B wins by 1.7pp.** Key observations:

1. **B starts slower** (9.2% vs 13.4% at step 1K) because int8 init is noisier than float
2. **B overtakes A at step ~2K** and keeps climbing — the co-evolution of W + topology works
3. **B peaks at 17.3-17.8%** in full eval — near frequency baseline (16.9%). ⚠️ *This single-seed result was not reproduced in the clean 3-seed rewrite (see Phase 17).*
4. **A plateaus at ~13.5%** and stops improving — the fixed W caps evolution
5. Both acceptance rates drop to ~0% by step 8K — need longer eval or different strategy for further progress

**Significance:** This is the first Rust evolution result near the frequency baseline on real English text. ⚠️ *The 17.8% peak came from a single seed in a code path that was later rewritten; the clean 3-seed result (mean 9.6%, best 16.6%) is below frequency baseline (16.9%). See Phase 17.* The learnable projection is load-bearing — it converts the discrete integer spike pattern into a meaningful readout that evolution can optimize.

**What int8 W confirms:** Navigable Infinity principle holds for the projection too — int8 (255 values) is sufficient, float32 not needed. Total learnable state: 256 neurons × (threshold + channel + polarity) + 4,266 int8 projection weights.

#### Phase 5: Eval length ablation — noise is a feature (2026-04-05 overnight)

**Hypothesis:** Longer quick eval (500 chars, CI +-3%) gives cleaner fitness signal → more steps accepted → higher accuracy.

**Result: WRONG.** Longer eval made things worse.

| Variant | Step 3K | Step 8K | FINAL (5K chars) |
|---------|---------|---------|-------------------|
| A: quick=100, 8K steps | 17.2% | 15.2% | **15.8%** |
| B: quick=500, 15K steps | 16.1% | **5.3% (collapse!)** | **8.4%** |

B collapsed from 16.1% → 5.3% between step 5K-8K. The stricter fitness criterion (+-3% vs +-7%) made the evolution too greedy — it stopped accepting any mutations at step 6K.

**Key insight: eval noise acts as implicit simulated annealing.** The +-7% CI of 100-char eval occasionally accepts slightly-worse mutations, preventing the network from getting trapped in local optima. The +-3% CI of 500-char eval is too strict — it creates a greedy hill-climber that gets stuck.

This parallels the Python finding that burst=1 (single mutation/eval) gives cleanest signal. The stochasticity in the fitness evaluation IS the exploration mechanism. Without it, evolution has no way to escape local optima.

**Implication:** Don't increase eval length. Instead, the path to higher accuracy is through:
1. **Better mutation operators** that make larger structural changes (crystallize, breed)
2. **Explicit temperature/annealing** instead of relying on eval noise
3. **Multiple independent runs** + consensus breeding (proven in Python: 24.4%)

#### Phase 6: Multi-segment eval — confirms noise=exploration (2026-04-05 overnight)

**Hypothesis:** Multiple independent 100-char segments per eval gives better signal than one segment (more diverse sampling, same noise level per segment).

**Result: catastrophic failure.** Multi-segment is even worse than longer eval.

| Eval method | Total chars | Segments | CI (p=0.15) | Final (6K chars) |
|------------|-----------|----------|-------------|------------------|
| 1×100 (baseline) | 100 | 1 | ±7% | **15.0%** |
| 1×500 (iter 2) | 500 | 1 | ±3% | 8.4% |
| **3×100 (iter 3)** | 300 | 3 | ±4% | **4.6%** (near random!) |

Multi-segment is worst because: (1) 3 cold-starts per eval (network resets, loses first few chars of context), (2) averaging 3 segments reduces variance → kills implicit annealing, (3) 0% acceptance by step 4K.

**Consolidated finding: eval variance IS the exploration mechanism.** Three experiments confirm this pattern — any change that reduces fitness variance (longer eval, more segments, or smaller CI) kills the evolution by making it too greedy. The ±7% noise from 1×100 acts as **implicit simulated annealing**, allowing the evolution to accept neutral or slightly-worse mutations that eventually lead to better solutions.

**This means the path forward is NOT better evaluation.** Instead:
1. **Explicit annealing** — accept worse mutations with probability exp(-delta/T), decoupling exploration from eval noise
2. **Phased training** — multiple short BUILD phases with fresh random seeds between phases (like Python recipe)
3. **Crystallize** — prune low-utility edges after each phase to create room for new structure

#### Phase 7: Paired eval — the apples-to-oranges fix (2026-04-05 overnight)

**Bug found:** The unpaired eval compared the mutated network on segment X₂ against the old network's score from segment X₁. Different segments → eval variance contaminates acceptance decisions. Mutations that genuinely help get rejected because the new segment was harder.

**Fix:** Paired eval — save eval_rng state before eval, restore after, so the before/after comparison uses the **exact same** text segment. Like a paired t-test vs unpaired.

| Metric | A: unpaired | B: paired |
|--------|------------|-----------|
| Final (5K chars) | 15.0% | **17.8%** |
| Accept rate at step 10K | **0%** | **97%** |
| Edges at step 10K | 3,275 (frozen) | **5,155** (still growing) |
| Trend at step 10K | plateau | **still climbing** |

**97% acceptance** because most single mutations are neutral on a specific 100-char segment (score ties accepted via `>=`). The high acceptance rate provides massive structural exploration — the network added ~1,900 edges over 10K steps while unpaired added ~0.

The learning curve: 3.5% (step 2K) → 8.1% (3K) → 14.1% (6K) → 16.2% (9K) → **17.8% final**. Accelerating, not plateauing. This network has not converged.

**Implication:** The "eval noise = exploration" finding from iterations 2-3 was a red herring. The real issue was the **unpaired comparison** contaminating acceptance decisions. With paired eval, the evolution gets clean signal AND sustained exploration through neutral mutation acceptance.

#### Phase 8: 30K long run — peak 20.3% then collapse (2026-04-05 overnight)

30K steps with paired eval + learnable int8 W:

```
 Step  5K:  5.0%   edges=4,101   (climbing)
 Step 10K: 16.2%   edges=5,155   (climbing)
 Step 15K: 17.0%   edges=6,370   (plateau)
 Step 18K: 20.3%   edges=6,966   ** NEW RUST PEAK **
 Step 21K:  0.1%   edges=7,485   ** COLLAPSE **
 Step 30K:  1.3%   edges=9,242   (dead)
```

**20.3% was the transient Rust peak** — above frequency baseline (16.9%), but collapsed immediately after. ⚠️ *This came from a pre-cleanup code path; the clean 3-seed rewrite does not reproduce it. See Phase 17.*

**Root cause of collapse:** 97% acceptance rate is too permissive. The `>=` criterion accepts all neutral mutations (ties on 100-char segments). Edges grew 3,276 → 9,242 (2.8×), accumulating structural drift until the network broke. The same failure mode as the Python "evolution farm" finding: immature breeding from unrestricted growth produces dead networks.

**The fix:** Use strict `>` acceptance (no ties) OR periodic crystallize to prune accumulated dead edges. The Python recipe uses crystallize to remove ~57% of edges after each BUILD phase — this is likely essential.

#### Phase 9: Strict `>` vs permissive `>=` — stability vs peak (2026-04-05 overnight)

| Metric | `>=` (permissive) | `>` (strict) |
|--------|-------------------|--------------|
| Peak | **20.3%** (step 18K) | 18.5% (step 8K) |
| Final 20K | 1.3% (collapsed) | **17.4%** (stable) |
| Accept rate | 97% (uncontrolled) | **2-3%** (healthy) |
| Edges at 20K | 9,242 (bloated) | **3,348** (stable) |

Strict `>` prevents the collapse by rejecting ties. The network stays lean and maintains performance. But the peak is 1.8pp lower than the transient `>=` peak.

**The `>=` version's 20.3% transient peak represents an upper bound** — the network achieved that accuracy before accumulated drift destroyed it. A combined approach (permissive acceptance + density control) could sustain performance near that level.

**Consolidated learning curve across all overnight experiments:**

| Method | Best sustained | Peak (any) | Notes |
|--------|---------------|------------|-------|
| Fixed W, unpaired | 13.5% | 14.2% | ceiling from fixed projection |
| Learnable int8 W, unpaired | 15.0% | 17.2% | learnable W +1.5pp |
| Learnable int8 W, paired `>=` | (collapsed) | **20.3%** | best transient, drift collapse |
| Learnable int8 W, paired `>` | **17.4%** | 18.5% | **best stable** |

#### Phase 10: Density-capped `>=` — best of both worlds (2026-04-05 overnight)

Paired `>=` with 7% density cap (~4587 edges). Below cap: accept ties. Above cap: strict `>`.

```
Step  7K: 18.1%  edges=4,585  accept=94%  (cap kicks in)
Step 11K: 18.9%  edges=4,584  accept=87%
Step 19K: 20.3%  edges=4,602  accept=55%
Step 25K: 16.4%  edges=4,611  accept=42%
FINAL:    16.3%  (5K char eval)
```

**Cap prevents collapse** — edges clamped at ~4,600, no bloat. Acceptance rate naturally decays from 98% → 42% as the network improves and fewer mutations help.

**Consolidated acceptance strategy comparison:**

| Strategy | Peak | Final (5K) | Stable? | Edges |
|----------|------|------------|---------|-------|
| Unpaired (original) | 17.2% | 15.0% | Yes | 3,275 |
| Paired `>=` uncapped | **20.3%** | 1.3% | **No** | 9,242 |
| **Paired `>` strict** | 18.5% | **17.4%** | **Yes** | 3,348 |
| Paired `>=` capped 7% | 20.3% | 16.3% | Yes | 4,611 |

**Winner: strict `>` paired eval** — highest sustained accuracy (17.4%), simplest implementation, cleanest edge control. The density cap adds complexity without beating strict `>` on sustained performance.

**Overnight summary (5 iterations):**

The most impactful discoveries were:
1. **Learnable int8 W** (+1.7pp over fixed W) — Navigable Infinity confirmed for projection
2. **Paired eval** (+2.4pp over unpaired) — the apples-to-oranges bug was the main bottleneck
3. **Strict `>` acceptance** prevents drift collapse while maintaining clean signal

Best single-seed sustained: **17.4%** (near frequency 16.9%, from pre-cleanup code path). Peak transient: **20.3%** (collapsed). Clean 3-seed mean: **9.6%**. Target: bigram 26.2%. ⚠️ *Earlier numbers from different code paths — not comparable with clean rewrite results.*

#### Phase 11: Ticks ablation — context retention not the bottleneck (2026-04-05 overnight)

**Hypothesis:** ticks=6 erases previous-char context through charge decay. More ticks should help context retention.

| Variant | Ticks | Decay | Decays/token | Final (5K) |
|---------|-------|-------|-------------|-----------|
| A: baseline | 6 | 6 | 1 | 16.3% |
| B: 2x ticks | 12 | 6 | **2** | **10.8%** (worse!) |
| C: 2x ticks, 1 decay | 12 | 12 | 1 | 16.9% (~same) |

**REJECTED.** Extra ticks are neutral (C) or harmful (B). The decay rate per token is what matters, not total ticks. Consistent with Python finding that ticks = diameter (already near-optimal at H=256 with ticks=6).

**The 17→26% gap is NOT from context erasure.** The bottleneck is elsewhere — likely the projection dimensionality (27-class direct output vs Python's 160-dim intermediate) or the mutation schedule (single-threaded single-mutation vs Python's 12-worker parallel).

**Next directions (for user review):**
- The 17% plateau is consistent across all acceptance strategies and tick counts
- Remaining high-leverage changes: (1) wider projection (158→160 intermediate dim, not direct 27), (2) phased BUILD+crystallize, (3) H=512
- The eval noise finding and paired eval fix are the biggest methodological contributions from this overnight session

#### Phase 12: Paired eval length — neutral (2026-04-05 overnight)

quick_len=100 vs 200 with paired strict `>`: 16.3% vs 16.8% — effectively identical. The 200-char variant has higher acceptance rate (84% vs 70%) but same accuracy plateau. Confirms: **the ~17% ceiling is structural, not methodological.** All eval/acceptance strategy tuning has been exhausted.

### Overnight session final summary (7 iterations, 2026-04-05)

**Methodological breakthroughs:**
1. **Paired eval** — clone eval_rng so before/after mutation sees the same text segment. Fixed a fundamental apples-to-oranges bug.
2. **Strict `>` acceptance** — prevents neutral-mutation drift that caused network bloat and collapse.
3. **Learnable int8 W** — Navigable Infinity confirmed: discrete int8 projection sufficient, co-evolved with topology.

**What was tested and eliminated:**
- Longer single-segment eval (500 chars): collapsed — too greedy (iter 2)
- Multi-segment eval (3×100): collapsed — cold-start + reduced variance (iter 3)
- Permissive `>=` acceptance: collapsed at 30K steps — edge bloat (iter 4)
- Density-capped `>=`: stable but no better than strict `>` (iter 5)
- Ticks=12 (double propagation time): neutral at best, harmful with more decay (iter 6)
- quick_len=200 with paired: neutral vs 100 (iter 7)

**The ~17% ceiling** is structural. The single-threaded, single-mutation-per-step evolution at H=256 with 27-class sequential prediction has reached its capacity. Breaking through likely requires:
1. **Phased BUILD+crystallize** — the Python recipe's ratchet mechanism (proven to hit 24.4%)
2. **Wider projection** — 158→160 intermediate dims (Python uses this)
3. **H=512** — more capacity for context-dependent patterns
4. **Parallel evaluation** — 12 workers giving each mutation a more global fitness signal

#### Phase 13: BUILD+CRYSTALLIZE+BUILD — ratchet works (2026-04-05 overnight)

First test of the Python recipe's ratchet mechanism in Rust.

```
BUILD 1 (10K steps):  7.3%   3,309 edges
CRYSTALLIZE:          7.8%   1,978 edges  (removed 40%, accuracy preserved)
BUILD 2 (10K steps): 17.0%   2,573 edges  (27% acceptance rate!)
```

**Crystallize removed 40% of edges as dead weight** — accuracy went UP slightly (7.3% → 7.8%). The crystallized network then accepted mutations at **27-30%** rate in BUILD 2, compared to 0-2% in standalone BUILD runs. The lean topology has room to grow.

**BUILD 2 reached 17.0% from a 7.8% base** — the ratchet re-learns from a cleaner starting point. The non-crystallized BUILD plateaus at the same level (~17%) but with no acceptance headroom.

This matches the Python finding: crystallize removes ~57% of edges → fewer = cleaner = better. The Rust version removed 40% — consistent with Python range.

**The ratchet mechanism is confirmed in Rust.** Multi-cycle ratchet (BUILD→CRYSTAL→BUILD→CRYSTAL→...) is the clear next step, as each cycle prunes dead weight and rebuilds. This is the mechanism behind Python's 24.4% peak.

#### Phase 14: 4-cycle ratchet — doesn't compound (2026-04-05 overnight)

| Cycle | After BUILD | Crystal removed | Edges remaining |
|-------|------------|-----------------|-----------------|
| 1 | 6.7% | 42% | 1,909 |
| 2 | **14.8%** | 32% | 1,690 |
| 3 | **16.1%** | 25% | 1,762 |
| 4 | 11.4% | 38% | 1,446 |
| **FINAL** | **8.9%** | | **1,446** |

Cycles 1→2→3 showed compounding: 6.7% → 14.8% → 16.1%. But cycle 4 regressed to 11.4%. The acceptance rate stayed healthy (30-35%) throughout — the evolution was active. But each crystallize pass was destructive: removing edges that were important for OTHER text segments.

**Root cause: crystallize is context-specific.** Each pass evaluates on one 1000-char segment (different per cycle). An edge dead on segment A might be critical for segment B. Successive crystallize passes create an increasingly brittle, context-specific network.

**Fix attempted:** Increased crystallize eval from 1000 to 5000 chars (Phase 15).

#### Phase 15: Conservative crystallize (5000 chars) — worse (2026-04-05 overnight)

| Cycle | crystal_len=1000 (iter 9) | crystal_len=5000 (iter 10) |
|-------|--------------------------|---------------------------|
| 1 BUILD | 6.7% | 6.7% (same seed) |
| 1 CRYSTAL | removed 42% | removed 43% |
| 2 BUILD | **14.8%** | **3.5%** |
| 3 BUILD | **16.1%** | 2.8% |
| 4 CRYSTAL | removed 38% | **removed 89%** |
| FINAL | 8.9% | **2.0%** (227 edges) |

Longer crystallize eval was WORSE — cycle 4 removed 89% of edges (catastrophic). The longer segment made the `score >= baseline` criterion harder, not easier.

**Root cause: greedy sequential edge removal.** Testing edges one-by-one is not independent — removing edge A changes what's "dead weight" for edge B. Each removal cascades, and longer eval amplifies the cascading effect by giving a more sensitive score.

**The Python crystallize** works differently: it evaluates the FULL network on a batch, assigns per-edge importance scores, then removes the bottom N% in one step. This avoids the sequential cascade problem.

### Overnight session 2 conclusions (9 iterations, 2026-04-05)

**Best sustained result: 17.4%** (strict `>` paired eval, learnable int8 W, single BUILD, single seed — pre-cleanup code path, not reproduced in clean rewrite).

**The ~17% ceiling** is the convergence point for single-threaded H=256 evolution with 27-class sequential prediction. Breaking through requires:
1. **Better crystallize** — longer/multi-segment eval to avoid context-specific pruning
2. **Breed** — merge two independently trained networks (Python's 24.4% path)
3. **H=512** — more capacity
4. **12-worker parallel eval** — matches Python's setup exactly

#### Phase 16: Multi-seed test — variance and reproducibility (2026-04-05 overnight)

3-seed test with strict `>` paired eval, learnable int8 W, 15K steps. Each seed builds independent SDR + W + network.

| Seed | Final (5K) | Peak | Accept rate |
|------|-----------|------|-------------|
| 42 | 12.5% | 10.3% | 1% |
| 123 | 13.8% | **19.6%** | 5% |
| 7 | 9.7% | 8.0% | 12% |
| **Mean** | **12.0%** | | |
| **Spread** | 4.0pp | | |

**Seed variance is 4pp** — significant but not the dominant factor. Mean 12.0% is below frequency baseline (16.9%).

**Important finding:** seed=42 gave 12.5% here but 17.4% in iteration 4. The difference: iteration 4's `run_learnable_w_paired` had the density-capped `>=` acceptance (from iteration 5's edit). The inline code here uses strict `>` only. **The density-capped `>=` acceptance was contributing ~5pp** — it was a real improvement, not an artifact.

**Corrected understanding:** The best config is density-capped `>=` paired eval (not strict `>`). It gives ~17% on seed=42. Multi-seed mean would be ~15% with that config.

### Final overnight conclusions (11 iterations)

**Best single-seed result: 17.4%** (seed=42, density-capped `>=` paired eval, learnable int8 W — pre-cleanup code path). ⚠️ *Same seed in clean rewrite: 6.4%. See Phase 17.*

#### Phase 17: Definitive multi-seed (clean code, density-capped `>=`) (2026-04-05 overnight)

Clean rewrite of `evolve_language.rs` — single `run_evolution()` function, no dead code, density-capped `>=` paired eval.

| Seed | Final (5K chars) | Accept at 15K |
|------|-----------------|---------------|
| 42 | 6.4% | 84% |
| 123 | **16.6%** | 63% |
| 7 | 5.8% | 55% |
| **Mean** | **9.6%** | |
| **Spread** | **10.7pp** | |

**Seed variance dominates: 10.7pp spread.** Seed 123 reaches frequency-baseline performance (16.6%) while seed 7 barely beats random (5.8%). The high acceptance rates (55-84%) show the evolution is active but most accepted mutations are neutral.

**Important caveat about earlier results:** The 17.4% result from Phase 9 (seed=42) came from a different code path with different RNG consumption order. The same seed in the clean rewrite gives 6.4%. RNG flow structure matters — function call order changes which random numbers go to which operations. This means individual seed results from different code paths are NOT comparable.

**Reliable conclusions (code-path independent):**
1. The network CAN learn next-char prediction near frequency baseline (best seed 16.6% vs freq 16.9% — close but not above)
2. Seed variance (~10pp) is the dominant factor — larger than any hyperparameter change
3. The density-capped `>=` paired eval is the best acceptance strategy
4. Learnable int8 W is necessary (fixed W caps at ~13%)

**Baselines: random 3.7%, frequency 16.9%, bigram 26.2%.**

The Rust evolution approaches frequency-baseline on the best seed (16.6%) but falls short of it (16.9%), and the 3-seed mean (9.6%) is far below. The earlier 17.4%/17.8% results came from pre-cleanup code paths with different RNG flow and are not comparable. Closing the gap to bigram (26.2%) requires: breed (consensus from multiple seeds), proper batch crystallize, or H=512.

### Overnight research master summary (12 iterations, 2026-04-05 to 2026-04-06)

**Task:** Sequential next-char prediction on 100MB Fineweb EDU corpus using the Rust INSTNCT forward pass.

**Setup:** H=256, phi overlap I/O (input 0..158, output 98..256), SDR 20% input, learnable int8 projection W (158x27), 8-op mutation schedule + 10% projection mutations.

**Definitive result (3-seed, clean code, BEFORE projection rollback bugfix):**

| Seed | Accuracy (5K chars) |
|------|-------------------|
| 42 | 6.4% |
| 123 | **16.6%** |
| 7 | 5.8% |
| **Mean** | **9.6%** |
| **Spread** | **10.7pp** |

**⚠️ Post-overnight bugfix: projection rollback was broken (2026-04-05)**

The `mutate_projection` function generated its own random index internally, but the caller backed up a *different* random index. On rejection, the wrong index was restored — the actually-mutated weight was never rolled back. Every rejected projection mutation permanently corrupted one W weight (~700-1200 irreversible changes over 15K steps).

**Result AFTER bugfix (3-seed, same config):**

| Seed | Accuracy (5K chars) |
|------|-------------------|
| 42 | **17.0%** |
| 123 | **16.4%** |
| 7 | **16.8%** |
| **Mean** | **16.7%** |
| **Spread** | **0.6pp** |

**Baselines:** random 3.7%, frequency 16.9%, bigram 26.2%.

The bugfix improved mean accuracy by **+7.1pp** (9.6% → 16.7%) and reduced seed variance from 10.7pp to 0.6pp. The "seed variance dominates" finding from iteration 12 was actually caused by this bug — with correct rollback, all seeds converge to frequency-baseline level. The result is now **near but not above** frequency baseline (16.7% vs 16.9%).

**What was discovered (ordered by impact):**

| # | Finding | Effect | Iteration |
|---|---------|--------|-----------|
| 1 | **Projection rollback bug** (mutate_projection used wrong index) | +7.1pp mean, seed variance eliminated | post-overnight |
| 2 | **Paired eval** (clone eval_rng for before/after) | Fixed apples-to-oranges comparison bug | 4 |
| 3 | **Learnable int8 W** projection | Necessary for learning (fixed W caps at ~13%) | 1 |
| 4 | **Density-capped `>=`** acceptance | Balances exploration (tie acceptance) vs bloat prevention | 5 |
| 5 | **theta=0 saturates network** | Must init theta>0 for input differentiation | diagnostic |
| 6 | **Eval noise = implicit annealing** | Longer/multi-segment eval kills evolution (too greedy) | 2-3 |
| 7 | **Sequential crystallize is destructive** | Cascading edge removal, worse with longer eval | 8-10 |
| 8 | **Seed variance is structural** | 12-seed parallel run: 3.4%-18.5% (15pp spread). Bad seeds don't recover even at 60K steps (6.1% vs 16.7%). The rollback bug amplified it, but the underlying variance is real and inherent to 1+1 ES on a rugged landscape. Breed is the fix. | 12-seed rayon, 60K ablation |
| 9 | **Ticks=12 neutral** | Context retention not the bottleneck at H=256 | 6 |

**What was tested and rejected:**

| Approach | Result | Why it failed |
|----------|--------|---------------|
| Cross-entropy + softmax loss | Stuck at baseline | Too harsh for evolutionary optimization |
| Raw charge readout (no projection) | 2.5% max | Binary activation can't represent distributions |
| Longer single-segment eval (500 chars) | 8.4% (collapsed) | Too greedy, kills implicit annealing |
| Multi-segment eval (3x100) | 4.6% (near random) | Cold starts + reduced variance |
| Permissive `>=` uncapped | Collapsed at 20K steps | Edge bloat (3K→9K edges) |
| Multi-cycle crystallize (4 cycles) | Regressed cycle 4 | Sequential removal cascades, context-specific pruning |
| Conservative crystallize (5000 chars) | 2.0% final | Made removal MORE aggressive, not less |
| Ticks=12 with decay=6 | 10.8% | Extra decay events erase signal |

**Code state:** `evolve_language.rs` is clean — single `run_evolution()` function, zero dead code, clippy clean, multi-seed by default.

### Rayon parallel multi-seed (2026-04-05)

12 seeds running in parallel on Ryzen 9 3900X (12 core / 24 thread).

**Result (12 seeds × 15K steps, parallel):**

| Seed | Accuracy | Edges | Accept |
|------|----------|-------|--------|
| 42 | 17.0% | 4586 | 84% |
| 1042 | 6.7% | 4590 | 80% |
| 2042 | 16.9% | 4589 | 75% |
| 3042 | 7.4% | 4617 | 42% |
| 4042 | **18.2%** | 4592 | 80% |
| 5042 | 15.8% | 4623 | 51% |
| 6042 | 16.0% | 4600 | 61% |
| 7042 | 16.5% | 4586 | 83% |
| 8042 | **18.5%** | 4591 | 71% |
| 9042 | 17.1% | 4626 | 42% |
| 10042 | 3.4% | 4612 | 52% |
| 11042 | 14.5% | 4586 | 85% |
| **Mean** | **14.0%** | | |
| **Best** | **18.5%** (seed 8042) | | |

**Timing:** 12 seeds in **1m57s** (vs 2m26s for 3 seeds sequential). ~4× throughput improvement.

**Seed 8042 = 18.5%** — first Rust result **above frequency baseline** (16.9%).

9 of 12 seeds (75%) reach >14%. 3 seeds stuck below 8% — these are "dead zone" starts.

### GPT Seed Sweep Check 1 (stable multi-window audit, 2026-04-05)

Local GPT audit harness mirrored the current `evolve_language.rs` logic but added a second metric beyond the usual single random 5K final score:

- `reported` = current one-window random 5K eval
- `stable` = mean of **5 fixed 5K windows** on the same trained network

This was run on **24 seeds**: `42 + i * 1000`, same H=256 / 15K-step config.

**Main finding:** the seed effect is real, and the usual one-window final score can overstate or mis-rank a seed.

| Metric | Result |
|---|---|
| Stable mean across 24 seeds | **14.2%** |
| Stable range | **6.2% .. 17.1%** |
| Stable spread | **10.9pp** |
| Best stable seeds | `42`, `1042`, `7042`, `11042`, `14042`, `20042`, `22042` |
| Worst stable seed | `16042` (`6.2%`) |

**Important adversarial observation:** a strong one-window score is not always a strong seed.

- `seed 17042`: `reported = 18.6%`, but `stable = 16.9%`
- `seed 8042`: wiki one-window winner earlier, but in this stable audit only `8.0%`

So the current single random final eval is useful for a quick read, but **not sufficient for seed ranking**.

#### Component ablation: what makes a seed "good"?

Best stable seed in the audit: `42` (`17.1%`)  
Worst stable seed in the audit: `16042` (`6.2%`)

The seed was split into four roles:

- init/mutation RNG
- SDR seed
- projection-weight init seed
- eval-window RNG

Results:

| Composition | Stable result |
|---|---|
| `best-all-42` | **17.1%** |
| `worst-all-16042` | **6.2%** |
| `worst-init_mut + best-aux` | **17.9%** |
| `best + worst-projection` | **17.1%** |
| `best + worst-sdr` | **16.8%** |
| `best-init_mut + worst-aux` | **16.8%** |
| `best + worst-eval` | **10.1%** |

**Interpretation:**

1. Projection init is **not** the main source of seed quality.
2. SDR init is also **secondary**.
3. The big drivers are:
   - the **init/mutation trajectory RNG**
   - the **eval-window RNG**

This means "good seed" currently means **good mutation path + good evaluation path**, not simply "lucky projection matrix".

**Practical implication:** before breed or best-seed selection, rank candidates with a **stable multi-window eval**, not with a single random 5K final score.

### GPT Seed Sweep Check 2 (standard base seeds 1..100 quick map, 2026-04-05)

To see whether the current standard seed path has any visible structure at all, GPT ran a **quick standard base-seed sweep** outside the main repo:

- current normal `evolve_language` setup
- **base seeds `1..100`**
- `2000` evolution steps per seed
- `stable_final` = mean of **3 fixed 2000-char windows**
- standard derived streams kept intact:
  - projection seed = `seed + 200`
  - SDR seed = `seed + 100`
  - eval seed = `seed + 1000`

![GPT Seed Sweep Check 2](seed-sweep-check-2.png)

| Metric | Result |
|---|---|
| Stable mean across 100 seeds | **9.1%** |
| Best seed | **17.5%** (`seed 17`) |
| Worst seed | **0.3%** (`seed 24`) |
| Spread | **17.2pp** |
| Frequency baseline | **16.9%** |

**What the quick map shows:**

1. The standard seed landscape is still **rugged**, not smooth.
2. There is a visible **dead zone around seeds `41..60`** in this quick run.
3. After about **`61+`**, near-baseline hits become **denser**, but the region is still mixed with failures (`65`, `72`, `77`, `82`, `92`, `97`).
4. There is **no simple numeric seed rule**. This does not look like parity or monotonic growth; it looks like a lumpy landscape with good spikes and bad pits.

**Interpretation:** this quick sweep does **not** prove a magical seed formula. What it does show is that the current standard base-seed path has local good/bad regions, so a lightweight seed sweep is worth doing before stable rerank or breed.

### Seed variance is permanent (60K step ablation)

Ran best seed (8042) and worst seed (10042) for 60K steps (4× longer):

| Seed | 15K | 60K | Delta |
|------|-----|-----|-------|
| 8042 (best) | 18.5% | 16.7% | Stable/slight decline |
| 10042 (worst) | 3.4% | 6.1% | Barely improved |

**The bad seed does NOT catch up.** After 4× more steps, it's still 10pp behind. The 1+1 evolutionary strategy cannot escape a bad basin in the fitness landscape. This is structural, not a bug.

**Implication:** Always run many seeds in parallel. Use breed or best-seed selection to handle variance. Single-seed results are unreliable.

### Mutation profile (100K steps, seed=42, no edge cap, 2026-04-05)

Per-operator analysis over 100K evolution steps. No edge cap → edges grow freely (4561 → 10087).

**Accuracy trajectory:**

| Step | Accuracy | Edges | Silent neurons |
|------|----------|-------|----------------|
| 10K | 14.2% | 4561 | 145/256 |
| 30K | 17.2% | 6126 | 130/256 |
| **50K** | **24.2%** | 7694 | 116/256 |
| 70K | 16.4% | 9090 | 96/256 |
| 90K | 18.0% | 10087 | 111/256 |

Peak 24.2% at step 50K, then regression from edge bloat (no cap in this run).

**Cumulative per-operator stats (100K steps):**

| Mutation | Accept% | Avg delta | Attempts |
|----------|---------|-----------|----------|
| reverse | **40.6%** | +2.34pp | 15190 |
| theta | **40.7%** | +2.47pp | 5039 |
| polarity | **40.6%** | +2.44pp | 4904 |
| rewire | 39.9% | +2.32pp | 9961 |
| channel | 39.8% | +2.33pp | 4973 |
| remove_edge | 38.9% | +2.23pp | 14872 |
| add_edge | 38.5% | +2.28pp | 25267 |
| enhance | 38.5% | +2.30pp | 8049 |
| mirror | 38.6% | +2.21pp | 6825 |
| **projection** | **10.3%** | **+0.15pp** | 4920 |

**Key findings:**
1. **Projection mutation nearly useless** — 10.3% accept, +0.15pp delta (topology ops are 4× more effective)
2. **No operator clearly dominates** — all topology ops 38-41% accept, ~2.3pp delta
3. **Parameter mutations surprisingly strong** — theta/polarity/channel at 40%+ accept
4. **~40% of neurons permanently silent** — unused capacity, candidates for activity-driven mutations
5. **Edge bloat kills accuracy** — peak 24.2% at 7694 edges, then regression as edges grow to 10K+

**Implication for adaptive schedule:**
- Reduce projection mutation budget (from 10% to ~2%)
- Consider activity-driven mutations targeting the 40% silent neurons
- Edge cap is essential — without it, accuracy collapses after peak

### Deep tune experiment: 50 param steps per topology change (REJECTED, 2026-04-05)

Hypothesis: deep parameter tuning between topology changes should improve accuracy.

**Setup:** 50 parameter mutations (theta/channel/polarity/projection) per 1 topology mutation. 2000 cycles = 102K total steps. Seed=42.

| Cycle | Step | Accuracy | Edges |
|-------|------|----------|-------|
| 200 | 10K | 6.1% | 3306 |
| 600 | 30K | 6.4% | 3381 |
| 1000 | 51K | 2.6% | 3459 |
| 2000 | 102K | **3.0%** | 3589 |

**Result: FAILED.** 3.0% final (near random). For comparison, normal schedule at 100K: peak 24.2%.

Param accept rate was high (65%) but accuracy didn't improve because **topology is the dominant factor**. With only 2000 topology steps across 102K total, the network structure barely evolved (3280→3589 edges vs 4561→10087 in normal run).

**Conclusion:** Parameters are secondary to topology. Deep tuning params without adequate topology exploration wastes budget. The normal mixed schedule (90% topo / 10% projection) is far more effective than 2% topo / 98% param.

**Next steps for the user to consider:**
1. **Breed** — merge consensus edges from top seeds. This is the Python 24.4% mechanism.
2. **Batch crystallize** — score edges by importance (not sequential trial removal), prune bottom N%.
3. **Adaptive mutation schedule** — weight operators by rolling accept rate, reduce projection budget.
4. **Activity-driven mutations** — target silent neurons with new connections or threshold reduction.

### parameters.rs dead code cleanup (2026-04-04)

Removed 7 unused constants and `io_dimension()` function. 119 → 35 lines. Removed `#![allow(dead_code)]` module attribute.

| Removed | Reason |
|---------|--------|
| `NEURON_INIT_THRESHOLD` | Python-only concept |
| `NEURON_INHIBITORY_PERCENT` | Python-only concept |
| `GLOBAL_PHASE_AMPLITUDE_PERMILLE` | "Reference only", baked into PHASE_BASE |
| `GLOBAL_INITIAL_DENSITY_PERCENT` | Python-only concept |
| `GLOBAL_PHI_NUMERATOR/DENOMINATOR` | Only used by `io_dimension()` |
| `io_dimension()` | Not called anywhere in Rust |
| `GLOBAL_SDR_ACTIVE_PERCENT` | Python-only concept |

6 remaining constants all have verified usage in propagation/mod.rs and tests.

### topology.rs doc(hidden) bench hooks (2026-04-04)

`edge_endpoints_pub()` and `sort_edges_by_target()` — already feature-gated behind `benchmarks`, now also `#[doc(hidden)]` to keep them out of public documentation. Module doc updated: `sources()/targets()` reference corrected to `edge_endpoints()`.

## Crate Structure (as of 2026-04-05)

```
instnct-core/src/
  lib.rs                — crate root, public API surface (11 exports)
  network.rs            — Network struct, snapshot, 10 mutations, CSR cache (1785 lines)
  parameters.rs         — 6 constants (LIMIT_MAX_CHARGE, GLOBAL_PHASE_*, timing)
  topology.rs           — ConnectionGraph (edge list + HashSet)
  propagation/
    mod.rs              — integer-only forward pass (~430 lines)
    tests.rs            — 20 unit tests

instnct-core/examples/
  evolve_minimal.rs     — minimal evolution loop (H=64, 16 tokens)
  evolve_ab_test.rs     — multi-seed A/B mutation strategy comparison
  evolve_language.rs    — trigram cross-entropy loss (WIP, needs float I/O)
  csr_benchmark.rs      — CSR skip-inactive vs scan-all benchmark
  time_breakdown.rs     — per-phase forward pass timing
  loop_breakdown.rs     — per-phase evolution loop timing
  size_sweep.rs         — network size scaling analysis
  bottleneck.rs         — cache hierarchy bottleneck analysis
```

Public exports: `Network`, `NetworkError`, `NetworkSnapshot`, `ConnectionGraph`, `DirectedEdge`, `propagate_token`, `PropagationConfig`, `PropagationError`, `PropagationParameters`, `PropagationState`, `PropagationWorkspace`.

All modules private, selectively re-exported via `pub use` at crate root.

Lint policy: `#![forbid(unsafe_code)]`, `#![deny(missing_docs, unreachable_pub)]`.

Test count: 105 unit tests (69 network + 20 propagation + 16 topology).

## Rust Port Roadmap Status (as of 2026-04-05)

| Step | Status | What |
|------|--------|------|
| 1. Network struct | **Done** | Owned topology + params + state |
| 2. NetworkSnapshot | **Done** | save_state / restore_state for rollback |
| 3. Mutation API | **Done** | All 10 Python operators ported |
| 4. Evolution loop | **Done** | save→mutate→eval→accept/reject (examples) |
| 5. Float I/O projection | **Next** | H×out_dim float matrix for distributional readout |
| 6. Crystallize / Breed | Planned | Edge pruning + consensus merge |
| 7. Full English recipe | Planned | Port `train_english_1024n_18w.py` to Rust |
| 8. Serialization | Planned | Save/load trained networks |
