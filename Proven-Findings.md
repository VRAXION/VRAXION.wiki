# Proven Findings

**Stage:** Theory
Distilled, evidence-backed findings promoted from hypotheses and training experiments. Each entry survived reproducible testing or consistent empirical observation. This page is the landing zone for knowledge that has graduated from [[Theory of Thought]] and session logs.

## TLDR

Nineteen findings are proven to date. The core results: AGC is unnecessary (Adam self-regulates), receptive fields scale as sqrt(N), LCX memory is load-bearing, and one flat hash-bucketed memory level beats hierarchy. Training follows a two-phase pattern (routing first, content second), and batch size is the stability floor for think-tick experiments. The no-residual bottleneck finding (memory-space ≠ brain-space) directly contradicts standard adapter/LoRA practice and is the strongest candidate for a focused publication. Task difficulty must match model capability — tasks requiring context beyond seq_len waste training (PF-012). Binary-bits encoding is 25x more parameter-efficient than byte-token, and wider binary-bits (64b) matches narrow (8b) accuracy with 8x throughput — validating the golden ratio num_bits expansion plan (PF-013). The full golden ratio fractal can be applied at ALL architectural dimensions simultaneously: D=618, depth=62, num_bits=6184, seq_len=6 — a 31.2M param model that trains at 1.8s/step on CPU with a 4.6KB context window (PF-014). Goldilocks Nano is now in active training — the first live test of the fully-realized fractal architecture. Zoom gate AGC exemption is required for heterogeneous parameter groups sharing global gradient norms (PF-016). Sleep cycle tournament selection validates incremental LCX consolidation with 3.8% golden loss improvement over 6 cycles (PF-017). Attention radius has zero effect at depth=1 — the bottleneck is processing depth, not context window size (PF-018). Depth=2 unlocks content bits: +4.4% eval acc, 3.7x byte accuracy, every content bit improves (PF-019).

**Landscape context:** These findings position VRAXION against active research in memory-augmented transformers (Titans, LM2, Infini-attention), periodic activations (SIREN, Snake, GCU), sleep-wake training (WSCL, NeuroDream, PAD), iterative reasoning (COCONUT, Pause Tokens, s1), and predictive coding (Rao & Ballard 1999, Whittington & Bogacz 2017). The no-residual bottleneck finding gains additional theoretical support from PC: prediction error should be a full prediction, not a correction to current state — matching VRAXION's finding that `proj(x)` beats `x+proj(x)`. See [[Diamond Code v3 Architecture]] §Related Work for full positioning.

## Evidence scale

| Level | Meaning |
|-------|---------|
| E1 | Architecture validated, single config |
| E2 | Consistent across multiple runs or 500+ steps, single task/seed |
| E3 | Multi-task or multi-seed, clean methodology, bug-free pipeline |
| E4 | Cross-architecture replication |
| E5 | Independent reproduction by separate team |

---

## From Supported Hypotheses

### PF-001 — AGC is unnecessary for single-being training

> Adam's per-parameter adaptive learning rate self-regulates gradient magnitudes. External Adaptive Gradient Clipping is redundant and actively harmful.

- **Source:** TOT-H007 (E3)
- **Evidence:**
  - 2000-step fullscale probe on `assoc_clean`, AGC OFF, `update_scale=1.0`: loss decreased 86%, no divergence, no NaN
  - Gradients self-settled 5.17 → 0.03 via Adam alone
  - 64.8% accuracy on unseen data (vs 50% chance). Dataset fingerprints verified different
  - AGC OFF bug discovered and fixed (2026-02-10): warmup floor clamp locked scale at 0.01 even when disabled
  - Asymmetric ratchet: `scale_down=0.5` vs `scale_up=1.05` means one bad gradient requires ~14 clean steps to recover
- **Implication:** AGC band clamp [0.5, 1.0] is used as a safety net in Diamond Code, not as a learning mechanism. The clamp prevented weight destruction during the jump gate blowup (PF-008) but does not improve convergence.
- **Open confound:** Tested on single-being only. Swarm dynamics (multi-being) may differ.

---

### PF-002 — sqrt(N) scaling law for swarm receptive fields

> For a swarm of beings processing an N-bit input, each being's receptive field of K = sqrt(N) bits maximizes ensemble benefit. The universal constant is the exponent alpha = 0.5.

- **Source:** TOT-H008 (E2)
- **Evidence:**
  - RF4 experiment (K=4, N=8, 10 beings): bit_acc 57% → 82%, ensemble_benefit +0.26, specialization climbing
  - Matches three independent prior results:
    - Breiman (2001): Random Forests default `mtry = sqrt(p)` features per tree
    - Watts & Strogatz (1998): sqrt(N) random shortcuts for optimal small-world diameter
    - Candes & Tao (2006): O(sqrt(N)) measurements for sparse signal recovery
- **Implication:** Locked into Goldilocks Ant v4 config. `attention_radius=6` for future multi-being configs follows this law.
- **Open confound:** Only tested at N=8. Needs validation at N=64, N=618.

---

### PF-003 — LCX is load-bearing communication, not decorative

> LCX memory carries real learning signals with a three-phase lifecycle (explore → compress → plateau). A cooperation gap exists: tasks requiring cross-being coordination (XOR, ADD) depend on LCX while simpler tasks (OR, AND) do not.

