# Validated Findings

This page is the public evidence board for VRAXION. Use it when the question is: which results are actually backed by evidence, and what is their current promotion status?

This is not the theory page and not the chronology page. Use [INSTNCT Architecture](INSTNCT-Architecture) for the implementation-facing surface, [Theory of Thought](Theory-of-Thought) for the framing, and [Timeline & Archive](Timeline-Archive) for the bug-fix and discovery chain.

## Board Snapshot

- **Current mainline reference point:** [`instnct/model/graph.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/model/graph.py) is still the canonical shipped code path on `main`, with nonnegative charge and compact co-evolved neuron controls.
- **Current recipe candidate on `main`:** [`instnct/recipes/train_english_1024n_18w.py`](https://github.com/VRAXION/VRAXION/blob/main/instnct/recipes/train_english_1024n_18w.py) currently carries the strongest public English recipe candidate.
- **Strongest schedule result so far:** voltage medium leak reached `22.11%` peak / `21.46%` plateau.
- **Best compact learnable control policy so far:** the 3-angle decision-tree schedule reached `20.05%` at `156` edges.
- **Best edge-representation quality result so far:** sign+mag + magnitude resample reached `18.69%` at `155` edges (`q=0.121`), but it is not promoted into the current recipe candidate or `graph.py` defaults.
- **Strongest current task-learning input result so far:** window=2 superposition reached `21.8%`, beating the `w=1` baseline by `+72%`.
- **Strongest current task-memory evaluation result so far:** word-pair log-likelihood eval reached `23.8%`, beating bigram cosine at `18.8%`.
- **Surface policy on `main`:** English remains the only first-class public lane; task-memory and GPU remain tracked only as secondary validation surfaces.

## Use This Page When

- you want the strongest evidence first
- you want to know which results are shipped, reproducible-but-unpromoted, or still active targets
- you need one page instead of issue archaeology

<details>
<summary>Status taxonomy</summary>

- **Current mainline** = already shipped in the active code path.
- **Validated finding** = backed by experiment, but not promoted into the shipped default.
- **Experimental branch** = active target or beta line, not current public default.

</details>

## Evidence Table

| Topic | Label | Result | Code status |
|---|---|---|---|
| Charge ReLU ([66ce511](https://github.com/VRAXION/VRAXION/commit/66ce511d58b71cecbd92adc04f307299b3fc414b)) | Current mainline | Replacing symmetric clip with nonnegative charge unlocked flip accepts and improved English eval by about `+6%` | Promoted into `graph.py` forward paths |
| Flip mutation ([#112](https://github.com/VRAXION/VRAXION/issues/112)) | Validated finding | `flip` beat float weight perturbation by `+1.89%` on English 1024n | Not promoted into `graph.py` defaults |
| Low theta + `INJ_SCALE=1.0` ([#113](https://github.com/VRAXION/VRAXION/issues/113)) | Validated finding | `scale=1.0 + theta=0.03` beat `scale=3.0 + theta=0.1` (`12.91%` vs `11.01%`) | Not promoted into `graph.py` defaults |
| 8 ticks + current English candidate schedule ([2b4de88](https://github.com/VRAXION/VRAXION/commit/2b4de887656d5061a944d7f85b0bb2a875f767e4), [36086a0](https://github.com/VRAXION/VRAXION/commit/36086a0a58b02dad3413f883fdfd7d153108ed66), [fdae6d6](https://github.com/VRAXION/VRAXION/commit/fdae6d6cd79a3554f23fbe94ab5412cea3e216d1)) | Validated finding | `8` ticks beat `6`, and the current candidate on `main` now uses the triangle-derived `2 add / 1 flip / 5 decay` schedule | Promoted into the current English recipe candidate on `main`, not into `graph.py` defaults |
| Decay resample mutation ([a5419e2](https://github.com/VRAXION/VRAXION/commit/a5419e22795af522afa2e2d8e292dd495f6c909f)) | Validated finding | Single-neuron resample in `[0.01, 0.5]` beat local decay perturbation and produced differentiated decay rates `[0.081-0.235]` | Not promoted into the current recipe or `graph.py` defaults |
| Voltage medium leak schedule ([b971613](https://github.com/VRAXION/VRAXION/commit/b971613550d881a7298690a2016339486e4c8244)) | Validated finding | Strongest schedule result so far: `22.11%` peak / `21.46%` plateau | Not promoted into the current recipe or `graph.py` defaults |
| Decision-tree schedule ([f7e6185](https://github.com/VRAXION/VRAXION/commit/f7e618511217d9b2905d93b30d7523a0be1fd79d)) | Validated finding | `20.05%` at `156` edges, with the best edge quality among the learnable schedule policies tested | Not promoted into the current recipe or `graph.py` defaults |
| Sign+mag + magnitude resample ([41f3622](https://github.com/VRAXION/VRAXION/commit/41f3622e654a79ffba0c95421b5e8a5c0f354364)) | Validated finding | Bool sign + uint8 magnitude with full magnitude resample reached `18.69%` at `155` edges (`q=0.121`), beating sign+mag free and delivering the best quality-per-edge result in the edge-format sweep without taking the best raw accuracy overall | Not promoted into the current recipe candidate or `graph.py` defaults |
| Window=2 input superposition ([48f2657](https://github.com/VRAXION/VRAXION/commit/48f26579fe882f5ae9e5eab4bbe1264963b4685a)) | Validated finding | `w=2` reached `21.8%`, beating `w=1` at `12.7%` and all wider tested windows on the current task-learning sweep | Not promoted into the current recipe or `graph.py` defaults |
| Word-pair log-likelihood eval ([48f2657](https://github.com/VRAXION/VRAXION/commit/48f26579fe882f5ae9e5eab4bbe1264963b4685a)) | Validated finding | `23.8%` on short associative-memory probes, beating bigram cosine at `18.8%` | Not part of the canonical mainline yet |
| Binary Mask ([0f9eba0](https://github.com/VRAXION/VRAXION/commit/0f9eba0a340f1a94165d21096054817d23f79038)) | Validated finding | Binary `{0, 1}` mask matches ternary accuracy (`86.5%`) because inhibition is handled by the input projection. Enables multiply-free forward pass (`3.4x` faster). | Promoted to `graph.py` multiply-free path |
| Hub-inhibitor architecture — FlyWire validation ([6823ce7](https://github.com/VRAXION/VRAXION/commit/6823ce7)) | Validated finding | 10% I neurons with 2x fan-out achieves 8/8 separation at H=64+; matches FlyWire 10.2% I ratio and 2x out-degree | Not promoted into `graph.py` defaults |
| Binary weight sufficiency — FlyWire validation ([bd90845](https://github.com/VRAXION/VRAXION/commit/bd90845)) | Validated finding | Binary edges match float at all tested scales; topology determines computation, not edge precision | Consistent with existing Binary Mask finding |
| Tick = diameter rule ([65f07be](https://github.com/VRAXION/VRAXION/commit/65f07be)) | Validated finding | Optimal ticks ≈ 1.0x network diameter; too few = trivial, too many = dead network. Diameter scales as log₂(N). | Current recipe uses 8 ticks (near-optimal for H=1024) |
| Context-dependent task learning ([48f2657](https://github.com/VRAXION/VRAXION/commit/48f26579fe882f5ae9e5eab4bbe1264963b4685a)) | Experimental branch | Current next build target: input-window injection, word-pair memory, and stronger evaluation for nontrivial tasks | Not part of the canonical mainline yet |
| V5 forward-pass mismatch fix | Validated finding | Recipe `train_english_1024n_18w.py` had a hardcoded v4.2 forward pass diverging from canonical `graph.py` (subtractive vs multiplicative decay, wrong C19 formula, missing hard reset). A/B smoke test confirmed: old vs new `max_diff=13.8`, new vs canonical are bit-identical. Recipe now delegates to `SelfWiringGraph.rollout_token()`. | Fix promoted into the recipe on `main`; test at `instnct/tests/test_recipe_canonical_ab.py` |
| Potential-Aware Fitness (Gemini proposal) | Validated finding | Adding `w * mean_target_logit` to fitness: standard (`14.1%`) > potential w=0.05 (`11.3%`) > potential w=0.10 (`8.3%`). False positives via 64-to-256 random projection. May work with direct 256 output. | Recipe at `instnct/recipes/ab_potential_fitness.py` |
| Zero-Theta Trap (cross-validated with Gemini) | Validated finding | `THETA_INIT=0.0` nullifies C19 Soft-Wave, blocking freq/rho learning. Independently confirmed by Claude (theta sweep) and Gemini (multiplicative analysis). Fix: learnable theta from 1.0 with full resample [0,16]. | Recipe fix pending promotion |
| Claude vs Gemini graph.py A/B | Validated finding | Same test: Claude (`14.1%`) > Gemini (`11.3%`). C19 clip and batch refractory are load-bearing. Gemini branch not merged. | `instnct/recipes/ab_claude_vs_gemini.py` |
| C edge port: 29.4x speedup | Validated finding | Pure integer C: 95K tokens/sec (vs Python 3.2K). 24KB footprint. Arduino-ready. ReLU controller int8 ported. | `instnct/edge/` |
| Control Neurons / Binary Toggles | Validated finding | Meta-learning mutation strategy fails: linear ctrl `15.8%`, binary toggles `14.9%` (never converged), all < fix schedule `22.4%`. | `test_control_neurons.py`, `test_binary_control.py` |
| CSR skip-inactive (Rust v5) | Validated finding | Lazy-built CSR index + skip zero-activation neurons: **8.7x** at H=256, **19x** at H=512, **4.8x** at H=4096. ~80% neurons silent per tick. Evaluation dropped from 85.6% of evolution loop time. Zero API change. | `instnct-core/src/network.rs`, `examples/csr_benchmark.rs` |
| Mutation A/B: topology > parameters (Rust v5) | Validated finding | Simple add/remove (70/30) scores 16.0/16 avg (5 seeds) on 16-token discrimination. Full 10-op schedule scores 15.6/16. Parameter mutations (theta, channel) waste eval budget on simple tasks. Topology is primary; parameters matter for harder tasks (language, multi-token). | `instnct-core/examples/evolve_ab_test.rs` |
| Binary activation cannot represent distributions (Rust v5) | Validated finding | Trigram cross-entropy loss on English: H=128, 2000 steps, SDR input, 117/128 neurons saturated. Loss stuck at uniform baseline (~3.258). Binary +1/-1/0 activation + Laplace smoothing = nearly uniform output. **Float output projection required** (H x out_dim matrix) for distributional readout. Consistent with Python finding: output benefits from dense random mixing. | `instnct-core/examples/evolve_language.rs` |
| Theta=0 saturates network (Rust v5) | Validated finding | theta=0 (relay init) at H=256: ALL inputs produce **identical** activation patterns (0/158 diff). Network is literally blind to input differences. theta=5 gives strong differentiation (56-72/158 act diff). theta=random[0,15] gives best charge diversity (89-105/158). | `instnct-core/examples/diagnose_patterns.rs` (removed) |
| Learnable int8 W beats fixed W (Rust v5) | Validated finding | Sequential next-char on 100MB Fineweb EDU corpus, H=256. Learnable int8 projection > fixed random W (+1.7pp). After projection rollback bugfix: 3-seed mean **16.7%**, spread **0.6pp** (seed 42: 17.0%, seed 123: 16.4%, seed 7: 16.8%). Near frequency baseline (16.9%), reproducible across seeds. int8 (255 values) sufficient for projection (Navigable Infinity confirmed). The earlier 9.6%/10.7pp result was caused by a rollback bug corrupting W on rejected mutations. | `instnct-core/examples/evolve_language.rs` |
| Stable multi-window seed audit (Rust v5, GPT Check 1) | Experimental branch | 24-seed audit using a local harness that mirrored `evolve_language.rs` but ranked seeds by a **5-window stable mean** instead of a single random 5K final score. Result: stable mean **14.2%**, range **6.2%-17.1%**, spread **10.9pp**. Component ablation showed projection and SDR seeds are secondary; the dominant drivers are the **init/mutation RNG** and the **eval-window RNG**. Implication: single-window scores can mis-rank seeds; use stable multi-window reranking before best-seed selection or breed. | Local GPT audit harness (`seed_sweep_audit`), based on current `instnct-core/examples/evolve_language.rs` logic |

Historical sweep carry-over, archived probes, and retired exploratory surfaces now live on [Timeline & Archive](Timeline-Archive) as chronology/context blocks rather than as active mainline doctrine.

<details>
<summary>Historical Context</summary>

The earlier `Proven Findings` page belonged to the Diamond Code / pre-INSTNCT era. It is no longer the active public evidence surface. Current evidence lives here, in `Validated Findings`.

- External memory was already established as load-bearing in the older architecture line.
- Routing-first / content-second learning appeared as a recurring pattern before the current INSTNCT work.
- Task difficulty had to match actual architectural capability; impossible tasks created false bottleneck diagnoses.
- Processing depth mattered more than simply widening the local context window.

Those historical findings are useful context, not current mainline claims.

</details>

## Read Next

- [VRAXION Home](Home)
- [INSTNCT Architecture](INSTNCT-Architecture)
- [Engineering Protocol](Engineering)
- [Timeline & Archive](Timeline-Archive)
- [README.md](https://github.com/VRAXION/VRAXION/blob/main/README.md)
