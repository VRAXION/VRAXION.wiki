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

### Highway Structured Init Sweep (63 configs, 2026-04-05)

**Hypothesis:** Pre-built I→O highways through the phi-overlap zone make the search space more navigable, especially at larger H where random init creates sparser reachability.

**Architecture context:** H=256 has phi_dim=158, input zone 0..158, output zone 98..256, overlap zone 98..158 (60 neurons that serve as both input AND output). A "highway" is a pre-built path from an input-zone neuron through the overlap zone to an output-zone neuron.

**Strategies tested:**

| Strategy | Description |
|----------|-------------|
| **Random** | No highways — pure random edge init (baseline) |
| **Direct-N** | N random edges from input side (0..98) → output side (158..256) — single-hop |
| **OverlapHub-N** | N 2-hop paths: input → random overlap neuron → output |
| **Chain-N** | N 3-hop paths: input → overlap_low (98..128) → overlap_high (128..158) → output |

**Setup:** H={256, 512, 1024}, 3 seeds (42, 123, 7), 15K evolution steps, 5% density fill after highway placement, rayon parallel execution. 63 total configs. Runtime: 37 minutes on 12-core Ryzen 9 3900X.

**Implementation:** `highway_sweep.rs` example — parameterized `Dims` struct derives phi_dim/input_end/output_start/edge_cap from H. `build_network_with_highways()` adds highway edges via `net.graph_mut().add_edge(src, tgt)` before the 5% random density fill. Each config runs full `evolution_step()` loop from the library, with final 5K-char accuracy eval.

#### Results

**H=256 — Structured init helps significantly:**

| Strategy | Mean% | vs random | Per-seed: 42 / 123 / 7 |
|----------|-------|-----------|------------------------|
| random | 11.6% | baseline | 10.6 / 17.6 / 6.5 |
| direct-10 | 10.1% | -1.5pp | 5.8 / 17.2 / 7.3 |
| hub-10 | 14.9% | +3.3pp | 10.6 / 17.6 / 16.6 |
| chain-10 | 13.1% | +1.5pp | 16.1 / 6.6 / 16.6 |
| direct-50 | 14.4% | +2.8pp | 16.1 / 17.7 / 9.3 |
| hub-50 | 16.7% | +5.1pp | 16.7 / 17.7 / 15.7 |
| **chain-50** | **17.5%** | **+5.9pp** | 16.1 / 18.1 / **18.3** |

**chain-50 is the clear winner at H=256.** It fixes bad seeds: seed=7 goes from 6.5% (random) to 18.3% (chain-50). The 3-hop path through both overlap sub-zones (low 98..128 and high 128..158) creates the most reliable I→O reachability.

**Ordering: Chain > Hub > Direct.** Multi-hop paths through the overlap zone beat single-hop direct connections. The overlap zone acts as a shared processing manifold — routing through it is better than bypassing it.

**Count matters at H=256:** 50 highways >> 10 highways. 10 highways are too few to reliably seed all input/output paths.

**H=512 — No difference (16.8% everywhere):**

| Strategy | Mean% |
|----------|-------|
| random | 16.8% |
| direct-50 | 12.5% (**hurts!**) |
| hub-50 | 14.9% (**hurts!**) |
| chain-50 | 16.8% |
| direct-200 | 16.8% |
| hub-200 | 16.8% |
| chain-200 | 16.8% |

At H=512, small highway counts (50) actually **hurt** — they pre-commit topology budget to specific paths before evolution can explore. With 200 highways, results match random. The larger network (16K vs 3.3K edges at 5% density) has enough random connectivity that pre-built highways are redundant.

**H=1024 — Also no difference (~16.8%):**

All strategies converge to ~16.8%, matching H=512. One outlier: hub-200 seed=7 at 7.2% pulls its mean down to 13.7%.

**Key finding: ~17% ceiling persists across all network sizes and init strategies.** H=256 chain-50 reaches 17.5%, H=512 random reaches 16.8%, H=1024 random reaches 16.8%. The bottleneck is NOT the network size or initial topology — it's something else (step budget, eval noise, or the 1+1 ES search efficiency).

**Per-seed analysis confirms seed variance is structural:**

| Seed | Random (H=256) | Chain-50 (H=256) | Random (H=512) | Random (H=1024) |
|------|----------------|-------------------|-----------------|------------------|
| 42 | 10.6% | 16.1% | 16.1% | 16.1% |
| 123 | 17.6% | 18.1% | 17.7% | 17.7% |
| 7 | **6.5%** | **18.3%** | 16.6% | 16.6% |

Seed=7 is the "bad seed" at H=256 random (6.5%) but chain-50 rescues it to 18.3%. At H=512+ all seeds converge — the larger network compensates for bad init.

### Forest Topology Experiment (24 configs, REJECTED, 2026-04-05)

**Hypothesis:** A structured "forest" of trunks (multi-hop I→O paths) with inter-trunk cross-connections creates a more navigable search space than the simple chain-50 strategy. Additionally, protecting trunk edges from evolutionary removal should preserve the structural scaffold.

**Motivation:** The highway sweep showed chain-50 is best at H=256, but all strategies plateau at ~17%. GPT (adversarial reviewer) suggested: instead of random chains, build organized trunks with evenly-spaced input/output anchors and lateral cross-connections through the overlap manifold.

#### Forest Init Algorithm

The forest init creates a structured topology before random density fill:

**Step 1 — Build T trunks:**
For each trunk `t` in 0..T:
1. **Input neuron**: evenly spaced at `t * overlap_start / T` (deterministic, not random)
2. **Hub 1**: random from overlap_low zone (98..128)
3. **Hub 2**: random from overlap_high zone (128..158)
4. **Output neuron**: evenly spaced at `overlap_end + t * pure_out_range / T`
5. Create 3-hop chain: `src → hub1 → hub2 → tgt`

This ensures even coverage of the input and output spaces, while routing through the shared overlap manifold (as GPT recommended: "input trunks → shared manifold → output").