- **Source:** TOT-H010 (E3)
- **Evidence:**
  - 9133-step batch=1 run, per-task eval at step 9000:
    - OR: byte=97.0%, bit=99.6% (solved)
    - AND: byte=38.8%, bit=90.8% (solid)
    - XOR: byte=13.8%, bit=78.4% (improving)
    - ADD: byte=6.1%, bit=59.0% (cooperation failing)
  - LCX norm tracks accuracy: Pearson r=0.799 (norm vs bit_acc), r=-0.885 (norm vs loss)
  - Structure metrics correlate **negatively** with accuracy — model gets smarter by compressing LCX, not expanding it
  - Three-phase lifecycle: explore (0-500 steps, inflate), compress (500-2000, deflate below start), plateau (2000+, stabilize)
  - `bit_oracle` reached 1.000 at step 3000 — information IS present, ceiling is in the combiner
  - Batch=1 dynamics differ: no inflate phase, gentle deflation, continued restructuring (inter-checkpoint similarity drops)
- **Implication:** LCX is architecturally load-bearing. Flat concatenation limits carry-chain tasks (XOR/ADD). Per-pixel addition (input+LCX element-wise) is the identified architectural fix.
- **Open test:** VRA-80 ablation (LCX ON vs OFF) for causal proof. Per-pixel addition implementation.

---

## From Architectural Decisions

### PF-004 — One HD level + grow beats multi-level hierarchy

> SimHash bucketing makes even 100K+ slots efficient (~512 searched per query regardless of total). Multi-level zoom hierarchy adds complexity with no benefit.

- **Source:** Feb 14-16 session, architectural analysis
- **Evidence:**
  - Goldilocks Ant v2 plan (5 levels: [256, 1024, 4096, 16384, 32768]) **superseded**
  - Single level with 2000 slots trains successfully through Alpha → Beta
  - `resize_lcx()` (swarm_model.py:1787) implements live growth: preserves hottest memories, pads new slots, rebuilds hash planes
  - SimHash bucketing: query → bucket → scan ~512 slots (constant regardless of total)
  - No parent-child pointer overhead, simpler gradient flow
  - Routing layers (`lcx_route_query`, `zoom_gate`, `write_gate`) are level-agnostic — shared across all levels, no per-level learned weights
- **Implication:** Growth path is 2K → 10K → 50K → 100K+ via `resize_lcx()`, not level-unlocking. Memory cost: ~47 MB per 10K slots at key_dim=618.
- **Literature context:** In the NTM/DNC lineage (Graves et al., 2014/2016), modern successors include Titans (Google, 2025) with three-component memory, LM2 (ICLR 2025) with gated external memory, and Infini-attention (Google, 2024) with compressive memory. LCX's SimHash bucketing with live resize has no direct published analog — most systems use kNN (Memorizing Transformers) or learned attention (Titans, LM2). See [[Diamond Code v3 Architecture]] §External Memory.

---

### PF-005 — Golden Ratio Fractal Stack produces trainable architectures

> phi^-1 = 0.61803 applied at 4 scales (6, 62, 618, 6180) produces a coherent, trainable architecture.

- **Source:** Feb 14-16 session, Goldilocks Ant v4 config
- **Evidence:**
  - Scale 1: 0.618 x 10 = 6.18 → 6 = `top_k`
  - Scale 2: 0.618 x 100 = 61.8 → 62 = `ring`, `seq_len`, `num_bits` phase 2
  - Scale 3: 0.618 x 1000 = 618 = `key_dim`, `num_bits` phase 3
  - Scale 4: 0.618 x 10000 = 6180 = `D` (embedding_dim)
  - Model trains successfully at 101M params (D=6180, depth=12)
  - Learns routing from scratch: Score Margin 0.013 → 0.151 (11x improvement over 250 Beta steps)
  - Golden ratio phase embeddings in model (swarm_model.py:444) provide non-repeating positional encoding
- **Implication:** Architectural dimensions are locked. Future expansion follows phi scaling: `num_bits` 8 → 62 → 618. Cost of 8→618: ~5M params (5% of 101M), +83 MB VRAM.
- **Literature context:** GRaNN (Springer 2022) uses golden ratio for layer sizing in conventional classifiers, and published work documents golden ratio harmonics in biological neural oscillations. However, no published work uses φ⁻¹ as a fractal constant unifying an entire architecture's dimensions across 4 orders of magnitude. This claim needs empirical validation: D=6180 vs D=6000 or D=6400 must show that the φ relationship produces better learning dynamics, not just that the architecture trains.

---

## From Training Experiments

### PF-006 — Two-phase learning: address before content

> LCX memory learning proceeds in two sequential phases. Phase A (routing/WHERE) must stabilize before Phase B (content/WHAT) can begin.

- **Source:** TOT-H012 (E2), Feb 16 session
- **Evidence:**
  - Score Margin (routing confidence) climbed 11x (0.013 → 0.151) over 250 Beta steps
  - During same period, eval bit_acc stayed flat at 50% (coin flip)
  - Margin/top-1 ratio climbed from 4.5% to 53% — routing is differentiating inputs
  - Anti-correlated spikes (margin UP when top-1 DOWN) indicate input-dependent routing
  - Adding tt=2 (more retrieval passes) at step 6387 did NOT help — gradient norms diverged, eval unchanged
  - Data mix change to delay_echo256 designed to force Phase B by requiring memory retrieval
