# Probe Archive v3

> **Hidden raw archive page.** Preserved for source lookup and historical probe detail. Canon replacements: [Timeline & Archive](Timeline-Archive), [Validated Findings](Validated-Findings), and [Engineering Protocol](Engineering).

> **Purpose:** Knowledge preservation from 30+ research probes and legacy analysis scripts, extracted ahead of the v3.3.000 codebase consolidation. All probe scripts moved to `tools/_archive/probes_v3/` (local, .gitignored). This page is the permanent record.

---

## Table of Contents

1. [Bottleneck Architecture Probes (Levers 1-10)](#bottleneck-architecture-probes)
2. [Encoding & Scaling Probes](#encoding--scaling-probes)
3. [GPU Timing & VRAM Benchmarks](#gpu-timing--vram-benchmarks)
4. [Legacy Analysis: Ablation Study](#legacy-ablation-study-addition-architecture)
5. [Legacy Analysis: Ring Memory Addition Failure](#legacy-ring-memory-addition-failure-analysis)
6. [Legacy Analysis: Hard Discrete Jumps](#legacy-hard-discrete-jumps-implementation)
7. [Legacy Analysis: Minimal Multi-Task Model](#legacy-minimal-multi-task-model)
8. [Legacy Analysis: Mobius Helix Comparison](#legacy-mobius-helix-comparison)
9. [Pre-Beta 4096D Harvest Report](#pre-beta-4096d-harvest-report)

---

## Bottleneck Architecture Probes

All probes ran 2026-02-17. Results promoted to [[Proven Findings]] and CLAUDE.md. All 10 levers locked as v3.2.000.

### Lever 1: Bottleneck Dimension (`probe_lcx_bottleneck.py`)

**Question:** What squeeze ratio for the LCX read bottleneck?

| Dimension | Ratio (D/dim) | Acc@10 steps | Learning Speed | Verdict |
|-----------|---------------|--------------|----------------|---------|
| 0 (none) | - | 50.0% | - | Baseline |
| 64 | 96:1 | 78.2% | Fast | Too aggressive |
| 256 | 24:1 | 82.1% | Fast | Good |
| **618** | **10:1** | **84.4%** | **Fastest** | **LOCKED** |
| 902 | 6.8:1 | 83.5% | Fast | Diminishing |
| 1459 | 4.2:1 | 82.0% | Medium | Too wide |
| 2360 | 2.6:1 | 80.1% | Slow | Inefficient |
| 3819 | 1.6:1 | 78.6% | Slow | Near pass-through |

**Finding:** 10:1 squeeze (dim=618) gives best early learning. Golden ratio dimension.

### Lever 2+3: Architecture & Activation (`probe_lcx_layers.py`, `probe_bn_architecture.py`)

**Question:** How many bottleneck layers? What activation?

| Architecture | Bit@100 | Bit@500 | BN Params | Verdict |
|-------------|---------|---------|-----------|---------|
| noBN (raw add) | 85.2% | 94.0% | 0 | Baseline |
| 1x618 (D->618->D) | 94.6% | 97.8% | ~4K | Good |
| **2x618 (D->618->618->D)** | **95.5%** | **98.5%** | **~5K** | **LOCKED** |
| 3x618 | 96.7% | 98.2% | ~6K | Diminishing |
| Hourglass (D->618->62) | 94.2% | 97.5% | ~5K | Nested squeeze hurts |
| Wide (D->1236->D) | 97.7% | 98.4% | ~8K | Best but 2x params |

**Activation comparison** (`probe_activation_minimodel.py`, `probe_full_pipeline.py`):

| Processing | BN | Bit@100 | Verdict |
|-----------|-----|---------|---------|
| GELU | none | 86.1% | Old default |
| C19 | none | 85.2% | C19 alone hurts |
| GELU | GELU | 91.0% | |
| GELU | C19 | 93.4% | |
| C19 | GELU | 92.1% | |
| **C19** | **C19** | **94.6%** | **LOCKED** |

**Locked design:** `LCX_read [D] -> Lin(D->618) -> C19 -> Lin(618->618) -> C19 -> Lin(618->D) x zoom_gate -> + hidden`

### Levers 4-10 (`probe_lever4_7_8.py`, `probe_lever6_9.py`)

| Lever | Options Tested | Winner | Delta vs Runner-up |
|-------|---------------|--------|-------------------|
| 4 Placement | both / input-only / think-only | **Both** | +4.2% vs input-only |
| 5 Read/Write | read-only / both | **Read-only** | Writes are detached (no gradient) |
| 6 Zoom gate init | -2.0 / -1.0 / -0.5 / 0.0 | **0.0** | Gate rises 0.50->0.60 (model opens it) |
| 7 Init | kaiming / xavier / zero-last / orthogonal | **Orthogonal** | +0.8% vs kaiming |
| 8 Normalization | none / LN-before / LN-after | **None** | LN-before -0.4%, LN-after -2.4% |
| 9 Residual | proj(x) / x+proj(x) | **No residual** | x+proj(x) kills learning (-9.4%) |
| 10 Shared/per-tick | shared / per-tick | **Shared** | Moot at tt=1 |

### GPU Validation (`test_c19_bottleneck.py`, `test_c19_bn_mini.py`)

**Full model smoke test** (D=6180, 432M params, batch=1, 50 steps):
- VRAM: 8.14 GB peak (all tt values) -- fits RTX 4070 Ti SUPER
- Step time: tt=1 5.3s, tt=2 8.0s, tt=3 9.8s, tt=4 12.2s (+2.3s/tt)

**Mini model learning proof** (D=128, 60K params, batch=32, 200 steps):

| tt | LCX | Tail Bit Acc | vs Baseline |
|----|-----|-------------|-------------|
| 0 | OFF | 58.2% | --- |
| **1** | **ON** | **71.6%** | **+13.3%** |
| 2 | ON | 52.4% | -5.8% |
| 3 | ON | 51.4% | -6.9% |
| 4 | ON | 50.3% | -8.0% |

**Key insight:** Higher tt hurts from random init (reading garbage multiple times amplifies confusion). Validates progressive training: tt=1 first, increase only after LCX content meaningful.

---

## Encoding & Scaling Probes

### Binary-Bits vs Byte-Token (`probe_encoding_scaling.py`, `probe_encoding_extended.py`)

**Question:** What encoding for the edge model? Date: 2026-02-18.

| Encoding | D | Steps | Bit Acc | Params | s/step |
|----------|---|-------|---------|--------|--------|
| binary 8b | 128 | 200 | 95.5% | 27K | 0.66s |
| binary 64b | 128 | 200 | 86.9% | 42K | 1.17s |
| binary 64b | 128 | 500 | 95.6% | 42K | 1.17s |
| binary 128b | 128 | 200 | 82.4% | 57K | 1.77s |
| bytetoken | 128 | 200 | 3.7% | 94K | 0.43s |
| bytetoken | 256 | 200 | 15.8% | 263K | 1.28s |
| bytetoken | 512 | 200 | 56.3% | 423K | 3.56s |

**Finding (PF-013):** Binary-bits 25x more parameter-efficient. Width scales linearly (64b matches 8b given time). -> [[Proven Findings]]

### Golden Ratio CPU Benchmark (`bench_golden_ratio.py`)

**Depth scaling at D=618:**

| depth | s/step | params | verdict |
|-------|--------|--------|---------|
| 6 | 0.33s | 2.1M | too shallow |
| 12 | 0.50s | 4.4M | fast |
| 32 | 0.99s | 12.1M | fast |
| **62** | **1.76s** | **23.6M** | **IN BUDGET** |
| 124 | 3.37s | 47.2M | over budget |

**num_bits scaling at D=618, depth=62:** num_bits 64->6184 with identical step time. **100% free.** -> PF-014.

### Seq_len Sweep (`probe_seqlen.py`)

**Question:** Does shorter sequence kill learning? D=618, tt=1, delay_echo task.

Configs tested: seq_len = [6, 8, 12, 16, 32, 62]. Results depend on task -- at seq_len=6, only copy_echo256 and constant256 are solvable by direct attention (see PF-012 autoregressive ceiling).

### fp64 vs bf16 (`probe_fp64_vs_fp32.py`)

**Question:** Precision impact at D=128? Same seed=42, 200 steps.

Hardcoded bf16 reference points in script (from prior GPU run). fp64 on CPU compared against bf16 on GPU. Key data: tail-50 avg bit_acc fp64 ~= bf16 ~= 71.6%. fp64 CPU step time ~2x slower than bf16 GPU, but numerically equivalent learning.

### TT Inference Scaling (`probe_tt_inference.py`, `probe_tt4_fast.py`)

**Question:** Does extra thinking at inference help? Train-TT vs eval-TT matrix. D=618, delay_echo.

Framework defined (train_tt x eval_tt sweep) but full results not captured. `probe_tt4_fast.py`: D=6180, tt=4, batch=1, 50 steps -- confirmed fits in 16 GB VRAM, ~12.2s/step.

---

## GPU Timing & VRAM Benchmarks

### D=618 Progressive Tiers (`bench_d618.py`)

**Question:** Step time and VRAM across all 6 effort tiers at D=618.

| Tier | batch | tt | LCX | Description |
|------|-------|----|-----|-------------|
| Alpha | 10 | 0 | OFF | Reflex |
| Beta | 10 | 1 | ON | Recall |
| Gamma | 5 | 2 | ON | Reason |
| Delta | 3 | 4 | ON | Depth |
| Epsilon | 2 | 8 | ON | Emergence |
| Zeta | 1 | 16 | ON | Zenith |

5 steps per config, D=618, depth=12, seq_len=62, ring=62.

### D=618 Batch Scaling (`bench_d618_bigbatch.py`)

**Question:** How far can batch size go at D=618?

Configs tested: Alpha (batch 10/50/100/200/500, no LCX) + Beta (batch 10/50/100/200, LCX ON). GPU: RTX 4070 Ti SUPER. OOM expected at high batch with LCX ON due to Python-loop overhead.

### Batch=100 at D=618 seq=6 (`bench_batch100.py`)

**Question:** VRAM/speed at Nano-like config (D=618, seq=6) with large batches.

| Config | batch | tt | LCX | Steps |
|--------|-------|----|-----|-------|
| Alpha | 10/100 | 0 | OFF | 5 |
| Beta | 10/100/200 | 1 | ON | 5/3 |
| Delta | 100 | 4 | ON | 3 |

### VRAM Boundary Finder (`probe_giant_ant.py`)

**Question:** Max D/tt/depth/ring that fits in 16 GB VRAM.

Methodology: Sequential ramp -- D (256->4096), then tt (16->64), then depth (6->12), then ring (128->2048). Batch=32, seq=32, num_bits=8. 60s warmup + 30s measurement at best config.

### D=6180 AMP Probe (`probe_d_scaling.py`)

**Question:** Can D=6180 with AMP (bf16) fit at high tt?

Config: D=6180, depth=12, tt=18, ring=62, seq=62, batch=1, AMP ON. phi-growth LCX pyramid (10 levels: [6,10,16,26,42,68,110,178,288,466]). Note: this was a pre-v3.2 config with multi-level LCX (now superseded by single-level hash).

### ES vs Gradient (`probe_es_vs_grad.py`)

**Question:** Is evolutionary strategy viable as an alternative to gradient descent?

Config: D=1024, depth=12, tt=16, batch=1, 10 steps. ES: population=50, sigma=0.01, lr=0.001.

Reports: VRAM comparison (ES uses less -- no activation graph), speed comparison (ES ~50x slower per generation), loss curves head-to-head, efficiency ratio (loss improvement per wall-clock second). Projection to D=6180 based on quadratic VRAM scaling.

**Expected finding:** Gradient is dramatically more efficient per wall-clock second. ES only wins on VRAM (no backward pass activations).

---

## Legacy: Ablation Study (Addition Architecture)

> Source: `ABLATION_RESULTS.md` (2026-02-11). Tested what makes addition work in ByteRingModel.

| Config | Pointers | Depth | Embed | Params | Sum Acc |
|--------|----------|-------|-------|--------|---------|
| Baseline | Single | 1 | 32D | 650 | 0% |
| A1: +Dual | Dual | 1 | 32D | 748 | 0% |
| A2: +Depth | Single | 3 | 32D | 1,658 | 5% |
| A3: +Embed | Single | 1 | 256D | 66,058 | 6% |
| A4: Dual+Depth | Dual | 3 | 32D | 1,756 | 5% |
| A5: Dual+Embed | Dual | 1 | 256D | 66,156 | 0% |
| **A6: Depth+Embed** | Single | 3 | 256D | 136,266 | **96%** |
| All features | Dual | 3 | 256D | 136,588 | 100% |

**Findings:**
- **Depth is critical:** 1->3 layers more important than anything else
- **Embedding capacity critical:** 32D->256D needed for carry logic
- **Dual pointers optional:** 96% single vs 100% dual
- Architecture > parameters: 66K params (A3) fails, 136K with depth (A6) succeeds
- Time to 90%: ~36 seconds at 136K params

---

## Legacy: Ring Memory Addition Failure Analysis

> Source: `ADDITION_FAILURE_ANALYSIS.md` (2026-02-11). Root cause analysis for why ByteRingModel cannot learn addition.

**Three architectural limitations:**
1. **No input signal at t=2:** Input is zeros at computation position -- model doesn't know what to compute
2. **Single-location read:** Gaussian pointer reads ONE ring neighborhood, but needs BOTH operands (a and b)
3. **No computation space:** Only `hidden = tanh(input + context + hidden)` -- no arithmetic unit

**Task performance by difficulty:**
- Repeated byte: 100% (all dims)
- Copy task: 49-61% (partial, scales with D)
- Addition: 0-14% (impossible for this architecture)

**Conclusion:** This is a memory architecture, not a computation architecture. Led to the multi-head attention and depth additions in SwarmByteRingModel.

---

## Legacy: Hard Discrete Jumps Implementation

> Source: `HARD_JUMPS_SUMMARY.md` (2026-02-10). Content-based routing via STE.

**Results (COPY task, 1000 steps):**

| Mechanism | Accuracy |
|-----------|----------|
| Walk-only (baseline) | 97% |
| Hard discrete jumps | 93% |

**Key design:** Per-position jump destinations (nn.Parameter), content-based gate, Straight-Through Estimator for hard forward / soft backward.

**Emergent patterns:** 3 refinement stations (self-loops), mean jump distance 18.5, no 2-cycles. Different runs produce different routing patterns -- EMERGENT specialization.

**Why 93% < 97%:** Discrete search space (64 targets), non-differentiable decisions, harder joint optimization. Expected and acceptable.

---

## Legacy: Minimal Multi-Task Model

> Source: `MINIMAL_MULTITASK_RESULTS.md` (2026-02-11). Finding minimal arch for ADD/AND/OR/XOR.

**Minimal working config:** 128D, 2 layers, single pointer, 18,890 params, 100% on all ops.

| Config | Embed | Depth | Params | ADD | AND | OR | XOR |
|--------|-------|-------|--------|-----|-----|----|-----|
| 64D, 3L | 64 | 3 | 9,546 | 39% | 100% | 100% | 96% |
| 128D, 2L (5K) | 128 | 2 | 18,890 | 71% | 100% | 100% | 100% |
| **128D, 2L (10K)** | 128 | 2 | 18,890 | **100%** | 100% | 100% | 100% |
| 128D, 3L | 128 | 3 | 35,402 | 100% | 100% | 100% | 100% |

**Key:** 2 layers sufficient with 2x training time. Addition is limiting factor (needs 128D for carry logic). Jump gate instability correlates with learning (settles at 8.5% when converged).

**Operation difficulty:** OR (1650 steps) < AND (3100) < XOR (3450) < ADD (6950 at 2L).

---

## Legacy: Mobius Helix Comparison

> Source: `MOBIUS_RESULTS.md` (2026-02-10). TRUE Mobius vs simplified 2-layer phase embedding.

| Implementation | Best Accuracy | Jump Gate | Params |
|---------------|---------------|-----------|--------|
| No Mobius (baseline) | 75.2% | 0% | 516 |
| **2-Layer "Mobius"** | **78.4%** | 7% | 644 |
| TRUE Mobius (fixed +1) | 72.4% | 0-1% | 644 |
| TRUE Mobius (random +/-1) | 74.6% | 0% | 644 |

**Finding:** Mathematical correctness != empirical performance. The topologically incorrect 2-layer version provides simpler, more stable learning signal. TRUE Mobius suffers from: gradient disruption from holonomy sign flips, limited wrap exposure (1 flip per 64-step sequence), jump gate suppression.

**Decision:** Adopted phase embeddings (simplified), abandoned true Mobius topology. This informed the golden ratio phase embeddings in SwarmByteRingModel (line 444).

---

## Pre-Beta 4096D Harvest Report

> Source: `logs/swarm/_archive/run_pre_beta_4096d/harvest_report.md` (2026-02-15). Goldilocks Ant v2 (D=4096, depth=6, 5 LCX levels).

**Phase timeline:**

| Phase | Steps | LCX | bit_acc | Notes |
|-------|-------|-----|---------|-------|
| INFANT | 0-487 | OFF | ~50% | Pure feedforward |
| LCX ON | 488-939 | ON | ~50% | 7-13x slower, no learning yet |
| **PHASE TRANSITION** | 940-950 | ON | **13%->85%** | **Crystallization at step 945** |
| Plateau | 950-1300 | ON | 85-95% | 4 bits locked@100%, 3 volatile |

**Key findings:**
1. Phase transition at step 945: bit_acc jumped 13%->85% in ~5 steps (classic neural crystallization)
2. Per-bit analysis: bits 1,2,3,7 locked at 100%; bits 0,4,5,6 oscillated 7-94%
3. LCX ON added 7-13x latency but relationship to phase transition unclear
4. Only L0 active (L1-L4 zero) -- informed the "one level + grow" architecture decision
5. LCX write gradient = 0 (model reads but doesn't learn to write) -- informed detached write design

**Architecture note:** This was the pre-v3.2 multi-level config. Now superseded by single HD level with hash bucketing (v3.2.000+).

---

## Consolidation Note

This page was created during the v3.3.000 codebase consolidation (2026-02-18). All probe scripts preserved locally at `tools/_archive/probes_v3/`. The knowledge above is the canonical record -- the scripts are reference only.

See also: [[Proven Findings]], [[Diamond Code v3 Architecture]], [[Session-Log-Feb-18-2026]]
