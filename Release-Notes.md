<!-- Canonical source for the mirrored GitHub wiki page. Sync with tools/sync_wiki_from_repo.py. -->

# Project Timeline

## What This Page Is

This page is the historical prose timeline for VRAXION. The newer latest-first canon chronology now lives on [Timeline & Archive](Timeline-Archive), while this page remains the long-form historical bridge.

New dual-mode preview: [Timeline & Archive](Timeline-Archive) is the newer latest-first chronology plus archive surface being built to replace this page over time.

## Current Transition

- [Timeline & Archive](Timeline-Archive) is now the preferred current chronology surface.
- `Release-Notes` remains the long-form historical prose timeline and bridge page while migration continues.

## How To Read It

- Start with `Current Snapshot` if the question is what is live right now.
- Use `Project Timeline` if the question is what changed and why it mattered.
- Use `Open Questions and Promotion Gates` for the unresolved lines that still need proof before promotion.
- Use [Validated Findings](Validated-Findings) for evidence and [INSTNCT Architecture](INSTNCT-Architecture) for the active technical line.

## Current Snapshot

- Version source of truth: [`docs/VERSION.json`](https://github.com/VRAXION/VRAXION/blob/main/docs/VERSION.json)
- Current canonical public release: [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0) (stable, published `2026-03-16`)
- Internal code path remains [`instnct/`](https://github.com/VRAXION/VRAXION/tree/main/instnct); that repo path is not the public release label.
- Current mainline code path: [`instnct/model/graph.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/model/graph.py)
- Current strongest schedule result in the public evidence layer: voltage medium leak at `22.11%` peak / `21.46%` plateau
- Current strongest compact learnable schedule result: the 3-angle decision-tree schedule at `20.05%`
- Current English recipe candidate on `main`: [`instnct/recipes/train_english_1024n_18w.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_english_1024n_18w.py) with an `8`-tick triangle-derived `2 add / 1 flip / 5 decay` schedule; it still uses the existing float signed edge representation.
- Current strongest edge-representation quality result: sign+mag + magnitude resample reached `18.69%` at `155` edges (`q=0.121`), but it remains validated evidence rather than the current recipe candidate.
- Current I/O architecture finding: tentacle I/O (4.7%) beats holographic projection (1.2%) by 3.9x — not yet promoted to mainline. 8-bit binary I/O (0.2%) rejected; high-dimensional spreading is load-bearing.
- Current best input encoding: SDR_64 (sparse 20%, peak 7.3%) — baked into `graph.py` as `input_mode='sdr'` option.
- Current best eval result: `22.4%` with phi overlap + freq-ordered output projection, learnable theta, charge readout (H=256 test scale).
- Current next public build target: context-dependent task learning, with input-window injection, evaluation-path changes, and associative-memory probes under active evaluation
- **v5.0.0-beta Rust port active** on branch `v5.0.0-beta`. `instnct-core` crate: `Network` struct (owned topology + params + state + CSR cache), 10 mutation operators (full Python parity), integer-only forward pass with CSR skip-inactive (8.7x speedup at H=256), save/restore for evolution rollback, 8 example programs, 105 unit tests, clippy clean. Next: float I/O projection for distributional readout. See [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks).

## What Matters Now

- The active public architecture line is [INSTNCT Architecture](INSTNCT-Architecture); earlier architecture lines are historical context only.
- The Diamond Code era is preserved on archive branch `archive/diamond-code-era-20260322`; it is not part of active `main`.
- The pre-beta surface freeze is preserved on archive branch `archive/instnct-surface-freeze-20260322`; raw result dumps, archived sweeps, and retired exploratory probes no longer live on active `main`.
- The strongest schedule and mutation results live in [Validated Findings](Validated-Findings) until code on `main` actually adopts them.
- The main unresolved public targets are context-dependent task learning, schedule-policy promotion, edge-representation promotion, and re-checking low-theta / low-scale against today’s stronger recipe stack.
- History, terminology, and page retirements now live here instead of being spread across separate glossary, roadmap, theory, and archive leaves.

## Preparing for v5.0.0 Public Beta

### Already in place

- [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0) exists as the current latest stable GitHub release on `main`.
- [`docs/VERSION.json`](https://github.com/VRAXION/VRAXION/blob/main/docs/VERSION.json) now anchors the public release identity in the repo-tracked source layer.
- The README, Pages front door, and wiki Home surface now use the same explicit release framing for the current canon, the next milestone, and the internal code path.
- CI already runs compile sanity, the reference stress test, public-surface checks, wiki mirror dry-run, and a tiny cyclic smoke test.
- The active tracked surface is being narrowed so English remains the single first-class public lane while task-memory and GPU stay as secondary validation surfaces.
- Contributor and safety posture already exist through [`CONTRIBUTING.md`](https://github.com/VRAXION/VRAXION/blob/main/CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](https://github.com/VRAXION/VRAXION/blob/main/CODE_OF_CONDUCT.md), [`LICENSE`](https://github.com/VRAXION/VRAXION/blob/main/LICENSE), [`COMMERCIAL_LICENSE.md`](https://github.com/VRAXION/VRAXION/blob/main/COMMERCIAL_LICENSE.md), [`SECURITY.md`](https://github.com/VRAXION/VRAXION/blob/main/SECURITY.md), [Discussions](https://github.com/VRAXION/VRAXION/discussions), and private security reporting.

### Still planned before Public Beta

- Tighten the newcomer path with a beta-grade quickstart and explicit known-limitations language.
- Improve public intake so bug reports, usage questions, and security reports route cleanly under higher traffic.
- Keep canonical code, validated evidence, and experimental work visibly separated as outside traffic increases.

## Project Timeline

---

### Early 2026 — Diamond Code Era

- **Diamond Code / LCX** dominated the public architecture story. External memory, dreaming, observability, and Goldilocks-style probes before INSTNCT became the active center. See [INSTNCT Architecture](INSTNCT-Architecture).

---

### 2026-02-17 to 2026-02-22 — Foundation & Evidence Discipline

- **Engineering doctrine** and contributor policy split into stable homes. See [Engineering Protocol](Engineering).
- **Terminology cleanup** — readers no longer need legacy page chains.
- **Evidence discipline** hardened — schedule, depth, and mutation results moved into explicit evidence layer. See [Validated Findings](Validated-Findings).

---

### 2026-03-21 — Canonical Docs & Schedule Research

- **Repo-tracked docs became canonical**, GitHub wiki became mirror.
- **Schedule-control work** became the main live research frontier: 8 ticks, decay-aware scheduling, voltage/leak control.
- **Roadmap, theory, archive, glossary** collapsed into one timeline surface.

---

### 2026-03-22 — Recipe Consolidation & Surface Freeze

- **Triangle convergence** distilled into current fixed English recipe: `2 add / 1 flip / 5 decay`.
- **Sign+mag edge representation** — best quality-per-edge: `18.69%` at 155 edges (`q=0.121`).
- **Task-learning experiments** displaced older swarm line: window=2 superposition (`21.8%`), word-pair memory (`23.8%`).
- **v5.0.0 Public Beta** preparation started.
- **Diamond Code era** extracted to `archive/diamond-code-era-20260322`.
- **Pre-beta surface freeze** — English only first-class lane, bulky dumps moved to `archive/instnct-surface-freeze-20260322`.

---

### 2026-03-25 — Resonator Theory

- **Resonator Chamber theory** formalized with FlyWire validation (139K neurons, 16.8M connections). 6 empirical findings: 10% hub-inhibitors, binary weights sufficient, ticks = diameter, log2(N) scaling. Core thesis: *Inference emerges as the fixed point of destructive interference.* See [Resonator Theory](Resonator-Theory).

---

### 2026-03-27 — I/O Architecture Overhaul (11 experiments)

- **V5 forward-pass mismatch FIXED** — recipe had hardcoded v4.2 forward pass (wrong decay, C19, no hard reset). Now delegates to canonical `rollout_token()`. A/B smoke test: bit-identical.
- **Tentacle I/O validated (A/B/C/D sweep)** — tentacle I/O `4.7%` beats holographic projection `1.2%` by 3.9x. Random init > structured resonator init. See [INSTNCT Architecture](INSTNCT-Architecture).
- **8-bit binary I/O REJECTED** — `0.2%` vs random 64-dim `4.4%`. Too little signal richness.
- **SDR input encoding VALIDATED** — SDR_64 `7.3%` > multiscale `7.1%` > random `4.4%` > Fourier `3.6%`. Sparse 20% activation wins. **Baked into `graph.py`** as `input_mode='sdr'`.
- **Output encoding: random CONFIRMED** — SDR on output `3.4%` worse than random `7.3%`. Asymmetric I/O optimal: sparse in, dense out.
- **Learnable theta: 14.1% NEW PEAK** — full resample [0,16] converges to ~6-7. Init from 1.0 recommended.
- **Charge readout > state readout** — charge `14.1%` vs spike state `10.3%`. Continuous signal richer for 256-class prediction.
- **8-bit binary I/O v2** — with learnable theta: 8-bit in + dense out = `9.1%`. Binary input viable but SDR superior.
- **Unified visualization** shipped — replaces 7 scattered generators with single self-contained HTML.

---

### 2026-03-28 — Cross-validation & Gemini Collaboration

- **Potential-aware fitness REJECTED** — Gemini's proposal: `score + w * target_logit`. Standard `14.1%` > potential w=0.05 `11.3%` > w=0.10 `8.3%`. False positives via 64-to-256 random projection. May work with direct 256 output.
- **Zero-theta trap CONFIRMED** — cross-validated with Gemini. `THETA_INIT=0.0` nullifies C19 Soft-Wave. Already fixed by learnable theta.
- **Claude vs Gemini graph.py A/B** — same params: Claude `14.1%` > Gemini `11.3%`. C19 clip and batch refractory are load-bearing. Gemini branch not merged.
- **Output dim sweep: 20.0% NEW PEAK** — out_dim=160 (hidden=32) beats out_dim=64 (hidden=128, 14.1%). Richer readout matters more than hidden neuron count. Non-monotonic: dip at 128, peak at 160.
- **Direct 256 output (H=384)** — `7.1%`, too slow and too few hidden. Random projection is more practical.
- **8-bit / repeated binary output** — confirmed dead. Need 48+ random dims to separate 256 classes.
- **Fine output dim sweep** — confirmed 160 as peak: 144=16.6%, 152=18.0%, **160=20.0%**, 168=19.6%, 176=18.0%.
- **Multi-seed confirmation** — od=160 across 3 seeds: mean=18.2% std=0.6% [17.4-18.8%]. Theta converges ~6.2 every time. `DEFAULT_OUTPUT_DIM=160` baked into `graph.py`.
- **Scale sweep confirms phi ratio** — 0.625 output ratio tested at H=128 (17.2%), H=192 (19.2%), H=256 (20.0%), H=384 (19.4%). Phi nested downshift (`H/phi` output, `remainder/phi` input) predicts optimum within 2-4 neurons. Theta converges ~5-7 at every scale. Architecture follows golden ratio proportioning.
- **Phi overlap: 20.8% NEW PEAK** — in=out=`round(H/phi)`=158, overlap zone=60, pure hidden=0. The network operates without dedicated hidden neurons — the I/O overlap zone IS the processing substrate. `phi_overlap=True` baked into `graph.py`.
- **Empty start: fixed schedule = 4.2%** (5 edges) — the network barely builds anything without prefill.
- **Theta bit-width Pareto frontier (15 configs tested)** — Final 3 winners: binary[1,15]=10.1%/32B(1bit), quad[1,5,10,15]=12.7%/64B(2bit), int4[1-15]=15.6%/128B(4bit). Float32 13.5%/1024B DOMINATED. Int8[1-255]=7.1% (lazy mode, mean=110, 96% dead). Value 15 is CRITICAL (without: max 7.5%). Range>levels. Cap at MAX_CHARGE=15 is a feature. Natural zones: R(1-4,44%), C(6-10,30%), G(12-15,13%) with valleys at 5,11. Relay/gate ratio near phi^2.
- **Rho: fix 0.3 constant** — int4(15.2%) > fix(14.5%) > float(14.1%). Fix chosen: 0 bytes, 0 schedule cost. Smoke: 0.3 vs 77/256 (0.3008) = seed noise only. C port: `(wave * 77) >> 8` = integer multiply+shift, no float needed.
- **Theta=0 is redundant** — clip(0 × anything, 1.0, 15.0) = 1.0 always. Same as theta=1. Remove 0 from search space.
- **Theta: int4 (1-15) beats float32** — int4 `15.6%` > float32 `13.5%`. Smaller search space (16 values) accelerates evolution + 9% faster. Distribution confirms trit hypothesis: theta=1 (relay, 25%) + theta=6 (compute, 8%) + high theta (gate).
- **Connection mask + polarity optimized to native bool** — lazy float32 cast, 21% forward speedup.
- **Control neurons / binary toggles all fail** — linear ctrl 15.8%, binary ON/OFF 14.9% (968 toggle changes, never converged). Fix schedule (22.4%) remains unbeaten. Meta-learning mutation strategy doesn't work — evolution should focus on byte prediction, not self-regulation.
- **Tree-wired scaffold = 15.6%** — 4-way frequency tournament tree init < random 5% (22.4%). Third structured init to lose to random (after resonator 2.4%, structured I/O seeding). Evolution prefers chaos.
- **Input confirmed: SDR > FREQ > one-hot** — SDR phi overlap 22.4%, FREQ symmetric 12.3%, one-hot 256 only 9.5%. Input=sparse, output=smooth is the asymmetric optimum.
- **Output projection sweep: FREQ_ORDER = 22.4% NEW PEAK** — bytes on smooth frequency curve > bigram SVD (21.8%) > random (20.8%) > rival pairs (19.0%). Key insight: output space topology must match target distribution topology — smooth and frequency-hierarchical. Next: bigram matrix as projection, pyramid readout.
- **Full overlap (100%) = 14.7%** — worse than phi overlap (20.8%). Every neuron as both I/O is too noisy. Phi ratio is the optimal overlap, not maximum.
- **Learnable schedule: 14.9% from nothing** (89 edges) — schedule budgets evolve: flip dominates (6), heavy pruning (remove=10), theta drops to 0. Quality/edge 26x better than prefill. Ultra-sparse self-organized topology.

---

### 2026-03-29 — Layer-by-Layer Minmax & Freq/Phase Discovery

- **Decay: fix 0.16 baked** — fix 19.4% vs learnable 20.8% (-1.4% tradeoff). Phi/10 ratio. Int mode: subtract 1 every 6th tick = zero float ops. 0 bytes, 0 schedule cost.
- **Rho: fix 0.3 baked** — int4(15.2%) > fix(14.5%) > float(14.1%). C port: `(wave * 77) >> 8` = integer multiply+shift. 0 bytes.
- **Freq+Phase NEVER TRAINED** — discovered that freq/phase were never in any recipe schedule. All checkpoints contain random init values. Wave gating was random noise in all prior experiments.
- **Wave gating sweep DONE** — A (no wave)=`6.7%`, **B (frozen random)=`16.2%`**, C (learnable)=`12.9%`. Frozen random beats learnable because 2 wave schedule slots steal theta budget. Random init diversity is sufficient — no learning needed. Wave gating is load-bearing (+142% vs none) but costs 0 learnable bytes.
- **Freq+phase: FIX random init** — random `uniform[0.5,2.0]` freq + `uniform[0,2pi]` phase frozen at init. Learnable values barely moved from init after 2000 steps (freq mean 1.23->1.23, phase std 1.88->1.81). The feature provides temporal diversity, not learnable signal.
- **Learnable channel BAKED: 23.8% NEW ALL-TIME PEAK** — `channel` uint8 [0-7] per neuron replaces freq+phase+rho (3×float32). Cos-shaped 8×8 LUT, zero sin() at runtime. 12→1 byte/neuron. The network learns which tick each neuron specializes in.
- **Layer optimization COMPLETE:** mask(bool), polarity(bool), theta(int4), channel(int3) = 4 learnable params. decay(fix), rho(baked into LUT) = 0 bytes. Total: mask + polarity + theta + channel.
- **New mutation schedule: enhance+reverse+mirror = 20.8% (+7.3%)** — reverse (flip edge direction) is the most useful structural op (184 accepts). Mirror creates negative feedback loops (A→B+ then B→A-). Reciprocal edges 4.9%→11.0%, inhibitory 8.6%→22.3%. Hub emergence: degree std 3.3→4.1.
- **Theta decay tested, neutral** — schedule-slot decay +0.2% (seed noise). Per-token decay too aggressive (6.3%). Evolution already optimally navigates 15-value discrete space.
- **Gravity connections (F=ma) neutral** — preferential attachment -0.4%. Hub formation not needed by evolution at H=256.
- **Stability rules neutral** — passive filtering 0% effect. Force-balance hurts (-2.2%). Active repair unnecessary at H=256 (66% naturally balanced, 0% isolated).
- **Structural evolution findings** — 87% init edges survive 2000 steps. Overlap zone develops lower theta (4.6 vs IN 6.0). Reciprocal edges stable ~5% baseline. Network finomhangol, not rebuilds.
- **Big ReLU controller 23.6%** — 33K param controller nearly matches fix schedule (23.8%). Learns phase transitions: flip(27%)->remove(22%)->reverse(75%). Reverse (edge direction flip) is the most important mutation in deep training. Controller approaches: big ReLU 23.6% > Swish 18.8% > trio 18.2% > mini INSTNCT 12.5%.
- **Meta controller A/B tested** — deterministic A/B evolution shows 47% improvement rate (barely above random). INSTNCT self-evolving controller converges to fixed strategy. Gradient-based (big ReLU) >> evolution-based (mini INSTNCT) for controller learning.
- **Reverse is king** — across all controller experiments, reverse (edge direction flip) emerges as the dominant mutation op in deep training phases. The network actively restructures signal flow direction rather than tuning parameters.
- **Breed + crystallize = 24.4% NEW ALL-TIME PEAK** — consensus breed from 2 trained checkpoints + crystallize pruning. 2006 consensus edges (62% agreement between parents) + crystallize removed 189/300 sampled edges. Fewer edges = cleaner signal. First result to beat fix schedule (23.8%).
- **C edge port: 29.4x faster** — pure integer C implementation (instnct/edge/). 95K tokens/sec pure C, 14K via ctypes. 24KB footprint, runs on $3 Arduino. ReLU controller also ported (int8 quantized, 9.4KB).
- **Learnable refractory**: converges to mean ~5 (range 0-15). Network wants longer rest periods than default 1. 4, 7, 13 popular bins — diversity needed like theta.
- **Pruned ReLU**: 64 hidden = same confidence as 128, 4x smaller (9K vs 35K params).
- **Evolution farm: 16 gen, 12.7% peak** — continuous breeding underperforms (12.7% vs single-run 23.8%). Key lessons: (1) consensus breed needs MATURE parents (2000+ steps), not fresh ones (157/3250 = 5% overlap). (2) Crystallize-as-training (remove-heavy schedule) starves the network. (3) The 24.4% breed worked because parents were pre-trained separately, not bred from immature stock. 50% of big network was dead/small weights.
- **Binary wave > continuous wave** — wave quantization Pareto: binary(2×2)=`21.4%` > int2(4×4)=`15.8%` > uint8(256×256)=`16.2%` > int4(16×16)=`14.7%` > none=`6.7%`. Binary creates exactly 4 orthogonal temporal channels in 8 ticks (Nyquist limit). More levels = noise, not information. Enables LUT replacement: 2-bit `wave_type` per neuron + 32-value ROM table, zero sin() at runtime.
- **Binary split: phase is primary** — freq binary only=`11.7%`, phase binary only=`16.6%`, both binary=`21.4%`. Phase {0, π} creates anti-phase pairs; freq adds second orthogonal dimension. Both needed for 4 clean channels.
- **Phase optimization: {0.32π, 0.83π} > {0, π}** — calculated orthogonality-optimal phase pair beats current {0, π} by +64% at H=64 (15.6% vs 9.5%). Anti-correlation ≠ orthogonality: perfect anti-phase (r=-1) is still correlated; near-zero correlation is true independence.
- **Navigable infinity principle** — consistent finding across ALL layer optimizations: discrete/integer parameters beat continuous/float. theta: int4 > float32. rho: fix > float. decay: fix > learnable. wave: binary > uint8 > float. The mutation-selection loop cannot navigate continuous space — it needs structured, discrete search spaces with "handrails". Infinity = chaos; navigable infinity = structured chaos.

### 2026-04-02 to 2026-04-03 — v5.0.0-beta Rust Port & Overnight Research

- **v5.0.0-beta branch created** — clean Rust port target. `instnct-core` crate with `parameters`, `propagation`, `topology` modules. Integer-only forward pass, zero `unsafe`, `deny(missing_docs)`.
- **Quaternary mask canonical (Python, main)** — 2-bit encoding (0=none, 1=fwd, 2=bwd, 3=bidir). 50% memory vs bool matrix, atomic flip mutations, O(edges^2) loop detection. Merged 2026-04-02.
- **u32 > u8 by 2.5x** — benchmark confirmed zero-extend overhead on u8. u32 is the correct hot-path integer type, even on ARM (RPi).
- **for > while by 2x** — LLVM auto-vectorizes `for i in 0..n` but not `while i < n`. Compiler needs provable trip count for SIMD.
- **SoA > bitpacked by 8.5%** — bitpacking threshold+channel+polarity into u32 saves 1.42x memory but shift+mask overhead costs 8.5% speed at H=256. Memory savings irrelevant (everything fits L1). SoA layout kept.
- **Phase gating renamed from wave gating** — more precise: it's phase-shifted threshold modulation. `GLOBAL_WAVE_*` → `GLOBAL_PHASE_*` across codebase.
- **Parameter naming convention established** — `LIMIT_*` (hard bounds), `NEURON_*` (per-neuron init defaults), `GLOBAL_*` (network-wide). Units in names: `_TICKS`, `_PERMILLE`, `_PERCENT`.
- **propagation.rs split into directory** — 1083-line file → `propagation/mod.rs` (430 lines runtime) + `propagation/tests.rs` (650 lines, 16 tests). Zero functional change.
- **BUILD+CRYSTAL overnight run** — 5-cycle ratchet 0% → 21.4% at H=256. Crystal efficiency increases per cycle. Op acceptance rates: reverse=81, loop3=70, theta=106, channel=120, flip=66.
- **GPT collaboration on same branch** — GPT hardened public API (input validation, PropagationError enum, compile-fail UI tests). Code review ping-pong between Claude and GPT on lib.rs polish.
- **Contributor documentation added** — every section of every source file now has developer-facing `//` comments explaining the why, not just the what.

See [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks) for detailed benchmark data and design decisions.

### 2026-04-04 — Damping experiments, phase gating finalized

- **Damping experiment series (B/C/D)** — tested 3 approaches to temporal selectivity beyond channel-based cosine gating. All rejected: damping score (16.8% peak but topology-driven), per-tick signed (13.9%, broken formula), per-tick threshold (8.5%, search space too large). Standard cosine wins.
- **Phase gating finalized** — 8-byte `PHASE_BASE = [7,8,10,12,13,12,10,8]` + 3-bit channel per neuron is the complete system. Rust simplified from x1000 computed table to x10 static constant. 35/35 Rust tests pass, 728/728 Python smoke test pass.
- **Spike stage simplified** — `charge * 10 >= (theta+1) * PHASE_BASE[(tick+9-ch)&7]`. Max values 150/208 fit u8, kept u16 for safety.
- **Key insight: factorized search beats unfactorized** — channel (8 options) x damping (6 levels) = 48 combos/neuron. Per-tick multiplier = 7^8 = 5.7M combos. Evolution needs small search spaces.
- **Self-evident naming pass** — renamed config fields to include units (`ticks_per_token`, `input_duration_ticks`, `decay_interval_ticks`), `scratch` to `incoming_scratch`, `ensure_neuron_capacity` to `ensure_neuron_count`. Variable name length has zero runtime cost.
- **u8 field narrowing rejected** — `threshold: &[u32]` stays despite only needing 4 bits logically. u8 is 2.5x slower than u32 (CPU zero-extend overhead, benchmarked 2026-04-03).
- **Hot path polish** — `chunks(4)` to `chunks_exact(4)` (LLVM drops bounds checks), `saturating_add_signed` (cleaner charge accumulation), value-range validation (threshold/channel/polarity), `Result<usize>` to `Result<()>`. 38/38 tests, clippy clean.
- **Rejected after research**: `select_unpredictable` (needs benchmark — ~80% "no fire" is well-predictable), `as_chunks::<4>()` (nightly-only), PGO (later when code stable).
- **topology.rs: edges Vec removed** — 3 structures to 2. `iter_edges()` zero-alloc iterator API. `debug_assert_invariants()` on all mutations. GPT+Claude co-authored.
- **H=1024 benchmark: 3.5x faster** — 820K → 237K ns/token. Cause: less cache pressure from removing 40KB redundant edge Vec. H=256 unchanged (~27K ns).
- **Edge sort by target: REJECTED** — slower at all scales (H=256 +40%, H=4096 +74%). Source-read locality matters more than target-write locality.
- **select_unpredictable spike: MIXED** — H=1024 -64%, H=4096 -25%, but H=2048 +12% slower. Size-dependent, not adopted. Clean re-benchmark after GPT caught methodology bug.
- **AVX2 target_feature: CONFIRMED 4-7%** — clean isolated benchmark (same logic, only target_feature differs). H=256 -7%, H=1024 -4%, H=2048 -5%, H=4096 -6%. All scales benefit. Initial H=1024 "neutral" was noise (retest with 2000 iter confirmed). Initial 6-12% claim was confounded (GPT caught methodology bug).
- **PGO via gnullvm** — `stable-x86_64-pc-windows-gnullvm` + `rust-lld` workaround (GPT found). Workflow validated but perf claims inconclusive after deterministic harness.
- **Deterministic harness built** — core 0 pinned, HIGH priority, 7 runs, scalar-vs-scalar noise floor control. Exposed 2.8x run-ordering artifact at H=1024 that invalidated two prior "confirmed" results.
- **Optimization verdict REVISED** — all 4 micro-optimization candidates rejected or inconclusive after deterministic testing. Edge sort (REJECTED, confirmed worse), select_unpredictable (REJECTED, initial win was artifact), AVX2 (REJECTED, was within noise), PGO (INCONCLUSIVE). Only code quality improvements remain: `chunks_exact(4)`, `saturating_add_signed`, topology cleanup.
- **parameters.rs cleanup** — 7 unused constants + `io_dimension()` removed (119→35 lines). Removed `#![allow(dead_code)]`. All 6 remaining constants verified in use. `NEURON_*` prefix eliminated (Python-only concepts).
- **topology.rs doc(hidden)** — bench-only `edge_endpoints_pub()` and `sort_edges_by_target()` hidden from public docs. Module doc corrected.
- **Network struct (step 1 of full Rust port)** — new `network.rs` module. Owns topology + params + state in one object. 16 public methods, `NetworkError` wrapping `PropagationError`. Uses checked `propagate_token` (GPT review: raw `_mut()` accessors need validation). 16 deterministic tests with hand-calculated fixtures. 58 total tests pass, clippy clean.

### 2026-04-05 — Full Mutation API, CSR Optimization, Evolution Loop, Language Experiment

- **`forward_bench` upgraded from smoke snapshot to deterministic throughput harness** — same policy as `optimization_ab`: core 0 pinned, `HIGH_PRIORITY_CLASS`, warmup, 7 repeated runs, median + stddev + `cv` + min/max.
- **Scalar-vs-scalar control added** — each case now prints its own noise floor before the throughput result. Low-noise runs can support performance claims; noisy runs are explicitly labeled as such.
- **Shared bench helper extracted** — `benches/common/mod.rs` now holds the common benchmark policy (`build_graph`, harness header, timing loop), so the benchmark programs cannot drift silently.
- **NetworkSnapshot (step 2 of Rust port)** — `save_state()` / `restore_state()` for evolution rollback. Separate type from Network (no workspace, can't propagate). `clone_from` on graph reuses allocations (GPT review). `#[must_use]` on save. 13 new tests.
- **Theory of Thought wiki page** — new page with Structured Chaos, Navigable Infinity, Destructive Interference. Added to sidebar.
- **Pronunciation guides** — VRAXION /vræk.ʃən/ ("VRAK-shun"), INSTNCT /ˈɪnstɪŋkt/ ("instinct"). Added to Home, Release-Notes, INSTNCT Architecture.
- **Full mutation API (step 3 complete)** — all 10 Python `SelfWiringGraph` mutation operators ported: `mutate_add_edge`, `remove_edge`, `rewire`, `reverse`, `mirror`, `enhance`, `add_affinity`, `theta`, `channel`, `polarity`. Each returns `bool`, sets `csr_dirty`. 69 deterministic tests in `network.rs`.
- **CSR skip-inactive: 8.7x speedup at H=256** — lazy-built Compressed Sparse Row index + skip neurons with zero activation. At H=512: **19x** speedup. At H=4096: **4.8x**. The single biggest optimization of the v5 port. Evaluation dropped from ~85% of loop time. Zero external API change.
- **Evolution loop examples** — 8 example programs: `evolve_minimal` (H=64, 16/16 in 500 steps), `evolve_ab_test` (multi-seed A/B, 5 seeds), `evolve_language` (trigram cross-entropy, WIP), `csr_benchmark`, `time_breakdown`, `loop_breakdown`, `size_sweep`, `bottleneck`.
- **Mutation A/B test finding** — simple topology-only mutations (add 70% / remove 30%) score 16.0/16 avg on toy 16-token task. Full 10-op schedule scores 15.6/16. Parameter mutations waste eval budget on simple discrimination tasks. Confirms: topology is primary, parameters matter for harder tasks.
- **Time breakdown analysis** — evaluation is 85.3% of the evolution loop. Scatter-add (edge propagation) is the dominant phase within evaluation. `save_state` ~10% (clone all slices), `restore_state` ~0% (only runs on reject).
- **Language evolution attempt** — trigram distribution loss + SDR input + cross-entropy. Predicted distribution uses `|activation| + 0.5 * charge` with Laplace smoothing. Hit fundamental limitation: binary activation (+1/-1/0) cannot represent probability distributions. 117/128 neurons saturated, smoothing dominates, loss stuck at uniform baseline (~3.258). **Root cause: need float output projection** (H×26 matrix) to convert binary spikes to smooth logits. This is step 5 of the Rust port roadmap.
- **Projection rollback bugfix** — `mutate_projection()` generated its own random index but the caller backed up a different index. On rejection, the wrong weight was restored. Fix: +7.1pp mean accuracy (9.6% → 16.7%), seed variance 10.7pp → 0.6pp.
- **Circuit trace verification** — 7 isolated component tests with hand-computed expected values (SDR, scatter, chain delay, decay, phase gating, prediction, snapshot/restore). All PASS. Confirms forward pass is correct.
- **Refractory period** — optional 1-tick cooldown after firing (`use_refractory` flag in `PropagationConfig`). Matches Python `graph.py:478-482`. Off by default (hurts at 15K step budget).
- **Genome persistence** — `save_genome()` / `load_genome()` with private wire DTOs (`NetworkDiskV1`), full validation on load (edge bounds, duplicates, self-loops, param ranges), atomic writes. 6 tests.
- **Rayon parallel evolution** — 12 seeds on 12 cores in 1m57s. Best seed 8042: **18.5%** (above frequency baseline 16.9%). Seed variance is structural (bad seeds don't recover at 60K steps).
- **GPT stable seed sweep audit** — separate 24-seed audit (`42 + i*1000`) re-ranked trained networks with a **5-window stable mean** instead of a single random 5K final score. Stable mean came out **14.2%**, range **6.2%-17.1%**, spread **10.9pp**. Key result: seed quality is driven mainly by the **init/mutation trajectory RNG** and the **eval-window RNG**; projection and SDR seeds are secondary. Practical consequence: rank seeds for breed/best-of-N using stable multi-window eval, not a single final sample.
- **GPT quick seed map (`1..100`)** — separate quick sweep of the **standard base-seed path**: 100 seeds, 2K steps each, scored by the mean of 3 fixed 2K windows. Mean **9.1%**, best **17.5%** (`seed 17`), worst **0.3%** (`seed 24`), spread **17.2pp**. The map shows a visible weak band around `41..60`, then denser near-baseline hits after `61`, but still no simple seed formula. Practical consequence: quick seed sweeps are useful, but stable rerank is still required before promotion or breed.
- **Rust is 23x faster** than Python (numpy) at H=256 forward pass.
- **121 unit tests total**. Clippy clean. All inline comments adversarially verified.

---

## Retired Surfaces and Replacements

<details>
<summary>Open retired surface map</summary>

| Retired surface | What it was | Why it was retired | Replacement |
|---|---|---|---|
| `Glossary` | Standalone terminology page | The useful live terms were short enough to live inline with the timeline and status surface. | `Key Terms` on this page |
| `Legacy Vault` | Archive index / historical directory | The archive index role was more useful as a curated timeline than as a standalone vault page. | `Project Timeline` and this table |
| `Hypotheses` | Open-question tracker | Active public open questions were already coupled to current status and promotion gates. | `Open Questions and Promotion Gates` on this page |
| `Theory of Thought` (original) | Legacy theory / hypothesis ledger | The original was retired as it no longer described the active architecture. | Rewritten 2026-04-05 as [Theory of Thought](Theory-of-Thought) with Structured Chaos and Navigable Infinity |
| `Chapter 11 - Roadmap` | Public roadmap/status page | The project needed one timeline page, not a separate roadmap surface. | This page |
| `Diamond Code v3 Architecture` | Earlier architecture hub | It no longer described the active VRAXION architecture line. | [INSTNCT Architecture](INSTNCT-Architecture) and this page |
| `Proven Findings` | Earlier evidence hub | The active evidence layer now lives in one explicit findings page for the INSTNCT-era stack. | [Validated Findings](Validated-Findings) |

</details>

## Open Questions and Promotion Gates

| Topic | What still must be proven | What promotion would mean | Current status |
|---|---|---|---|
| Context-dependent task learning | Show that word-pair memory, framed tasks, and windowed input gains hold under reruns and stronger evaluation without collapsing back to context-free behavior. | Promote the task-learning line from active frontier to validated finding, and make it the next serious architecture-update candidate. | Active |
| Input-window promotion | Show that `w=2` superposition keeps winning across reruns and task families without creating unstable overflow or masking effects. | Promote a windowed injection policy from evidence into the current recipe discussion. | Active |
| Voltage-aware schedule pressure | Show that a voltage-style schedule policy wins on plateau accuracy under confirmation reruns, not only on isolated peaks. | Promote the policy from interesting schedule evidence to a stronger recipe candidate. | Active |
| Compact learnable schedule control | Show that a low-parameter learnable controller, such as the 3-angle tree, can match or beat the best fixed schedules without unstable drift or overflow. | Promote the controller from exploratory mechanism to validated schedule candidate. | Active |
| Edge representation promotion | Show matched-budget reruns that sign+mag + magnitude resample keeps its quality-per-edge advantage and justifies changing the current English candidate. | Promote a new edge format / mutation policy into the current recipe line instead of leaving sign+mag as evidence only. | Active |
| Decay resample promotion | Show that single-neuron decay resample in `[0.01, 0.5]` keeps winning over local perturbation across reruns and budgets. | Promote the resample mutation policy into the current recipe line. | Active |
| Low-theta / low-scale generalization | Re-run `INJ_SCALE=1.0` with low theta against the stronger current English recipe stack instead of the older baseline only. | Promote the low-scale line from older validated evidence into the current recipe discussion. | Active |

## Key Terms

<details>
<summary>Open key terms</summary>

**Current mainline**
What is actually shipped in code on `main`. If a public page and the code disagree about current behavior, the code wins.

**Validated finding**
An experiment-backed result that has not yet been promoted into the canonical code path.

**Experimental branch**
An active build target or design direction that is still under evaluation, not a live default.

**INSTNCT** /ˈɪnstɪŋkt/ ("instinct")
The current public architecture line for VRAXION: a self-wiring, gradient-free system where the learnable object is the evolving directed graph and its co-evolved neuron parameters.

**VRAXION** /vræk.ʃən/ ("VRAK-shun")
The project name. Rhymes with "traction."

**Artifacts (run bundle)**
The minimum files required to treat a run as evidence: `run_cmd.txt`, `env.json`, `metrics.json`, and `summary.md`.

**Fail gates**
The hard invalidation conditions for a run, such as OOM, NaN/Inf, step-time explosion, heartbeat stall, or VRAM guard breach.

**Engineering Protocol**
The run and evidence contract for VRAXION experiments: how runs are executed, validated, and promoted into public truth. See [Engineering Protocol](Engineering).

### Legacy Terms

**LCX (Latent Context Exchange)**
An earlier external-memory system from the Diamond Code era, preserved in `archive/diamond-code-era-20260322`, not part of the current INSTNCT public line.

**`v4`, `v22_ternary`, `v23_instnct_lm`**
Older local/archive line names that may still appear in notes, screenshots, or local workspaces. Treat them as historical context, not as active tracked public lines on `main`.

**Zoom gate / bottleneck projection / C19 activation / score margin**
Historical Diamond Code-era terms that still appear in older issues, notes, or screenshots. Treat them as legacy context, not as current INSTNCT defaults.

</details>

## Published Releases

- Current canonical public release: [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0)
- Next public milestone: preparation toward `v5.0.0 Public Beta`
- GitHub Releases: [VRAXION releases](https://github.com/VRAXION/VRAXION/releases)
- Public update issues: [public-update label](https://github.com/VRAXION/VRAXION/issues?q=label%3Apublic-update)

Older sprint bundles, prerelease notes, and retired page histories are now summarized through the timeline above instead of being maintained as separate public lookup pages.

## Read Next

- [VRAXION Home](Home)
- [INSTNCT Architecture](INSTNCT-Architecture)
- [Validated Findings](Validated-Findings)
- [Engineering Protocol](Engineering)