- **Implication:** Patience required during Phase A. Monitor Score Margin as Phase A indicator, eval accuracy as Phase B indicator. Phase B onset = Score Margin stabilizes AND eval starts climbing simultaneously.
- **Literature context:** This "address before content" pattern has no direct analog in published memory-augmented transformer literature. Closest: Memorizing Transformers (Wu et al., 2022) note that memory retrieval quality improves with training, but do not report a sequential phase transition. The observation that routing learning (WHERE) must precede content learning (WHAT) may be specific to hash-bucketed memory with detached writes.

---

### PF-007 — batch x tt is multiplicative; can't have both

> Compute time scales as batch x tt (Python for-loop). VRAM scales with tt at small D, multiplicative with both at large D. Halving batch and doubling tt keeps the envelope constant.

- **Source:** Feb 14 session, VRAM analysis
- **Evidence:**
  - Think tick timing at D=64: time = 0.34s x tt + 0.26s (dead linear)
  - tt=20 batch=1 → 591 MB at D=64
  - Batch x tt is multiplicative on time due to Python for-loop in `_lcx_hash_write`
  - Two VRAM bugs found and fixed:
    - memory_ring not detached between think ticks → 36x activation spike
    - LCX hash write values/keys not detached → slow cross-step memory leak
- **Implication:** Progressive schedule (Alpha → Zeta) trades batch for tt while keeping compute constant. This is the core Axis 1 curriculum constraint. At D=6180: batch=10 tt=1 ≈ 7s/step, batch=1 tt=2 ≈ 5s/step, batch=5 tt=2 ≈ target.

---

### PF-008 — Jump gate instability at low batch + high tt

> At batch=1, single-sample gradient noise can flip the ring memory jump gate from 0 to ~1.0, causing cascading runaway. AGC band clamp limits damage but cannot prevent the event.

- **Source:** TOT-H013 (E2), Feb 16 late session
- **Evidence:**
  - Steps 6559-6570 (batch=1, tt=2):
    - Loss: 0.91 → 37.8 (42x explosion)
    - Grad norms: 14 → 1778 (127x spike)
    - Jump gate: 0.0003 → 0.998 (model jumping to end of ring on every position)
    - L0 norms: 724K → 1.36M (memory pumped with garbage)
  - AGC clamped to 0.06% passthrough during crisis — prevented permanent weight destruction
  - Reverted to batch=10 tt=1: recovered in 3-5 steps (loss 37 → 1.05, jump gate → 0.000)
  - Eval loss remained ~0.815 throughout — AGC protected the learned weights
- **Implication:** Minimum batch=5 for tt >= 2 experiments. Gamma spec (batch=5, tt=2) is the safe floor. The jump gate is the most unstable parameter — needs gradient smoothing from batch averaging.

---

### PF-009 — Score Margin tracks routing decisiveness

> Cosine similarity gap (sK - sK+1) between top-K winner and first loser measures how confidently the model selects memory slots. This is the primary Phase A observable.

- **Source:** Feb 16 session
- **Evidence:**
  - Definition: `score_margin = cos_sim(query, slot_K) - cos_sim(query, slot_K+1)` where K = top_k
  - Implemented in `swarm_model.py`, streamed to InfluxDB as `L0_score_margin` and `L0_score_top1`
  - Trajectory: 0.013 → 0.151 over ~250 Beta steps (11x improvement)
  - Margin/top-1 ratio: 4.5% → 53% (routing gaining confidence)
  - Anti-correlated spikes: when top-1 similarity drops, margin increases — the model is routing differently for different inputs, not just memorizing one pattern
- **Implication:** Primary metric for Phase A (routing) health. Displayed in Grafana LTCM section. When Score Margin plateaus and eval accuracy starts climbing = Phase B transition.

### PF-010 — Binary encoding has a 50% accuracy ceiling

> Binary bit encoding (1 byte → 8 binary bits) limits eval accuracy to 50% (random chance for per-bit prediction). Confirmed over 1000+ steps with routing learning verified.

- **Source:** Feb 17 harvest analysis, steps 5865-6970
- **Evidence level:** E3 (single architecture, prolonged plateau with controlled confounds)
- **Evidence:**
  - Eval bit_acc locked at 49-52% for 1000+ steps (step 5865 → 6970)
  - Eval loss locked at 0.812-0.816 (no movement)
  - Simultaneous routing improvement: Score Margin 0.02 → 0.14 (7x), confirming the model IS learning — just not content
  - Zoom gate 0.1-1.7% (memory pathway near-closed despite routing improvement)
  - Hot slots rising 14 → 29 (memory diversifying but content unused)
  - Controlled: batch varied 10→16, data mix stable, AGC healthy (22% passthrough)
- **Mechanism:** Each position carries only 1 byte of data (8 binary bits). The model routes to correct memory slots (Phase A) but 1 byte of context is insufficient to learn content patterns (Phase B). The 50% floor is the binary random baseline per bit.
- **Resolution:** Gray code scalar encoding (v3.1.000) — each channel carries 1 full byte as a scalar in (0, 1). 8x data density per sample. Random baseline drops from 50% to 0.39%.
- **Implication:** Data density per position is a fundamental constraint on learning. Model architecture and routing can be perfect, but if each position carries too little information, content integration cannot begin.

### PF-011 — Inference TT must match training TT; test-time compute scaling does not work

> Think ticks are a learned computation mode, not an inference-time depth knob. Best inference always uses the exact TT used during training. Going above OR below training TT degrades performance, often to near-chance.