**Step 2 — Add cross-connections:**
For each of C cross-connections:
1. Pick trunk t1, pick trunk t2 ≠ t1 (rejection-free: `(t1 + offset) % trunks`)
2. Pick a random hub node from t1 (index 1 or 2 from the trunk's `[src, hub1, hub2, tgt]`)
3. Pick a random hub node from t2
4. Add edge: `hub_a → hub_b`

Cross-connections link trunks laterally through the overlap zone, creating a manifold where signals can route between different I/O pathways.

**Step 3 — Fill to 5% density with random mutations** (same as other strategies).

#### Trunk Protection Mechanism

**Problem:** The library `evolution_step()` handles mutations internally — we cannot intercept between mutation and acceptance to check if a protected edge was removed.

**Solution: double-snapshot approach.**

```rust
for _ in 0..steps {
    // Pre-step snapshot (only when protection is active)
    let pre_snapshot = if has_protection { Some(net.save_state()) } else { None };
    let proj_backup = if has_protection { Some(projection.clone()) } else { None };

    let outcome = evolution_step(&mut net, &mut projection, ...);

    // Post-step check: did an accepted mutation remove a trunk edge?
    if has_protection && outcome == StepOutcome::Accepted {
        let violated = protected.iter().any(|&(s, t)| !net.graph().has_edge(s, t));
        if violated {
            net.restore_state(pre_snapshot.as_ref().unwrap());
            projection = proj_backup.unwrap();
        }
    }
}
```

**Protected edge tracking:** A `HashSet<(u16, u16)>` stores all trunk and cross-connection edges. For the ForestProtected variant, edges are recorded as they are added during init. For the non-protected Forest variant, the set is empty → zero overhead (conditional `Option::None` path).

**Overhead analysis:** Pre-snapshot is ~75KB/step (graph HashSet + 2 Vecs + 5 param Vecs). At 15K steps that's ~1.1GB allocation churn — negligible compared to the two 100-token propagation passes per step. The `protected.iter().any()` check is O(T×3 + C) ≈ O(200) hash lookups per step.

#### Configuration

| Parameter | Value |
|-----------|-------|
| H | 256 (only size where highways matter) |
| Trunks (T) | 10, 20, 40 |
| Cross-connections (C) | T × 2 (20, 40, 80) |
| Seeds | 42, 123, 7 (identical to highway sweep) |
| Steps | 15,000 |
| Controls | random, chain-50 |
| Total configs | 24 (2 controls × 3 seeds + 3 trunk_counts × 2 variants × 3 seeds) |

Edge budget: T=40 produces 40×3 + 80 = 200 structural edges, plus ~3277 random fill = ~3477 total, well under edge_cap (4587).

Overlap neuron sharing: T=40 trunks need 80 overlap hub slots across 60 overlap neurons → multiple trunks share hub neurons. This is intentional (shared manifold).

#### Results

Runtime: 6 minutes (24 configs on 12-core rayon).

**Per-run detail:**

| Strategy | Seed=42 | Seed=123 | Seed=7 |
|----------|---------|----------|--------|
| random | 10.6% | 17.6% | 6.5% |
| chain-50 | 16.1% | 18.1% | 18.3% |
| forest-10 | 16.0% | 17.7% | 16.6% |
| forestP-10 | 14.9% | 17.6% | 16.0% |
| forest-20 | 10.5% | 17.7% | 16.5% |
| forestP-20 | 11.0% | 17.7% | 15.5% |
| forest-40 | 16.1% | 17.6% | 16.6% |
| forestP-40 | 8.2% | 6.6% | 16.6% |

**Summary (mean across 3 seeds):**

| Strategy | Mean% | vs chain-50 | Verdict |
|----------|-------|-------------|---------|
| random | 11.6% | -5.9pp | baseline |
| **chain-50** | **17.5%** | **baseline** | **STILL BEST** |
| forest-10 | 16.8% | -0.7pp | slightly worse |
| forestP-10 | 16.2% | -1.3pp | worse |
| forest-20 | 14.9% | -2.6pp | worse |
| forestP-20 | 14.7% | -2.8pp | worse |
| forest-40 | 16.8% | -0.7pp | slightly worse |
| **forestP-40** | **10.5%** | **-7.0pp** | **catastrophic** |

#### Analysis

**1. Forest NEVER beats chain-50.** Best forest variants (forest-10, forest-40) reach 16.8% mean — close but 0.7pp below chain-50's 17.5%.

**2. Edge protection hurts — but with methodological caveats.** Every forestP variant is worse than its unprotected counterpart:
- forestP-10 (16.2%) < forest-10 (16.8%): -0.6pp
- forestP-20 (14.7%) < forest-20 (14.9%): -0.2pp
- forestP-40 (10.5%) < forest-40 (16.8%): **-6.3pp**

⚠️ **Two methodological caveats (GPT adversarial review):**

**(a) Protection scope broader than documented.** The ForestProtected variant protects both trunk edges (T×3) AND cross-connection edges (C), not just trunks. At T=40: 120 trunk + 80 cross = 200 protected edges total. The catastrophic forestP-40 result may be partly explained by over-constraining cross-connections, not just the trunk backbone. A fair "protect the backbone only" test would exclude cross-connections from the protected set.

**(b) Post-hoc rollback is harsher than true mutation-level protection.** The implementation snapshots the full state before `evolution_step()`, runs the step normally, then checks if protected edges survived. Violations consume a full mutation+eval step and advance the RNG before rollback. A true mutation-level skip (where `remove_edge`/`rewire` cannot target protected edges) would preserve step budget and RNG flow. The current approach penalizes forestP more than a true protection mechanism would.

**Net assessment:** The direction (protection hurts) is likely real, but the magnitude may be overstated. The forestP-40 catastrophe (10.5%) is partly from over-constraining (200 edges frozen) and partly from the rollback penalty. A cleaner test would be needed to quantify the true cost of backbone-only protection.

**3. Evenly-spaced trunks underperform random chains.** The chain-50 strategy picks random source/hub/target neurons. The forest strategy uses evenly-spaced input/output with random hubs. The random selection in chain-50 provides better diversity — it "covers" more of the input/output space by chance than deterministic spacing.

**4. Cross-connections don't compensate for rigid trunks.** The cross-connections (T×2) add lateral paths between trunks, but don't overcome the rigidity of the evenly-spaced anchors.

**5. forestP-40 is catastrophic (10.5%)** — worse than random (11.6%). With 200 protected edges (trunk + cross-connections) and only ~3277 free edges, 5.7% of the topology is frozen. Two of three seeds (42: 8.2%, 123: 6.6%) produce dead networks. Note: this includes both trunk and cross-connection protection (see caveat 2a above), so it tests a stronger constraint than pure backbone protection.

#### Why Chain-50 Wins Over Forest

Chain-50 has two advantages over the forest approach:

1. **Random endpoint selection provides diversity.** Chain-50 picks 50 random input neurons, 50 random overlap hubs (low/high), 50 random output neurons. Forest picks T evenly-spaced endpoints. The random selection accidentally creates better coverage because it can place multiple paths through the same productive sub-regions.

2. **No rigidity.** All chain-50 edges are mutable by evolution. If a chain happens to be unproductive, the evolution can remove or rewire it. Forest with protection prevents this.

#### Conclusion: Forest Topology REJECTED

The structured forest init (evenly-spaced trunks + cross-connections ± protection) does NOT improve on chain-50. The ~17% accuracy ceiling is NOT caused by the init strategy — it persists across all sizes (256/512/1024) and all init strategies (random, direct, hub, chain, forest).

**What the forest experiment confirms:**
- Random chains are better than organized trunks (diversity > structure) — methodologically clean, no caveats
- Protecting structural edges likely hurts evolution, but the current implementation has methodological issues (see caveats 2a/2b above) — the direction is real but magnitude uncertain
- The ~17% ceiling is a property of the 1+1 ES search at 15K steps, not the network architecture

**What would break the ceiling (based on all evidence):**
1. **More steps** — mutation profile showed peak 24.2% at 50K steps (no cap)
2. **Breed** — merge top seeds to combine independently-found good structures
3. **Batch crystallize** — prune dead edges by importance scoring (not sequential removal)
4. **Larger eval budget** — Python uses 12 parallel workers with longer eval windows

#### Key Insight: The Role of Structured Init — Floor Raising, Not Ceiling Raising

The combined highway + forest experiments (87 configs total) yield one clear principle:

**The purpose of structured init is to raise the floor, not the ceiling.**

| Init strategy | Worst seed | Best seed | Spread | Role |
|---------------|-----------|-----------|--------|------|
| Random (H=256) | **6.5%** | 17.6% | 11.1pp | Lottery — can be great or dead |
| Chain-50 (H=256) | **16.1%** | 18.3% | 2.2pp | **Guaranteed minimum**, no dead seeds |
| Forest-40 (H=256) | 16.1% | 17.6% | 1.5pp | Similar floor but lower ceiling |
| Random (H=512) | 16.1% | 17.7% | 1.6pp | Larger network compensates naturally |

**What this means:**

1. **Random init is a lottery.** Some seeds find good I→O paths by chance (seed=123: 17.6%), others don't (seed=7: 6.5%). The "dead seed" problem is a reachability problem — the random graph lacks any path from input zone through the overlap manifold to the output zone.

2. **Chain-50 eliminates dead seeds.** By pre-building 50 random 3-hop paths (input → overlap_low → overlap_high → output), it guarantees every network has baseline I→O reachability. The worst seed jumps from 6.5% to 16.1%.

3. **More structure doesn't help.** Forest's organized trunks (evenly-spaced, cross-connected, optionally protected) never beat chain-50's random chains. The evolution needs freedom to find its own structure — pre-imposed organization constrains the search space.

4. **Larger networks solve the same problem differently.** At H=512+, random init achieves the same floor as chain-50 at H=256 (worst seed ~16.1%). The denser random graph (16K edges at 5% density vs 3.3K) has enough incidental I→O paths that structured init is redundant.

**The design principle:** Give the network a **reliable starting floor** (random chains through the overlap zone), then let evolution do the rest. The init's job is to ensure reachability, not to encode intelligence. This is consistent with the Navigable Infinity principle — provide a navigable search space, not a pre-determined solution.

**Practical recommendation for INSTNCT:**
- H=256: always use chain-50 init (eliminates dead seeds, +5.9pp mean over random)
- H=512+: random init is sufficient (network size provides natural reachability)
- Never protect init edges (evolution must be free to reshape all structure)
- Never use organized/evenly-spaced anchors (random diversity > deliberate organization)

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

### Cooperative Evolution — V3 Specialized Workers (2026-04-06)

**Hypothesis:** Multiple parallel workers evaluating mutations on a shared network (jackpot mechanism) should be faster than single-threaded evolution.

**V1 (best-of-N):** All workers can do any mutation. **FAILED** — edge bloat. With N=7 proposals per round, P(any delta≥0) ≈ 1-0.5^7 = 99.2%. Edges grew monotonically → collapse.

**V3 (specialized workers):** Each worker handles one mutation type:
- Worker 0: add_edge
- Worker 1: remove_edge
- Worker 2: rewire
- Worker 3: reverse
- Worker 4: mirror
- Worker 5: theta/channel/polarity (random sub-choice)
- Worker 6: projection

**Result:** Natural edge balance (add competes against remove). **15.8%** accuracy, **7.4× speedup** over single-threaded.

**Finding:** Projection worker won 28.5% of rounds — tiny projection deltas beat noisy topology deltas. Projection and topology shouldn't compete in the same pool.

### Voting Output — W Matrix is Essential (REJECTED, 2026-04-06)

**Hypothesis:** Output neuron group voting without the W matrix might work.

**Result:** 5-7% accuracy without W matrix vs 17% with W. The W matrix separates computation from readout — binary activation patterns cannot represent distributions directly.

### Overlap Sweep — Phi Overlap Confirmed Optimal (2026-04-06)

Swept output_start from 0 (full overlap) to 200 (no overlap) at H=256.

| Output start | Overlap | Mean% |
|-------------|---------|-------|
| 0 (full) | 158 neurons | 9.7% |
| 50 | 108 neurons | 16.1% |
| **98 (phi)** | **60 neurons** | **17.5%** |
| 150 | 8 neurons | 16.3% |
| 200 (none) | 0 neurons | 14.2% |

**Phi overlap (60 neurons) is optimal.** Full overlap collapses (I/O neurons interfere), zero overlap loses the shared computation manifold.

### Zone Diagnostic — Overlap Neurons Are Relays (2026-04-06)

Post-training zone analysis showed overlap neurons are **relays**: 85% active (highest of any zone), lowest mean charge. They pass signals rather than accumulate information. This is consistent with their dual I/O role.

### Locality Sweep — Random Topology Best (REJECTED, 2026-04-06)

Tested distance-biased edge creation with σ parameter (uniform offset in [-σ,σ] for target selection).

| σ | Mean% |
|---|-------|
| Random (baseline) | **17.5%** |
| σ=128 | 16.3% |
| σ=64 | 14.2% |
| σ=32 | 10.8% |

**Locality hurts progressively.** At H=256 the entire network fits in cache, so locality provides no speed benefit while constraining topology evolution.

### Topology Sweep — Structured Constraints (2026-04-06)

Tested 4 structured topologies vs random at H=256, 15K steps, 3 seeds.

**Topology definitions:**
- **Grid:** 2D torus neighbors (Manhattan distance ≤ 1 on √H × √H grid)
- **Ring:** circular buffer ±15 positions
- **Tree:** connections allowed within or between adjacent log2 levels
- **Butterfly ≤2bit:** neurons connected only if index XOR has ≤2 bits set

| Topology | Mean% | Edges | Search space |
|----------|-------|-------|-------------|
| **random** | **16.6%** | 4608 | 99.6% |
| butterfly | **16.4%** | 4583 | 14.1% |
| ring | 13.2% | 3268 | 5.9% |
| tree | 11.1% | 4604 | 52.7% |
| grid | 9.4% | 3375 | 6.2% |

**Butterfly nearly matches random** while using only 14.1% of the search space. All other structured topologies significantly hurt accuracy.

### Butterfly Bit-Distance Knee (2026-04-06)

Swept bit-distance limit (1-8) to find where accuracy starts dropping.

| Limit | Allowed edges | Mean% |
|-------|-------------|-------|
| ≤1bit | 3.1% | 10.0% |
| **≤2bit** | **14.1%** | **16.8%** |
| ≤3bit | 35.9% | 14.4% |
| ≤4bit | 63.3% | 16.7% |
| ≤5bit | 85.2% | 13.1% |
| ≤6bit | 96.1% | 13.1% |
| random | 99.6% | 17.5% |

**≤2bit is the sweet spot** — near-random accuracy with only 14.1% of the search space. The variance at ≤3-6bit is high (seed-dependent), suggesting the constraint interacts badly with specific RNG paths.

### Butterfly Scaling — Speed Benefit Disappears at H=1024 (2026-04-06)

Tested butterfly ≤2bit vs random at H=256, 512, 1024, measuring accuracy AND propagation speed.

| H | Topology | Mean% | Edges | Prop (ns) |
|---|----------|-------|-------|-----------|
| 256 | random | **17.5%** | 4628 | 32μs |
| 256 | butterfly | 16.8% | 4582 | 34μs |
| 512 | random | 16.8% | 16495 | 100μs |
| 512 | butterfly | 16.8% | **13984** (-15%) | **88μs** (-12%) |
| 1024 | random | 16.8% | 55818 | 273μs |
| 1024 | butterfly | 16.8% | 51636 (-7.5%) | 275μs (+0.6%) |

**H=512 sweet spot:** butterfly has 15% fewer edges and 12% faster propagation with identical accuracy.

**H=1024: butterfly advantage VANISHES.** Edge reduction shrinks to 7.5%, speed benefit is zero (even marginally slower). The ≤2bit XOR constraint becomes less selective as H grows (10-bit address space, 2 bits = larger proportion).

**Decision: butterfly is an H=512-specific optimization, NOT worth baking into the library as a general constraint.**

### Adaptive Butterfly — Bit Limit Scales with H (2026-04-06)

**User insight:** At H=256, ≤2bit gives 14.1% search space — the sweet spot. But at H=1024, ≤2bit gives only 5.4% (too restrictive). The bit limit should scale with address space width.

**Adaptive rule:** Find the smallest `max_bits` where the search space ≥ 14% (matching H=256's sweet spot).

| H | Addr bits | Adaptive limit | Search space |
|---|-----------|---------------|-------------|
| 256 | 8 bit | ≤2bit | 14.1% |
| 512 | 9 bit | ≤3bit | 25.2% |
| 1024 | 10 bit | ≤3bit | 17.1% |
| 2048 | 11 bit | ≤4bit | 27.4% |

**Full results (36 configs: 4 sizes × {random, fixed-2bit, adaptive} × 3 seeds, 15K steps):**

| H | Topology | Bits | Space% | Mean% | Edges | Prop (μs) | Speed vs random |
|---|----------|------|--------|-------|-------|-----------|-----------------|
| 256 | random | — | 100% | 17.5% | 4628 | 88 | baseline |
| 256 | fixed-2 | 2 | 14% | 13.5% | 4585 | 42 | -52% (seed variance) |
| 256 | adaptive | 2 | 14% | 13.5% | 4585 | 64 | -27% |
| 512 | random | — | 100% | 16.8% | 16495 | 156 | baseline |
| 512 | fixed-2 | 2 | 9% | 16.8% | 14047 | 112 | **-28%** |
| 512 | adaptive | 3 | 25% | 16.8% | 15786 | 115 | **-26%** |
| 1024 | random | — | 100% | 16.8% | 55818 | 482 | baseline |
| 1024 | fixed-2 | 2 | 5% | 16.8% | 51705 | 302 | -37% |
| **1024** | **adaptive** | **3** | **17%** | **16.8%** | **54642** | **251** | **-48%** |
| 2048 | random | — | 100% | 16.8% | 213175 | 1495 | baseline |
| **2048** | **fixed-2** | **2** | **3%** | **16.8%** | **133799** | **858** | **-43%** |
| 2048 | adaptive | 4 | 27% | 14.9% | 212462 | 1275 | -15% |

**Key findings:**

1. **H=1024: adaptive ≤3bit is the clear winner** — 48% faster propagation than random with identical accuracy (16.8%). The matched search space (17.1%) gives the best balance between topology constraint and edge diversity.

2. **H=2048: fixed ≤2bit wins instead** — 43% faster with 37% fewer edges (133K vs 213K). At this scale, raw edge reduction matters more than balanced search space. The adaptive ≤4bit gives only 15% speedup because edge count is similar to random (212K vs 213K).

3. **H=256: random is best** — butterfly constraints introduce seed sensitivity (seed=7 collapses to 6.7%), pulling the mean to 13.5%.

4. **H=512: fixed and adaptive are similar** — both ~27% faster, accuracy identical.

**The optimal topology strategy depends on H:**

| H | Best topology | Why |
|---|--------------|-----|
| ≤256 | Random | Constraints hurt accuracy via seed variance |
| 512 | Fixed ≤2bit | Simple, 28% faster, same accuracy |
| 1024 | **Adaptive ≤3bit** | **48% faster, matched search space** |
| ≥2048 | Fixed ≤2bit | Edge reduction dominates over search space balance |

**Decision:** Worth implementing as a library option with a size-dependent default.

### Projection Dimension Sweep — Dim is NOT the Bottleneck (2026-04-06)

**Hypothesis:** The 158→27 output projection may limit accuracy. Wider readout (all 256 neurons) could provide more information.

**Setup:** 4 projection variants × 3 seeds × 30K steps.

| Variant | Dim | Charge range | Mean% | Best% | Peak% |
|---------|-----|-------------|-------|-------|-------|
| **output-158** | 158 | charge[98..256] | **16.8%** | 17.6% | 17.8% |
| full-256 | 256 | charge[0..256] | **10.0%** | 17.0% | 19.0% |
| hidden-98 | 98 | charge[158..256] | 16.6% | 18.0% | 19.1% |
| overlap-60 | 60 | charge[98..158] | 16.7% | 17.6% | 19.1% |

**Findings:**
1. **Projection dimension doesn't matter:** 60, 98, 158 all give ~16.7% mean. The overlap-60 is as good as output-158 — those 60 neurons contain virtually all useful information.
2. **Full-256 is HARMFUL (10.0% mean):** Including input zone charge gives the projection a shortcut — it learns to recognize the input letter directly from SDR patterns instead of learning context-dependent transformations.
3. **The ~17% ceiling is NOT from projection dimensionality.** It's fundamental to the 1+1 ES exploration capacity.

**Decision:** Keep output-158 (standard). No benefit from wider readout.

### Ensemble Diagnostic — Oracle Proves 30.8% Is Reachable (2026-04-06)

**The most important finding of the overnight session.**

6 independently trained networks (15K steps each), evaluated on 10K chars:

| Metric | Accuracy | vs Best single |
|--------|----------|---------------|
| Mean single | 13.7% | |
| Best single | 17.0% | baseline |
| Ensemble (majority vote) | 16.9% | -0.0pp |
| **ORACLE (any correct)** | **30.8%** | **+13.8pp** |
| Pairwise agreement | 39.8% | |

**What the oracle means:** If we could pick the RIGHT network for each text position, we'd get 30.8% — above bigram baseline (26.2%). The 6 networks collectively "know" far more than any individual, because they make **uncorrelated errors** on different positions.

**Why majority vote fails:** With 27 output classes and ~17% individual accuracy, the correct class rarely gets a plurality of votes. The networks predict different wrong classes, and the rare correct predictions are spread across different networks at different positions.

**Why this matters:** The ~17% ceiling is NOT a fundamental information limit — it's a **combination problem**. There's 13.8pp of untapped accuracy sitting in the ensemble. To extract it:

1. **Score-weighted ensemble** — sum raw projection scores (not argmax votes), take global argmax
2. **Confidence-gated oracle** — each network signals confidence; pick the most confident prediction
3. **Distillation** — use oracle-correct positions as training signal for a new network
4. **Stacking** — 6-network output as features for a learned meta-classifier (needs gradients)

The breed experiments failed because they tried to merge TOPOLOGIES. But the information is in the PREDICTIONS, not the topology. The networks found different solutions to the same problem — like 6 people who each know different facts about a topic.

### Ensemble Corrected: Top-4 Oracle = 17.2% — Predictions Are Correlated (2026-04-06)

**Critical correction** to the oracle finding above. Extended ensemble test with top-4 analysis:

| Method | Accuracy |
|--------|----------|
| Best single | 17.0% |
| All-6 majority vote | 16.9% |
| Top-4 majority vote | 16.9% |
| Top-4 weighted vote | 16.9% |
| Oracle (any of 6) | 30.8% |
| **Oracle (top 4 only)** | **17.2%** |

**The 30.8% oracle was a statistical artifact.** The bad seeds (42: 8.4%, 123: 6.5%) were randomly correct at positions where all good seeds were wrong, inflating the 6-network oracle. When restricted to the 4 good networks (all ~17%), the oracle drops to 17.2% — barely above the best single.

**What this means:** The good networks make **IDENTICAL predictions**. Despite having completely different topologies (4% Jaccard), they converge to the SAME input→output mapping. There is no complementary information to extract.

**Independence check:** If the 4 networks were independent at 17%: oracle = 1 - 0.83^4 = 52.5%. Actual oracle = 17.2%. This confirms near-perfect prediction correlation — the networks are functionally clones despite topological diversity.

**Definitive conclusion:** The ~17% ceiling is not a search problem (breed, ensemble) but a **representation limit**. The 1+1 ES at H=256 with 100-char paired eval converges to a single functional attractor — a frequency-like predictor that captures unigram/partial-bigram statistics but cannot represent higher-order context.

### SDR Active Rate Sweep — Not the Bottleneck (2026-04-06)

**Hypothesis:** 20% SDR overwhelms residual charge, preventing context memory.

| SDR% | Mean% | Best% | Peak% |
|------|-------|-------|-------|
| 5% | 13.3% | 16.4% | 19.1% |
| 10% | 16.7% | 17.6% | 19.1% |
| 15% | 14.4% | 17.6% | 19.1% |
| **20%** | **16.8%** | **17.6%** | **19.1%** |
| 30% | 16.6% | 17.5% | 19.1% |

**REJECTED.** Peak identical (19.1%) at all SDR rates. SDR active rate does not affect the accuracy ceiling. The 20% default is already optimal for mean stability.

### Overnight 2026-04-06 — Comprehensive Hyperparameter Exhaustion

**11 experiments tested. ALL reach the same ~17% ceiling:**

| # | Variable | Range tested | Effect on ceiling | Status |
|---|----------|-------------|-------------------|--------|
| 1 | Edge cap | 7-15% | None (peak 19.1% at all) | REJECTED |
| 2 | Chain-50 init | on/off | None at 30K+ steps | IRRELEVANT |
| 3 | Polarity mutation | on/off | Harmful (-10pp) | REJECTED |
| 4 | Topology constraint | grid/ring/tree/butterfly/random | None on accuracy | Speed-only |
| 5 | Adaptive butterfly bits | ≤2/≤3/≤4 by H | None on accuracy | **Speed: -48% at H=1024** |
| 6 | Breed v1 (AND) | consensus intersection | -1.6pp, 4% Jaccard | FAILED |
| 7 | Breed v2 (OR+crystal) | union + iterative prune | -1.9pp | FAILED |
| 8 | Simulated annealing | T0=0.01-0.10 | None (eval noise = SA already) | REJECTED |
| 9 | Ratchet (BUILD+crystal) | 4 cycles × 10K | +0.7pp, 10.8× edge efficient | WORKS but no breakthrough |
| 10 | Projection dimension | 60/98/158/256 | None | REJECTED |
| 11 | SDR active rate | 5-30% | None | REJECTED |

**The ~17% ceiling is a FUNCTIONAL CONVERGENCE POINT**, not a hyperparameter issue. All good seeds (4 of 6) produce networks with near-identical predictions (Top-4 oracle = 17.2% vs best single = 17.0%). The 1+1 ES discovers the same unigram/partial-bigram predictor regardless of all tested hyperparameters.

**What DID work (non-accuracy benefits):**
- **Adaptive butterfly ≤3bit at H=1024: 48% faster propagation** (user insight)
- **Ratchet: 10.8× edge efficiency** (401 edges at 16.1% vs 4600 at 17%)
- **Iterative crystallize: correct pruning** (50-67% removal per cycle, no cascade bug)

**The remaining gap to Python (24.4%) likely requires:**
1. **12-worker parallel jackpot** in the BUILD phase (current: 7 workers)
2. **Python forward pass numerical differences** (float vs int intermediate values?)
3. **Fundamentally different exploration** — not just more/faster 1+1 ES, but qualitatively different mutation operators or multi-objective optimization The `InitConfig` could expose a `topology_constraint: Option<u32>` field with `None` (random), or `Some(max_bits)`. Recommended defaults: `None` for H≤256, `Some(2)` for H=512, `Some(3)` for H=1024, `Some(2)` for H≥2048.

### Batch Crystallize (BUILD→CRYSTALLIZE Ratchet, 2026-04-06)

Implemented proper batch edge importance scoring to fix the sequential cascade problem from Phase 13-15:

**Algorithm:** For each edge independently (rayon parallel): clone network, remove edge, eval on SAME text segment as baseline. Batch-remove all edges where delta ≥ 0 (removal doesn't hurt). Safety net: rollback if batch removal drops accuracy by >1pp.

**Result (4 cycles × 10K build rounds, H=256, seed=42):**
Batch crystallize removes edges without cascading — the safety net rarely triggers. Combined with v3 specialized workers for the BUILD phase.

**Key difference from Phase 13-15:** Each edge is scored INDEPENDENTLY against the same baseline. No sequential removal cascade. Rayon parallelism makes the per-edge scoring fast (~15-30 sec/crystallize on 12 cores).

### Edge Cap Sweep — Cap is NOT the Bottleneck (2026-04-06)

**Hypothesis:** The 7% edge density cap (4587 edges at H=256) artificially limits the network. The mutation_profile peaked at 24.2% with 7694 edges (11.7% density). Raising the cap should break the ~17% ceiling.

**Setup:** cap_pct = {7, 10, 12, 15} × 3 seeds × 50K steps, using library `evolution_step()` with chain-50 init.

| Cap | Mean% | Best% | Worst% | Peak% | Edges | Accept |
|-----|-------|-------|--------|-------|-------|--------|
| **7%** | **17.1%** | 17.6% | 16.1% | **19.1%** | 4693 | 17% |
| 10% | 16.5% | 17.6% | 15.6% | 19.1% | 6550 | 83% |
| 12% | 13.3% | 16.4% | **7.5% (COLLAPSE)** | 19.1% | 7862 | 87% |
| 15% | 16.7% | 17.6% | 16.1% | 19.1% | 9828 | 92% |

**Hypothesis DISPROVED.** Peak accuracy is identical (19.1%) at ALL cap values — seed=42 peaks at step 30K regardless of cap. Higher caps don't improve accuracy, they just add dead-weight edges.

**Key findings:**
1. **7% cap is already optimal** — highest mean (17.1%), no collapse risk, cleanest edge control
2. **12% cap causes collapse** — seed=7 degraded from 17.8% to 7.5% after neutral mutation accumulation
3. **Higher cap = higher acceptance** (17%→92%) but acceptance is mostly neutral mutations that add structural noise
4. **The ~17-19% ceiling is NOT caused by edge density** — something else limits the network

**Remaining gap analysis:** The mutation_profile peaked at 24.2% with the SAME 7% cap. The two code-level differences from the library `evolution_step()`:
1. **No chain-50 init** — mutation_profile builds network from pure random, no pre-committed highways
2. **Has polarity mutation** (5% schedule, 40.6% accept rate) — evolution_step has 0% polarity, 10% projection instead

Testing these differences in a 2×2 ablation study (chain_polarity_ablation.rs).

### Chain + Polarity Ablation (2026-04-06)

2×2 factorial: {chain-50, no chain} × {polarity, no polarity}, 3 seeds, 50K steps.

| Variant | Mean% | Best% | Peak% | Edges |
|---------|-------|-------|-------|-------|
| **chain (current library)** | **17.1%** | 17.6% | 17.8% | 4693 |
| nochain | 16.4% | 17.6% | **18.0%** | 4650 |
| chain+polarity | 7.2% | 11.7% | 17.0% | **7681** |
| nochain+polarity | 8.1% | 13.6% | 16.4% | **7600** |

**Polarity mutation is CATASTROPHIC.** Mean accuracy drops from 16-17% to 7-8%, edges bloat to 7600+ (vs 4650). Every polarity variant collapsed between step 30K-50K. The mutation_profile's 24.2% was an unreproducible RNG path artifact, not caused by polarity mutation.

**Why polarity hurts:** Polarity flip (+1→-1 or vice versa) is a VERY STRONG mutation — it changes a neuron's fundamental role. On noisy 100-char eval, these flips appear neutral and get accepted. Over 50K steps, hundreds of accepted polarity flips accumulate structural drift that destroys the network. Same mechanism as Phase 8 collapse (permissive `>=` acceptance + neutral mutation accumulation).

**Chain-50 vs no chain: effectively identical.** Mean differs by 0.7pp (chain slightly better) but peak favors nochain (18.0% vs 17.8%). Chain-50 helps early convergence (17.1% at 10K vs 10.2% for nochain) but provides no advantage by 30K steps when random-init networks catch up.

**Decision:** Keep chain-50 init (helps early convergence, negligible late-stage cost). Do NOT add polarity mutation to evolution_step. The ~17-18% ceiling is confirmed structural.

### The ~17-18% Ceiling — Consolidated Analysis (2026-04-06)

The following experiments ALL produce the same ~17-18% ceiling:

| Experiment | Variables tested | Result |
|------------|-----------------|--------|
| Highway sweep (63 configs) | Init strategy (random/direct/hub/chain/forest) | 17.5% max |
| Topology sweep (5 topologies) | Grid/ring/tree/butterfly/random | 16.6% max |
| Butterfly scaling (3 sizes) | H=256/512/1024 | 16.8% at H=512/1024 |
| Ticks ablation | ticks=6/12 | 16.9% max |
| Eval length tuning | 100/200/500 chars | ~17% max |
| Edge cap sweep (4 caps) | cap=7/10/12/15% | 19.1% peak, same at all caps |
| Chain+polarity ablation | chain yes/no, polarity yes/no | 18.0% peak |
| 12-seed rayon (15K steps) | 12 different seeds | 18.5% best seed |

The ceiling is NOT caused by: edge density, init structure, network size, topology constraints, eval method, tick count, or mutation schedule. It IS the convergence point of the (1+1) evolutionary strategy with 100-char paired eval on this task.

**To break through (~20%+), fundamentally different approaches needed:**
1. **Breed** — consensus edges from independently trained networks (Python: 24.4%)
2. **Multi-worker jackpot** with batch crystallize (v3 workers proved 7.4× faster)
3. **Explicit simulated annealing** instead of relying on eval noise
4. **Wider readout** — 158→160 intermediate dims before 27-class softmax

### Breed Experiment — Consensus AND Fails (2026-04-06)

**Hypothesis:** Breeding top 2 networks via consensus AND edges (Python recipe: 24.4%) should break the 1+1 ES ceiling.

**Pipeline:** 6 parents (15K steps each, parallel) → Select top 2 → Consensus AND merge → Train offspring (15K steps).

**Parent results (6 seeds):**

| Seed | Accuracy | Edges |
|------|----------|-------|
| 7 | **17.6%** | 4613 |
| 2042 | 17.5% | 4586 |
| 1042 | 17.2% | 4636 |
| 4042 | 16.5% | 4598 |
| 42 | 8.6% | 4608 |
| 123 | 7.3% | 4635 |

**CRITICAL FINDING: Edge overlap is only 4% Jaccard!**
- 321 shared edges out of 8878 union
- Parent A (17.6%): 4613 edges, Parent B (17.5%): 4586 edges
- Only 321 edges in common — barely above random chance (~164)

**Breed result:**

| Stage | Accuracy | Edges | Notes |
|-------|----------|-------|-------|
| Best parent | 17.6% | 4613 | seed=7 |
| Offspring pre-train | 3.7% | 321 | consensus AND |
| **Offspring final** | **16.0%** | 2769 | 15K training, 73% accept |
| Control (parent +15K) | 17.6% | 4644 | 1% accept, converged |
| **Delta** | **-1.6pp** | | breed WORSE |

**Why breed failed:** Consensus AND is too aggressive when parents share only 4% of edges. The 1+1 ES finds many EQUALLY GOOD but TOPOLOGICALLY DISTINCT solutions — there is no meaningful consensus to extract. The offspring with 321 edges is essentially starting from scratch.

**Comparison with Python breed:** In Python, the breed mechanism works because parents are trained with 12 workers (jackpot mechanism) which may produce more topologically convergent solutions. Also, the Python crystallize phase removes ~57% of edges BEFORE breeding, which might increase the Jaccard overlap on the remaining "essential" edges.

**Alternative breed strategies to test:**
1. **OR + crystallize** — union of all parent edges, then batch prune non-contributing ones
2. **K-of-N consensus** — with 6+ parents, keep edges appearing in ≥3
3. **Best + additive** — start from best parent, add 2nd parent's edges if they improve accuracy
4. **Pre-breed crystallize** — crystallize each parent first, then AND the essential edges

### Breed v2: OR + Iterative Crystallize — Also Failed (2026-04-06)

**Fix from v1:** Replaced one-shot batch crystallize (which removed 100% of edges due to independence assumption failure) with iterative pruning: max 5 rounds, 30% removal per round, accuracy guard at -2pp, stricter threshold (delta >= -0.005).

**Iterative crystallize worked correctly:**
- Round 0: -2663 edges (6215 remain)
- Round 1: -1864 edges (4351 remain)
- Round 2: STOP (would drop to 10.1%)
- Total: 4527/8878 removed (51%), accuracy preserved: 16.4%

**But breed still failed:**

| Stage | Accuracy | Edges |
|-------|----------|-------|
| Best parent | 17.6% | 4613 |
| OR merge | 16.4% | 8878 |
| Post-crystallize | 16.9% | 4351 |
| Breed v2 final (+15K) | **15.8%** | 4626 |
| Control (+15K) | **17.6%** | 4644 |
| Delta | **-1.9pp** | |

**Root cause: topology-parameter coupling.** The parents' threshold/channel/polarity/W were co-evolved with their specific topologies. Changing topology via breed creates a mismatch. The offspring starts from a "confused" state and 15K more steps aren't enough to re-optimize.

**Consolidated breed results:**

| Method | Offspring final | vs Control | Status |
|--------|----------------|-----------|--------|
| v1: AND (321 consensus edges) | 16.0% | -1.6pp | FAILED |
| v2: OR + crystallize (4351 edges) | 15.8% | -1.9pp | FAILED |

### Simulated Annealing Sweep — Does NOT Help (2026-04-06)

**Hypothesis:** Explicit SA temperature schedule `P(accept worse) = exp(delta/T)` helps escape local optima that density-capped >= can't.

**Setup:** T0 = {0 (control), 0.01, 0.03, 0.05, 0.10} × 3 seeds × 50K steps. T decays linearly to 0.

| T0 | Mean% | Best% | Peak% |
|----|-------|-------|-------|
| **control** | **17.1%** | 17.6% | 17.8% |
| T0=0.01 | 13.2% | 16.2% | 19.1% |
| T0=0.03 | 16.7% | 17.6% | 19.1% |
| T0=0.05 | 14.4% | 17.6% | 19.1% |
| T0=0.10 | 15.9% | 17.7% | 19.1% |

**REJECTED.** Peak accuracy is identical (19.1%) at ALL temperatures. SA doesn't unlock higher peaks — it only reduces mean accuracy by introducing instability on sensitive seeds.

**Why SA fails:** The ±7% CI from 100-char eval already provides implicit annealing. Adding explicit temperature is redundant: P(accept neutral mutation) ≈ 50% already from eval noise, regardless of T. The current density-capped >= is already the optimal acceptance strategy.

**Why Python breed works but Rust doesn't:** In Python, the breed happens after BUILD+CRYSTALLIZE ratchet cycles where each parent has been pruned to ~1200 essential edges. The crystallized parents may have higher Jaccard overlap (essential edges converge). Also, Python uses 12-worker jackpot which may produce more topologically convergent parents. Testing pre-breed crystallize remains an option, but the fundamental coupling issue may persist.

### Ratchet v3 Workers + Iterative Crystallize (2026-04-06)

Fixed the one-shot crystallize (delta≥0 removed 100% of edges) with iterative pruning: 30% per round, max 5 rounds, -2pp accuracy guard.

**Ratchet (4 cycles × 10K build rounds, seed=42):**

| Cycle | BUILD peak | Edges after BUILD | Crystal removed | Edges after | Crystal acc |
|-------|-----------|-------------------|-----------------|-------------|-------------|
| 0 | 16.4% | 4188 | 67% | 1389 | 16.0% |
| 1 | 18.0% | 2021 | 51% | 991 | 16.4% |
| 2 | 15.4% | 1593 | 51% | 782 | 16.2% |
| 3 | **19.1%** | 1167 | 66% | **401** | 16.4% |

**Ratchet final: 16.1% (401 edges) vs Control: 15.4% (5709 edges). Delta: +0.7pp.**

**Key findings:**
1. **Edge efficiency 10.8× better** — 401 edges at 16.1% vs standard 4600+ edges at 17%. The ratchet compresses to essential structure.
2. **Cycle 3 BUILD peaked at 19.1% from only 949 edges** — the most edge-efficient result ever. The crystallized starting point is better for evolution.
3. **Crystallize works correctly:** 50-67% removal per cycle with accuracy preservation. The iterative approach (max 30%/round, 5 rounds, -2pp guard) avoids the one-shot independence-assumption bug.
4. **But the ~17-19% ceiling persists.** The ratchet reaches the ceiling more efficiently (fewer edges) but cannot break through it.
5. **Progressive compression:** 4188 → 1389 → 991 → 782 → 401 edges across 4 cycles. Each crystallize pass finds ~50%+ dead weight, proving that most evolved edges are redundant.

**Comparison with Python ratchet (2026-04-03 overnight):**
- Python 5 cycles: 0% → 18.2% → 18.8% → 20.4% → **21.4%** → 20.6%
- Rust 4 cycles: 11.3% → 15.8% → 11.5% → **18.6%** → final 16.1%
- Python shows clear compounding (each cycle higher). Rust is noisier — cycle 2 regressed to 11.5%.
- Gap likely from Python's 12-worker jackpot (better per-step exploration) + different eval/acceptance strategy.

### Accept Ties Separation — Independent Edge Cap and Quality Gate (2026-04-06)

Refactored `EvolutionConfig` to separate two concerns that were previously mixed in a single `if`:

**Before (coupled):**
```rust
if edge_count < cap { after >= before }   // permissive below cap
else { after > before }                    // strict above cap
```

**After (independent):**
```rust
// 1. Quality gate
let quality_ok = if config.accept_ties { after >= before } else { after > before };
// 2. Edge cap gate
let within_cap = !edge_grew || net.edge_count() <= config.edge_cap;
let accepted = quality_ok && within_cap;
```

`EvolutionConfig` now has `accept_ties: bool`. `InitConfig` headquarters derives it via `evolution_config()`. Default: `false` (strict, only genuine improvements accepted).

### Accept Sweep — Strict is Better (2026-04-06)

**Setup:** ties={yes, no} x 6 seeds x 30K steps, with the new separated edge cap + quality gate.

| Mode | Mean% | Best% | Peak% | Edges | Accept% |
|------|-------|-------|-------|-------|---------|
| **ties=no (strict)** | **16.6%** | **17.6%** | **19.1%** | 4474 | **10%** |
| ties=yes (permissive) | 12.4% | 17.0% | 19.1% | 4615 | 82% |

**Strict wins by +4.2pp mean.** Permissive acceptance (ties=yes) allows neutral mutations that accumulate structural drift without improving accuracy. The separated edge cap still prevents bloat regardless of tie handling.

**Decision:** Default changed to `accept_ties: false`. The old density-capped `>=` strategy is still available but no longer default.

### Checkpoint Persistence — Library Feature (2026-04-06)

New `checkpoint` module bundles Network + Int8Projection + metadata into a single atomic file:

```rust
save_checkpoint("run_42.ckpt", &net, &proj, CheckpointMeta {
    step: 30_000, accuracy: 0.175, label: "pocket_chain 2p seed=42".into(),
}).unwrap();

let (net, proj, meta) = load_checkpoint("run_42.ckpt").unwrap();
```

Also refactored `Network` to expose `genome_to_bytes()` / `genome_from_bytes()` for in-memory serialization without file I/O. The checkpoint format uses bincode, atomic temp+rename write, and auto-creates parent directories.

7 adversarial tests: bit-exact round trip at H=256, functional propagation match (10 tokens identical charge+prediction), empty network, overwrite, corrupted bytes, missing file, unicode metadata.

### Pocket Chain Prototype — Post-Hoc Chaining FAILED (2026-04-06)

**Hypothesis:** Train 4 pockets independently on local next-char fitness, then chain them at eval time (A output charge -> B input).

**Result: 6.1% accuracy** (near random). Pockets trained on SDR input cannot process charge patterns from a preceding pocket. The I/O modalities are incompatible — SDR is a sparse binary pattern, charge output is a dense integer vector.

**Conclusion:** Post-hoc chaining is fundamentally broken. Pockets must be trained end-to-end as part of a single network.

### Pocket Chain v2 — Spatial Mutation Constraints (2026-04-06)

**Architecture:** One big Network divided into spatial pocket zones. SDR input feeds only the first pocket's input zone. W projection reads only from the last pocket's output zone. Adjacent pockets overlap by 60 neurons (phi overlap). Mutations are spatially constrained to random pockets.

```text
SDR -> [Pocket A (0..256)] -> [B (196..452)] -> ... -> [Last] -> W output
            60-neuron overlap between adjacent pockets
```

**Setup:** {1, 2, 4, 6} pockets x 3 seeds x 30K steps. Pocket zone: H=256 each, overlap=60, step=196.

| Pockets | H | Mean% | Best% | Peak% | Edges |
|---------|-----|-------|-------|-------|-------|
| 1 pocket | 256 | 4.3% | 5.2% | 9.2% | 4,373 |
| **2 pocket** | **452** | **13.2%** | **14.9%** | **17.5%** | **7,270** |
| 4 pocket | 844 | 8.4% | 16.4% | 16.9% | 13,415 |
| 6 pocket | 1,236 | 2.6% | 2.9% | 8.6% | 19,488 |

**Key findings:**

1. **2-pocket reached the 17.5% ceiling** with its own (non-library) mutation schedule. This is the best pocket result.
2. **4-pocket showed promise** — seed=123 hit 16.9% and was still climbing at 30K steps. But 2/3 seeds were stuck below 6%.
3. **6-pocket failed** — all seeds declined after step 5-10K. Edges grew without cap (18.8K -> 19.5K), accuracy dropped.
4. **1-pocket control was very weak** (4.3% mean vs library baseline 17%). The custom `pocket_mutate()` is significantly worse than the library `evolution_step()`.

**Confounds identified:**
- **Missing flat control:** No flat H=452/844 was tested with the same mutator. Cannot distinguish depth benefit from size benefit.
- **No edge cap:** pocket_chain has no density cap, leading to edge bloat especially at 6 pockets.
- **Under-mutation:** Each step mutates 1 random pocket. With N pockets, each gets 30K/N mutations. 6-pocket = 5K/pocket, far too few.
- **Different mutation operator:** pocket_mutate() uses different distribution than library evolution_step().

**Status:** Initial exploration complete. The pocket dimension concept is viable (2-pocket works), but proper controlled experiments needed: flat vs structured at same H, edge cap, scaled step counts.

## Crate Structure (as of 2026-04-06)

```
instnct-core/src/
  lib.rs                — crate root, public API surface
  checkpoint.rs         — save_checkpoint / load_checkpoint (Network + Projection bundle)
  evolution.rs          — evolution_step() with separated edge cap + quality gate
  init.rs               — InitConfig headquarters + build_network() proven defaults
  network.rs            — Network struct, snapshot, 10 mutations, CSR cache, genome bytes
  network/disk.rs       — Wire DTOs (NetworkDiskV1) for genome save/load
  parameters.rs         — 6 constants (LIMIT_MAX_CHARGE, GLOBAL_PHASE_*, timing)
  projection.rs         — Int8Projection (learnable 158×27 int8 W, sparsify/nonzero_count)
  propagation/
    mod.rs              — integer-only forward pass (~430 lines)
    tests.rs            — 20 unit tests
  sdr.rs                — SdrTable (sparse distributed representation encoding)
  topology.rs           — ConnectionGraph (edge list + HashSet)

instnct-core/examples/
  evolve_minimal.rs     — minimal evolution loop (H=64, 16 tokens)
  evolve_ab_test.rs     — multi-seed A/B mutation strategy comparison
  evolve_language.rs    — 12-seed rayon parallel language evolution (main experiment)
  circuit_trace.rs      — 7 hand-computed component tests for forward pass verification
  mutation_profile.rs   — 100K step per-operator profiling
  deep_tune.rs          — deep param tuning experiment (REJECTED)
  highway_sweep.rs      — highway + forest topology init sweep (chain-50 winner)
  clustered_evolution.rs— v3 specialized workers jackpot mechanism
  ratchet_evolution.rs  — BUILD→CRYSTALLIZE ratchet with batch edge pruning
  voting_sweep.rs       — voting output without W matrix (REJECTED)
  overlap_sweep.rs      — I/O overlap amount sweep (phi confirmed optimal)
  zone_diag.rs          — per-zone charge/activity diagnostic
  locality_sweep.rs     — distance-biased edge creation sweep (REJECTED)
  topology_sweep.rs     — grid/ring/tree/butterfly vs random
  butterfly_knee.rs     — bit-distance limit sweep (≤2bit sweet spot)
  butterfly_scale.rs    — butterfly vs random at H=256/512/1024
  adaptive_butterfly.rs — adaptive bit limit scales with log2(H)
  dense_bench.rs        — sparse vs dense + neuron reordering benchmarks
  edge_cap_sweep.rs     — edge density cap sweep (7/10/12/15%)
  accept_sweep.rs       — accept_ties sweep (strict vs permissive)
  chain_polarity_ablation.rs — chain + polarity 2×2 factorial
  breed_v2.rs           — OR + iterative crystallize breed attempt
  annealing_sweep.rs    — simulated annealing sweep (REJECTED)
  projection_sweep.rs   — projection dimension sweep (REJECTED)
  ensemble_test.rs      — 6-network ensemble + oracle diagnostic
  ensemble_scored.rs    — top-4 corrected oracle analysis
  sdr_sweep.rs          — SDR active rate sweep (REJECTED)
  pocket_proto.rs       — pocket chain prototype, post-hoc chaining (FAILED)
  pocket_chain.rs       — pocket chain v2, spatial mutation constraints (active)
  csr_benchmark.rs      — CSR skip-inactive vs scan-all benchmark
  time_breakdown.rs     — per-phase forward pass timing
  loop_breakdown.rs     — per-phase evolution loop timing
  size_sweep.rs         — network size scaling analysis
  bottleneck.rs         — cache hierarchy bottleneck analysis
```

Public exports: `Network`, `NetworkError`, `NetworkSnapshot`, `ConnectionGraph`, `DirectedEdge`, `propagate_token`, `PropagationConfig`, `PropagationError`, `PropagationParameters`, `PropagationState`, `PropagationWorkspace`, `evolution_step`, `EvolutionConfig`, `StepOutcome`, `Int8Projection`, `WeightBackup`, `SdrTable`, `SdrError`, `save_checkpoint`, `load_checkpoint`, `CheckpointMeta`.

All modules private, selectively re-exported via `pub use` at crate root.

Lint policy: `#![forbid(unsafe_code)]`, `#![deny(missing_docs, unreachable_pub)]`.

## Rust Port Roadmap Status (as of 2026-04-06)

| Step | Status | What |
|------|--------|------|
| 1. Network struct | **Done** | Owned topology + params + state |
| 2. NetworkSnapshot | **Done** | save_state / restore_state for rollback |
| 3. Mutation API | **Done** | All 10 Python operators ported |
| 4. Evolution loop | **Done** | Library `evolution_step()` with separated edge cap + quality gate |
| 5. Int8 Projection | **Done** | Learnable 158×27 int8 W with type-safe rollback |
| 6. SDR Table | **Done** | Library SdrTable with validation |
| 7. Genome save/load | **Done** | Wire DTO + checkpoint bundle (Network + Projection + metadata) |
| 8. Init strategies | **Done** | Highway sweep: chain-50 best, forest REJECTED |
| 9. Crystallize / Breed | **Partial** | Iterative crystallize works, breed v1/v2 FAILED |
| 10. Pocket chain | **Active** | Spatial mutation constraints, 2-pocket viable, deeper chains need more steps |
| 11. Full English recipe | Planned | Port `train_english_1024n_18w.py` to Rust |