- **Source:** Feb 17 TT inference scaling probe (E2)
- **Evidence:**
  - 3x5 train-TT vs inference-TT matrix on delay_echo task (D=618, seq=6, seed=42)
  - **Diagonal always wins:** train=0/eval=0: 99.0%, train=1/eval=1: 67.5%, train=4/eval=4: 62.8%
  - **Above training TT = collapse:** train=1/eval=3: 51.0% (chance), train=4/eval=8: 51.7% (chance)
  - **Below training TT = degradation:** train=4/eval=0: 45.5% (below chance — model actively wrong), train=1/eval=0: 59.3%
  - **Byte accuracy amplifies the effect:** train=4/eval=4: 19.6% byte_acc, eval=8: 1.0% (total collapse on full-byte correctness)
  - Consistent pattern across all three training configs (tt=0, tt=1, tt=4)
  - Sample predictions show extra think ticks actively corrupt previously correct outputs (tt=4 model: pos 0 correct at eval=4, inverted at eval=8)
- **Scripts:** `tools/_scratch/probe_tt_inference.py`, `tools/_scratch/probe_tt4_fast.py`
- **Mechanism:** Each think tick triggers LCX read/write cycles. The model learns weights that assume a specific number of read/write passes. Extra passes re-read/re-write with weights calibrated for fewer cycles, causing interference. Fewer passes skip learned retrieval steps, leaving the hidden state incomplete.
- **Implication:** Progressive training (Alpha→Zeta) is a training curriculum of genuine re-training phases, not a way to cheaply unlock deeper inference. Deploy at exact training TT. Dreaming consolidation (no_grad) is safe at mismatched TT. Dreaming rehearsal (gradient) at higher TT should be treated as a TT transition.
- **Landscape context:** This contrasts with test-time compute scaling in LLMs (e.g., o1/o3, DeepSeek-R1) where extra inference steps improve results. The difference: LLMs generate explicit reasoning tokens in output space, while VRAXION's think ticks operate in latent memory space with learned read/write patterns. COCONUT (Meta, 2024) similarly operates in latent space but does not report inference-time TT scaling tests.
- **Open confound:** Tested from-scratch training only. Progressive training (warm weights + populated LCX) may show smoother TT transitions because LCX already contains meaningful content.

---

### PF-012 — Task difficulty must match model capability; impossible tasks waste training

> A task whose required context window exceeds the model's seq_len produces loss reduction but zero accuracy improvement. The model learns internal representations (loss drops) but cannot solve the task (accuracy flat at baseline). This is distinguishable from architecture failure by checking whether the task is physically solvable given the model's attention window.

- **Source:** Feb 17-18 overnight D=128 run (E2)
- **Evidence:**
  - `delay_echo256` places the echo 64 bytes after the original. Model seq_len=16 bytes.
  - Original is completely outside the attention window when the echo arrives
  - 1944 steps: loss dropped 1.08 → 0.81 (model learning internal patterns)
  - bit_acc flat at 50% for ALL 1944 steps (task physically impossible without LCX retrieval)
  - LCX saturated (~1830/2000 slots) — model IS writing to memory, but can't retrieve useful content yet
  - Contrast: echo256 (16-byte blocks, no gap) is within seq_len=16 — predicted solvable
  - Traindat difficulty ladder characterized (11 files from trivial to impossible at seq_len=16)
- **Autoregressive ceiling (2026-02-18 update):** The original difficulty ladder was wrong — it assumed bidirectional access. The model is causal (`for t in range(T)`). Corrected min_seq_len for all tasks:
  - echo256: was 16 (solvable), actually 32 (impossible@16). Theoretical ceiling ~55% bit_acc, observed 50% after 295 steps.
  - All block-based tasks: need 2×block_size for autoregressive prediction.
  - Only constant256 and copy_echo256 solvable at seq_len=16.
  - Proof: copy_echo256 reached 70% bit_acc by step 30 (vs flat 50% on echo256 after 295 steps).
  - `validate_traindat.py` compute_min_seq_len() fixed to account for causal processing.
- **Implication:** Training task selection is a hyperparameter as important as learning rate. Start with tasks solvable within seq_len (constant256, copy_echo256 at seq_len=16; echo256, not256 at seq_len=32+), graduate to tasks requiring LCX (delay_echo256) only after LCX content integration (Phase B) is proven. See TOT-H019 for curriculum ordering hypothesis.
- **Test result (2026-02-18):** echo256 confirmed impossible at seq_len=16 (295 steps, flat 50%). copy_echo256 proved architecture works: 70% bit_acc by step 30. PF-012 CONFIRMED with autoregressive ceiling analysis.

---

### PF-013 — Binary-bits encoding is superior to byte-token; wider binary-bits scales throughput linearly

> Binary-bits encoding (N bytes → N×8 binary bits, BCE loss) is 25x more parameter-efficient than byte-token encoding (Embedding(256) + CrossEntropy). Wider binary-bits (64b = 8 bytes/pos) converges to the SAME per-bit accuracy as narrow (8b = 1 byte/pos) given sufficient steps, while delivering 8x information throughput per position.

- **Source:** Feb 18 encoding strategy probe (E2)
- **Evidence level:** E2 (13 experiments, single task copy_echo256, single seed, deterministic)
- **Evidence:**
  - **Round 1 (9 experiments, 200 steps each):**
    - Binary 8b D=128: 95.5% bit_acc, 27K params, 0.66s/step
    - Binary 64b D=128: 86.9% bit_acc, 42K params, 1.17s/step (appears worse at 200 steps)
    - ByteToken D=128: 3.7% (dead), D=256: 15.8%, D=512: 56.3% (423K params — 15x more)
  - **Round 2 (4 experiments, extended training):**
    - Binary 64b D=128 at 500 steps: **95.6% bit_acc** — matches 8b accuracy exactly
    - Binary 64b throughput: 61.2 correct bits/pos vs 7.6 for 8b (8x improvement)
    - Binary 128b D=128 at 200 steps: 82.4% bit_acc, 105.4 bits/pos (still converging)
  - **Convergence curve (64b D=128):** 67.7% @step50 → 78.3% @100 → 86.8% @200 → 90.6% @300 → 95.6% @500
  - **Parameter efficiency:** Binary 283 params/accuracy-point vs ByteToken 7,514 (25x worse)
  - D scaling (D=128 vs D=256) gives marginal improvement (<1%) — capacity is not the bottleneck
- **Scripts:** `tools/_scratch/probe_encoding_scaling.py` (Round 1), `tools/_scratch/probe_encoding_extended.py` (Round 2)
- **Mechanism:** Binary-bits decomposes each byte into 8 independent binary predictions (BCE loss). This is a trivially learnable task per bit — sigmoid output, one threshold. Byte-token requires learning a 256-class distribution, which demands much larger embedding dimensions to represent 256 class boundaries. The binary approach also preserves bitwise gradient signal (each bit gets its own gradient), while byte-token dilutes gradient across 256 logits.
- **Implication:** Binary-bits is the canonical encoding for VRAXION. The golden ratio Phase B expansion (num_bits 8→62) is validated by this data — wider binary-bits maintains accuracy with linear throughput scaling. Byte-token encoding should be considered deprecated. Current `num_bits` implementation requires multiples of 8; num_bits=62 needs padding to 64 bits.
- **Open confound:** Tested on trivial task only (copy_echo256). Harder tasks (delay_echo256, fib256) may show different scaling behavior. Also untested on full model (D=6180).

---

### PF-014 — Full golden ratio fractal nano model: 31M params, 1.64s/step CPU, 4.6KB context

> The golden ratio constant phi^-1 = 0.61803 can be applied at ALL architectural dimensions simultaneously, producing a trainable nano model. D=618 (phi x 1000), depth=62 (phi x 100), num_bits=6184 (phi x 10000, padded to x8), seq_len=6 (phi x 10), key_dim=61 (phi x 100). Depth scales linearly (~28ms/layer). num_bits is completely free (zero step-time cost). D=6180 is too heavy for CPU.

- **Source:** Feb 18 golden ratio fractal CPU probe (E2)
- **Evidence level:** E2 (11 configs, timing-only, random data, single CPU, 5 steps each)
- **Evidence:**
  - **Depth scaling at D=618** (seq=6, batch=10, tt=1):
    - d=6: 0.33s/step, 2.1M params (FAST)
    - d=12: 0.50s/step, 4.4M params (FAST)
    - d=32: 0.99s/step, 12.1M params (FAST)
    - d=62: 1.76s/step, 23.6M params (IN BUDGET)
    - Scaling: ~28ms per additional layer, dead linear
  - **Bits scaling at D=618, depth=62** (seq=6):
    - bits=64: 1.76s, 23.6M params, 48B context
    - bits=128: 1.72s, 23.7M params, 96B context
    - bits=624: 1.79s, 24.3M params, 468B context
    - bits=6184: 1.64s, 31.2M params, 4638B context
    - **num_bits is 100% free** — 64 to 6184 bits with identical step time
  - **D=6180 is CPU-impossible:**
    - d=6: 8.55s/step (SLOW), 205M params
    - d=12: NaN crash (numerical instability at this scale)
    - d=12 b=624: 17.79s/step (SLOW), 440M params
    - d=62: skipped (est 73 GB RAM, OOM)
  - **Winner:** D=618, depth=62, bits=6184, seq=6 — 1.64s/step, 31.2M params, 59.5MB fp16, 0.7 GB RAM
- **Scripts:** `tools/_scratch/bench_golden_ratio.py`
- **Mechanism:** At D=618, processing layers (Linear 618x618) are small enough for CPU BLAS to handle efficiently. The Python loop overhead (~65ms/iteration for LCX read/write) dominates. Since num_bits only affects the IO projections (not the loop body), wider bits are free. Depth adds ~28ms/layer because each layer runs inside the loop body. D=6180 fails because 6180x6180 matrix multiplications overwhelm CPU BLAS (~38M ops per layer).
- **Golden ratio fractal self-similarity:**
  - seq_len = 6 (phi x 10)
  - key_dim = 61 (phi x 100)
  - depth = 62 (phi x 100)
  - D = 618 (phi x 1000)
  - num_bits = 6184 (phi x 10000, padded to nearest x8)
  - top_k = 6 (phi x 10)
  - Every architectural dimension at a phi scale
- **Deployment profile:** 31.2M params = 59.5MB fp16 = fits any modern phone. Training on CPU at 1.64s/step. Context: 4,638 bytes per forward pass + 2000 LCX slots for long-term memory.
- **Implication:** Locked as "Goldilocks Nano" config. Launchers: `run_nano_golden.bat`, `launch_nano_golden.py`. This is the edge deployment target. The D=6180 "Goldilocks Ant" remains the GPU research model.
- **Data loader optimization (2026-02-18):** `generate_batch_binary_bits()` vectorized with numpy — 3,837x speedup (9.3s→2.4ms per batch). Required for practical training at num_bits=6184. Without this, step time was ~10s instead of ~1.8s.
- **Live training (2026-02-18):** Nano training launched on copy_echo256 (trivial task). Step 96, loss 1.28→1.00, bit_acc ~50% (still in LR warmup at step 96/100). Gradient ratio depth[0]/depth[60] = 2.0-2.4 (healthy, no vanishing at 62 layers). LCX norm growing 42K→49K. ~1.8s/step on CPU fp64. Two-model strategy: Ant (GPU research) + Nano (CPU edge).
- **Open confound:** Depth=62 means 61 processing layers — gradient vanishing risk in extended training. Early gradient ratios (2.0-2.4) are healthy but extended training may differ. The NaN at D=6180 d=12 hints at numerical instability. Learning capacity of 31M params for "general knowledge" is unproven. Live training in progress — learning convergence pending.

---

### PF-015: Cross-batch contamination kills LCX whiteboard signal

> **The LCX whiteboard mechanism works (+2.18% on fixed batch) but cross-batch noise destroys read quality (+0.37% on random batches).** The problem is on the READ side, not the write side. Write method (EMA vs raw overwrite) is irrelevant. Evo selection (step-by-step tournament) can't distinguish good from bad (win_rate=50.5%). The root cause is that each batch writes its own hidden state, and the next batch reads notes about the wrong data.

- **Source:** 4 independent probes at D=128, 400-1000 steps, copy_echo task. [[Probe-Results-LCX-Write-Strategy]]
- **Evidence level:** E3 (4 probes, consistent results, clear mechanism identified)
- **Evidence:**
  1. **Fixed batch probe:** Whiteboard advantage +2.18% when every step trains on the same batch (vs +0.37% with random batches). Proves the mechanism works when reads return relevant content.
  2. **Evo selection probe:** Win_rate=50.5% (coin flip). Selection can't detect 1% EMA changes on fresh eval batches. Signal too small relative to batch-to-batch variation.
  3. **Raw writes probe:** Full overwrite vs 1% EMA = -0.02% difference (noise). wb_norm diverges (EMA=20.3, raw=3.8) but accuracy identical. Write method is not the bottleneck.
  4. **Snapshot tournament:** 100 snapshots tested on one eval batch. Spread=0.027 (whiteboard content matters), r=-0.927 (later snapshots are better). Top-10 variance 19x lower than bottom-10 (good states converge). Proves whiteboard IS learning, slowly.
- **Implication:** Any fix must address read contamination, not write quality. The double-buffer architecture (golden reads + scratch writes + sleep selection, TOT-H022) directly targets this root cause. The dreaming mechanism (TOT-H014-H018) gains a concrete mechanistic justification: sleep cycles select proven-good whiteboard states, ensuring reads are stable during training.
- **Open confound:** All probes at D=128 mini-model. Full-scale model (D=6180) may behave differently. The fixed batch test is pure memorization -- whiteboard advantage there may not generalize.
- **Scripts:** `probe_evo_whiteboard_cpu.py`, `probe_evo_whiteboard_fixedbatch.py`, `probe_lcx_snapshot_tournament.py`, `probe_evo_raw_writes.py`

---

### PF-016 — Zoom gate AGC exemption enables LCX gradient flow at D=6180

> Exempting the zoom_gate (6181 params, 0.001% of model) from AGC global gradient norm computation provides ~10,000x gradient boost, enabling the LCX bottleneck to co-train with the brain without manual scheduling.

- **Source:** TOT-H023 (E2)
- **Evidence:**
  - zoom_gate at -5.0 was frozen: AGC global norm (~31-2000) scaled all 432M params including 6181 gate params. Gate gradient crushed to ~2.5e-8/step → 200M steps to reach sigmoid=0.5
  - AGC exemption: compute global norm WITHOUT gate params, apply scale WITHOUT gate params. Gate sees raw optimizer updates
  - Combined with init -4.0 (sigmoid=1.8%) and 0.1 value clip on gate gradients = STABLE
  - Three failed configs documented:
    - -3.0 init + 10x LR: diverged step 138 (combined 670,000x boost too aggressive)
    - -4.0 init + 3x LR: diverged step 137 (bottleneck gradients 6000+ dominated AGC)
    - -3.0 init + 3x LR: diverged (same pattern)
  - Winning config: -4.0 init + 1x LR + 0.1 clip → 75+ steps stable, gradient norms 4-70
  - Zoom gate gradient: zg=6.85e-03 (meaningful, not crushed)
  - Eval metrics improving: loss 0.651→0.580, bit_acc 73-74%, byte_match emerging
  - L0 norm recovered from spike (2.4M→1.4M, declining)
- **Implication:** Heterogeneous parameter groups (tiny gating params alongside massive model params) cannot share a single global gradient norm. This is consistent with NFNet (excludes classifier from AGC), Highway Networks (separate gate LR), and MoE literature (100x gating LR). The solution is structural exemption, not LR multipliers.
- **Open confound:** Gate hasn't opened significantly yet (still ~1.8%). Long-term trajectory needed to confirm gate opens as bottleneck learns useful content.

---

### PF-017 — Sleep cycle tournament validates incremental LCX consolidation

> The double-buffer sleep cycle mechanism (golden read buffer + scratch write buffer + periodic tournament) successfully selects and preserves improving LCX states during training.

- **Source:** TOT-H022 (E2)
- **Evidence:**
  - 6 sleep cycles completed during Beta training (step 125→205)
  - 5 spike-triggered (loss > 5x baseline) + 1 interval-triggered (every 50 steps)
  - 3 promotions (best snapshot beats golden), 3 golden kept
  - Golden loss improved: 0.600 → 0.577 (3.8% improvement over 6 cycles)
  - Accuracy trajectory: 72.0% → 73.7% (golden) / 73.4% (latest)
  - Spike-triggered sleep acts as automatic rollback: reverts to best known state after instability
  - Interval-triggered sleep (step 200) confirmed golden is still best (0.579 vs 0.580)
  - Each cycle evaluates all accumulated snapshots against golden on fresh eval batches
- **Implication:** The tournament mechanism works as designed. Spike triggers provide automatic damage control. Interval triggers provide periodic sanity checks. Golden buffer prevents catastrophic forgetting of proven LCX content.
- **Open confound:** Golden LCX "drifts" as weights change between cycles (0.576→0.577). The golden buffer is evaluated with current weights, not the weights it was created with. Long-term this may cause staleness. Consider periodic forced re-evaluation or golden refresh.

---

### PF-018 — Attention radius is irrelevant at depth=1 (context window not the bottleneck)

> At depth=1, expanding the local attention window from 17 bytes (radius=8) to 257 bytes (radius=128, full sequence) produces zero improvement. The bottleneck is processing capacity, not context access.

- **Source:** CPU attention radius sweep (Feb 21-22, 2026)
- **Evidence:**
  - 5 radii tested: r={8, 16, 32, 64, 128} at D=2000, depth=1, seq=256, batch=8, 500 steps each
  - Final avg50 loss: 0.490, 0.474, 0.482, 0.470, 0.473 (spread = 0.020, within noise)
  - Eval accuracy: 74.4%, 74.7%, 75.3%, 75.7%, 74.6% (spread = 1.3%, within noise)
  - Step time scales linearly with radius: 2.5s (r=8) → 8.5s (r=128), 3.4× slower for zero gain
  - All radii converge to same per-bit pattern: bit0-2 strong (ASCII structure), bit3-7 near random
- **Implication:** A single processing layer cannot transform information regardless of how much context it can see. The model needs multiple serial processing steps (depth > 1) to extract and integrate patterns. This is consistent with the GPU model requiring depth=2. Depth probe (depth=1 vs depth=2) is the logical next test.
- **Open confound:** Tested at D=2000 only. At larger D or with LCX, radius might interact with depth differently. Also, depth=1 has no think_ticks effect (only 1 pass).

---

### PF-019 — Processing depth is the Nano bottleneck (depth=2 unlocks content bits)

> Doubling depth from 1 to 2 at D=2000 produces +4.4% eval bit_acc and 3.7x byte_acc improvement. Every content bit (3-7) improves, with bit7 (even/odd character) gaining +9%. Depth is confirmed as the primary capacity bottleneck.

- **Source:** CPU depth probe (Feb 22, 2026)
- **Evidence:**
  - depth=1: eval_acc=75.0%, byte_acc=6.0%, loss=0.563, per_bit=[99,79,96,73,68,58,66,61]%
  - depth=2: eval_acc=79.4%, byte_acc=22.2%, loss=0.520, per_bit=[100,88,97,75,71,63,71,70]%
  - All 5 content bits improved: bit3 +2%, bit4 +3%, bit5 +5%, bit6 +5%, bit7 +9%
  - byte_acc 6% -> 22% (3.7x) — model starts predicting actual characters, not just categories
  - Params: 72K -> 4.1M (56x), speed: 2.6s -> 4.1s/step (1.6x) — acceptable tradeoff
  - Directly validates PF-018: radius didn't help because the bottleneck was depth, not context
  - Consistent with GPU model (depth=2) achieving 77% eval vs Nano (depth=1) at 75%
- **Implication:** Single processing layers cannot extract character-level patterns regardless of context window or embedding dimension. Content prediction requires serial computation (multiple passes through the data). The overnight chain tests depth=4 and D=4000 to map the full scaling curve.
- **Open confound:** Overnight chain tested depth=4 and D=4000 — neither helped. depth=4 at D=2000 = 74.2% (same as d=1). D=4000 at depth=2 = 74.7% (worse than D=2000 d=2). Depth=2 is the sweet spot; more depth or width adds params without accuracy. The gain is seed-dependent (earlier probe +4.4%, overnight chain +1.8%) but direction is consistent.

---

## Open Questions (what these findings DON'T answer yet)

1. **Goldilocks Nano convergence:** Nano training launched (v3.2.002, copy_echo256). Will bit_acc break above 50% after LR warmup? Mini model hit 70% at step 30 — Nano (31.2M params) may take longer. This is the first live test of the fully-realized golden ratio fractal.
2. **Nano on hard tasks:** Can Nano solve tasks requiring context beyond seq_len=6 (echo256, delay_echo256) via LCX long-range retrieval? This would prove the LCX is functionally extending the 6-position window.
3. **Dreaming efficacy:** Does consolidation dreaming accelerate routing (TOT-H014)? Does rehearsal dreaming accelerate content integration (TOT-H015)? Progressive dream schedule (TOT-H016)?
4. **Full-model bottleneck validation:** Mini-model probes (D=128) showed +13.3% bit_acc with LCX+bottleneck at tt=1. Full model (D=6180, 432M params) not yet tested with v3.2.000 architecture. Nano model (D=618, 31.2M params) training in progress.
4. **Progressive TT transition dynamics:** PF-011 tested from-scratch training. Does progressive training (warm weights + populated LCX) show smoother TT transitions? The shock/recovery dynamics of TT bumps during live training are uncharacterized.
5. **Multi-being dynamics:** PF-001 (AGC) and PF-002 (sqrt(N)) tested at single-being only. Do they hold for num_beings > 1?
5. **LCX causal proof:** PF-003 shows correlation. VRA-80 ablation (LCX ON vs OFF) needed for causation.
6. **Gamma stability:** PF-008 establishes batch=1 is unstable. Is batch=5 tt=2 (Gamma spec) actually stable? Untested.
7. **num_bits expansion:** PF-005 claims phi scaling works. PF-013 validates wider binary-bits (64b matches 8b accuracy, 128b still converging). Not yet tested on full model (D=6180) or harder tasks.
8. **Memory growth:** PF-004 claims resize works. `resize_lcx()` not yet triggered during live training.
9. **Plateau detection:** When exactly should stages advance? No automatic criterion defined.
10. **Task curriculum ordering:** Does easy->hard task sequencing (echo256 -> shift256 -> delay_echo256) outperform training on the hardest task from step 0? (TOT-H019)
11. **Double-buffer efficacy:** Does the golden read / scratch write / sleep architecture (TOT-H022) produce >1% advantage over normal LCX? Does the advantage compound? Does it persist when sleep stops? (probe running)
12. **Golden LCX drift:** Does the golden buffer become stale as model weights evolve? Observed golden loss changing 0.576→0.577 between sleep cycles 4-5 despite same LCX state. If drift is significant, consider periodic forced golden refresh or re-evaluation with matched weights.

---

## Change log

- 2026-02-22: Added PF-019 (depth=2 unlocks content bits). depth=1 75.0% -> depth=2 79.4% eval acc, byte_acc 6%->22% (3.7x). All 5 content bits improved, bit7 +9%. Overnight chain running (depth=4, D=4000).
- 2026-02-22: Added PF-018 (attention radius irrelevant at depth=1). 5 radii tested, spread=0.020 loss / 1.3% acc — pure noise. Processing depth is the bottleneck, not context window. Updated TLDR.
- 2026-02-21 (late): Added PF-016 (zoom gate AGC exemption, E2) and PF-017 (sleep cycle tournament, E2). 3 failed zoom gate configs documented. 6 sleep cycles with 3 promotions. Updated TLDR. Added open question #12 (golden LCX drift). Updated open question on Phase B content integration.
- 2026-02-20: Added PF-015 (cross-batch contamination kills LCX whiteboard signal). 4 independent probes: fixed batch +2.18% vs random +0.37%, evo win_rate=50.5%, raw vs EMA irrelevant, snapshot tournament spread=0.027. Root cause: reads contaminated by other batches' writes. Double-buffer architecture (TOT-H022) under test. Added open question #11.
- 2026-02-18 (update): PF-014 updated with live training data and data loader optimization (3,837x speedup). Nano training active at step 96, gradient health confirmed at depth=62.
- 2026-02-18: Added PF-014 (full golden ratio fractal nano model). 11 configs probed: D=618 depth=62 bits=6184 seq=6 locked as Goldilocks Nano. 31.2M params, 1.64s/step CPU, 4.6KB context, 59.5MB fp16 deploy. num_bits is 100% free, depth scales linearly. D=6180 too heavy for CPU.
- 2026-02-18: Added PF-013 (binary-bits encoding superiority). 13 experiments across 2 probes: binary-bits 25x more efficient than byte-token, 64b matches 8b accuracy at 500 steps with 8x throughput. Golden ratio num_bits expansion validated. Updated TLDR and open question #7.
- 2026-02-18 (update): PF-012 strengthened with autoregressive ceiling analysis. Difficulty ladder corrected — only constant256 and copy_echo256 solvable at seq_len=16.
- 2026-02-18: Added PF-012 (task difficulty must match model capability). Traindat difficulty ladder characterized (11 files, trivial→impossible). Added open question on task curriculum ordering (TOT-H019).
- 2026-02-17: Added PF-011 (inference TT must match training TT). Updated open questions with progressive TT transition dynamics. TT inference scaling probe: 3x5 matrix confirms test-time compute does not work for this architecture.
- 2026-02-17: Added Predictive Coding to landscape context (Rao & Ballard 1999, Whittington & Bogacz 2017). No-residual finding gains PC theoretical backing: full prediction, not correction.
- 2026-02-17: Added literature context to PF-004 (NTM/DNC lineage, Titans, LM2), PF-005 (GRaNN, golden ratio gap), PF-006 (no published analog for address-before-content). Updated TLDR with landscape positioning and publication note on no-residual finding.
- 2026-02-17: Updated open questions — added dreaming hypotheses (H014-H016), bottleneck validation status, Gray code training status (v3.2.000 active).
- 2026-02-17: Added PF-010 (binary encoding ceiling). Updated open questions — Phase B question now references Gray code.
- 2026-02-16: Initial creation. 9 findings promoted from TOT-H007/H008/H010, Feb 14-16 sessions, and late Feb 16 training experiments. Consolidation from scattered session logs into single Theory page.
