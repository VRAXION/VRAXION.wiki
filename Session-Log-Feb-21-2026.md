# Session Log -- Feb 21, 2026

> **Hidden raw archive page.** The canon chronology now lives on [Timeline & Archive](Timeline-Archive). This page remains only as a retained day log for the first English GPU training run and LCX failure diagnosis.

> **Version:** v3.2.002 (NaN filter patch)
> **Key outcome:** First real GPU training on English text (fineweb_edu). Alpha (no LCX) proven at 77.8% bit_acc in 300 steps. Beta (LCX ON) caused catastrophic gradient explosion at D=6180 -- root cause identified as zoom_gate_init=0.0 (sigmoid=0.5) pumping 50% noise through bottleneck. Fix planned: zoom_gate_init=-5.0. Sharp-wave ripple biological parallel discovered for double-buffer architecture.

---

## Alpha Training Run (steps 0-305)

**Config:** D=6180, depth=2, seq_len=192, memory_size=192, num_bits=8, batch=10, tt=0, LCX=OFF, lr=0.001, AMP=ON, binary-bits, fineweb_edu.traindat only.

First real language training on the locked v3.2.000 architecture. Training on 100MB FineWeb-Edu English text corpus.

### Results

```
Step    Loss    Eval bit_acc   s/step
  0     0.696   67.5%          1.9
 50     0.524   76.6%          ~1.0
100     0.475   77.1%          ~1.0
200     0.456   77.0%          ~1.0
300     0.456   77.8%          ~1.0
```

- Loss: 0.696 → 0.456 (35% drop from random baseline 0.693)
- bit_acc: 67.5% → 77.8% (50% = random, ~85-92% theoretical ceiling for English at 192-byte context)
- Speed: ~1.0 s/step on RTX 4070 Ti SUPER
- AGC: normal behavior, scale_down 0.05-0.35 range
- Gradient norms: stable 2-20 range

**Verdict:** Brain architecture works. The model learns English byte statistics.

### Data Corpus Longevity

- 100MB corpus / 1930 bytes per step = ~51,800 steps before full pass
- At 1.0 s/step = ~14.4 hours per epoch
- No repetition concern for short experiments

---

## Beta Training Run -- Gradient Explosion (steps 0-853)

### Attempt 1: Hot-Enable LCX (FAILED)

At step 306, enabled Beta (tt=1, LCX ON, batch=10) via controls.json on the running Alpha model.

**VRAM overflow:** tt=1 + LCX at batch=10 + seq=192 exceeded 16GB VRAM, spilled to system RAM. Training slowed from 1.0 s/step to 50+ s/step. Reduced batch to 5 but PyTorch CUDA caching allocator doesn't release memory -- must restart process.

**NaN crash:** After restart from step 300 checkpoint, pointer_positions_log contained NaN values. Fixed with filter:
```python
positions_t = [p for p in pointer_positions_log[t] if not (p != p)]  # filter NaN
```

**Full NaN forward pass:** After NaN filter fix, restarted from step 300. ALL gradients, loss, and outputs were NaN. Root cause: random LCX slots pushed through bottleneck at 50% zoom gate into trained hidden state. The mismatch between trained brain weights and untrained LCX causes catastrophic overflow. **Hot-enable is not viable.**

### Attempt 2: Fresh Beta from Step 0 (DIVERGED)

Started clean with Beta config: D=6180, depth=2, seq_len=192, batch=5, tt=1, LCX=ON, lr=0.001, db_enabled=true.

**Initial steps looked promising:**
```
Step 0:   loss 0.891, bit_acc ~50%   (higher than Alpha 0.696 due to LCX noise)
Step 25:  loss 0.900, bit_acc 71.5%
```

**Then gradient explosion:**
```
Step    Loss        Grad Norm    AGC Scale    bit_acc
  0     0.891       22           0.05         ~50%
100     ~5          ~500         0.002        ~60%
300     ~1,000      ~3,000       0.0003       ~65%
500     ~10,000     ~10,000      0.0001       ~55%
800     ~20,000     ~550,000     0.00001      ~55%
850     166,461     845,080      0.000001     35%
```

**L0 norm trajectory:** 1,572 → 2,291,971,840 (1.4 billion × growth)

**EVAL loss remained near random** (0.69-0.75) because AGC crushed effective learning rate to near zero. The model was effectively frozen at random performance.

### Root Cause Analysis

The zoom gate (initialized at 0.0, sigmoid=0.5) allows 50% of random LCX noise through the bottleneck projection (6180→618→C19→618→C19→6180, 8M params) into the hidden state.

At D=6180, this creates a positive feedback loop:
1. Random LCX vectors have 6180 noise dimensions
2. Bottleneck amplifies noise through 3 linear layers
3. Loss is high → large gradients → bottleneck weights pushed randomly
4. Corrupted bottleneck produces MORE noise next step
5. Gradient norms grow exponentially: 22 → 550,000+ in 850 steps

**Why D=128 probes didn't catch this:** Gradient norms scale with D. At D=128 the noise is 48x smaller and manageable. The bottleneck has 48x fewer parameters. What's a gentle breeze at D=128 is a hurricane at D=6180.

The `zg` (zoom gate gradient) and `bn0/bn1/bn2` (bottleneck layer gradients) are the primary explosion vectors, visible in GRAD log lines.

---

## Fix: zoom_gate_init = -5.0

### Rationale

sigmoid(-5.0) = 0.007 instead of sigmoid(0.0) = 0.5. LCX contributes only 0.7% to hidden state at start.

### Self-Regulation Properties

The zoom gate is a learnable parameter with built-in damping:
- **Sigmoid derivative at -5.0 = 0.0070** — gate physically cannot move fast
- At lr=0.001, max update per step ≈ 0.000007
- Estimated 700,000+ steps to reach sigmoid=0.5 from -5.0
- Gate opening speed is proportional to gate value (self-braking)
- Adam momentum smooths updates, prevents snapping
- AGC provides additional safety net

### Expected Trajectory

```
Step     0: gate=-5.0  (0.7%)   bottleneck: random, brain learns alone
Step  1000: gate=-4.5  (1.1%)   bottleneck: starting to organize
Step  5000: gate=-3.0  (4.7%)   bottleneck: useful transformations
Step 20000: gate=-1.0  (26.9%)  bottleneck: integrated with brain
```

By the time gate reaches "dangerous" levels, the bottleneck weights have been gradually co-trained to produce useful output, not random noise.

### Status: PLANNED (not yet implemented)

New hypothesis: **TOT-H023** — zoom_gate_init=-5.0 prevents gradient explosion and enables gradual LCX integration at D=6180.

---

## Sharp-Wave Ripple Biological Parallel

YouTube video ["How Your Brain Chooses What to Remember"](https://www.youtube.com/watch?v=ceFFEmkxTLg) describes Sharp-Wave Ripples (SWR) — the brain's memory selection mechanism.

| Biological mechanism | VRAXION equivalent |
|---|---|
| Waking: hippocampus records experiences | Training: LCX writes every step |
| Awake ripples: tag important memories | Snapshots: `db_snap_every` step saves |
| Sleep: replay tagged memories only | Sleep cycle: `db_sleep_interval` evaluation |
| Competition: strong patterns win replay | Tournament: snapshots ranked by eval loss |
| Winner: consolidated to neocortex | Promotion: best snapshot → golden buffer |
| Compression: seconds → 100ms replay | Dream mode: consolidation at higher tt |

The double-buffer sleep cycle architecture maps directly to the hippocampal-neocortical consolidation pathway described in the neuroscience literature.

---

## Code Changes

### swarm_model.py -- NaN filter (line ~3453)

```python
# BEFORE (crashed on NaN pointer positions):
positions_t = pointer_positions_log[t]

# AFTER:
positions_t = [p for p in pointer_positions_log[t] if not (p != p)]  # filter NaN
```

Stats/logging code only. Does not affect training, just prevents crash when pointer positions contain NaN during hot-enable scenarios.

### controls.json -- Multiple edits

- checkpoint_every: 50 → 25
- eval_every: 100 → 5
- Beta tier batch: 10 → 5 (VRAM overflow fix)
- db_enabled: false → true
- Current state: Beta active (to be restarted with zoom gate fix)

---

## Key Metrics Summary

| Metric | Alpha (step 300) | Beta (step 850) |
|---|---|---|
| Loss | 0.456 | 166,461 |
| Eval bit_acc | 77.8% | 55.0% (random) |
| Grad norms | 2-20 | 845,080 |
| AGC scale | 0.05-0.35 | 0.000001 |
| s/step | 1.0 | 8.5 |
| L0 norm | N/A | 1,922,821,504 |
| Status | Proven stable | Catastrophic divergence |

---

## Open Items

- [ ] Implement zoom_gate_init = -5.0 in swarm_model.py
- [ ] Restart Beta training from step 0 with fix
- [ ] Monitor gradient norms -- should stay in 2-50 range
- [ ] If stable, characterize zoom gate opening speed vs training progress
- [ ] Consider learnable rho in C19 activation (low priority optimization)
- [ ] Update effort tier batch sizes for seq=192 VRAM budget

## Raw Logs

- Alpha: `logs/swarm/1beings_6180d_2layers_traindat_gpu.log` (steps 0-305)
- Beta: `logs/swarm/1beings_6180d_2layers_traindat_think1_gpu.log` (steps 0-853, diverged)

---

## Zoom Gate Unfreeze — Late Session

### Problem

zoom_gate bias at -5.0 (sigmoid=0.67%) was frozen by AGC. Global gradient norm (~31-2000) scaled ALL 432M params by the same factor, crushing the gate's 6181 params to ~2.5e-8 per step. Estimated 200M steps (~63 years) to open.

### Deep Research

64 sources consulted. Key precedents:
- NFNet: excludes classifier from AGC
- Highway Networks: gate bias init -2 to -4 (Srivastava 2015)
- MoE: 100x gating LR (Lepikhin 2020)
- LSTM forget gate: bias=1.0 (Jozefowicz 2015)

### Three Fixes Applied

1. **AGC exempt:** zoom_gate params excluded from global norm computation + scaling
2. **Init override:** -5.0 → -4.0 (sigmoid=1.8%) via `--zoom_gate_init` arg
3. **Value clip:** 0.1 clip on gate gradients (instead of global clip_grad_norm_)

LR multiplier tested but NOT needed (AGC exemption alone = ~10,000x boost).

### Failed Configurations

| Config | Init | LR mult | Clip | Result |
|--------|------|---------|------|--------|
| Attempt 1 | -3.0 | 10x | 1.0 | Diverged step 138 (670,000x combined boost) |
| Attempt 2 | -4.0 | 3x | 1.0 | Diverged step 137 (bn grads 6000+) |
| Attempt 3 | -3.0 | 3x | 1.0 | Diverged (same pattern) |
| **Winner** | **-4.0** | **1x** | **0.1** | **Stable 75+ steps** |

### Training Results (step 125→205)

```
Step  Train acc  Eval loss  Eval acc  lcx_delta  L0 norm
125   70.0%      0.651      73.25%    -0.0012    450K
135   67.5%      0.621      71.25%    -0.0008    368K
140   70.0%      0.587      72.75%    -0.0001    334K  [SPIKE: loss=71.6]
150   72.5%      0.703      72.50%    +0.0005    2.4M  [SPIKE: loss=36.5]
160   80.0%      0.580      74.00%    -0.0006    1.8M  ← new eval best
175   82.5%      0.620      72.50%    -0.0003    1.7M
190   82.5%      0.591      72.00%    -0.0005    1.6M
200   77.5%      0.595      68.25%    +0.0003    1.5M  [SLEEP 6 INTERVAL]
205   85.0%      —          —         —          1.4M  ← training peak
```

### Per-Bit Accuracy (eval step 190)

```
bit0=98%  bit1=78%  bit2=90%  bit3=72%  ← coarse structure (ASCII, lowercase, class)
bit4=62%  bit5=56%  bit6=70%  bit7=50%  ← fine structure (specific character)
```

Model knows: "ASCII text, mostly lowercase letters, rough character group." Doesn't know: specific characters.

### Sleep Cycles

| # | Trigger  | Snaps | Winner  | Best loss | Golden loss | Result   | Acc   |
|---|----------|-------|---------|-----------|-------------|----------|-------|
| 1 | SPIKE    | 16    | step137 | 0.593     | 0.600       | PROMOTED | 72.0% |
| 2 | SPIKE    | 5     | step141 | 0.597     | 0.594       | KEPT     | 71.6% |
| 3 | SPIKE    | 5     | step146 | 0.581     | 0.581       | KEPT     | 73.2% |
| 4 | SPIKE    | 30    | step160 | 0.576     | 0.576       | PROMOTED | 73.7% |
| 5 | SPIKE    | 7     | step184 | 0.577     | 0.577       | PROMOTED | 73.6% |
| 6 | INTERVAL | 13    | step199 | 0.580     | 0.579       | KEPT     | 73.4% |

### Code Changes

- `test_swarm_config.py`: AGC exempt zoom_gate, optimizer 2-group split, adaptive LR ceiling, checkpoint load try/except, metrics init before loop
- `swarm_model.py`: zoom_gate init -5.0 → -4.0
- `run_goldilocks.bat`: added --zoom_gate_init -4.0

### Verdict

Zoom gate is unfrozen. LCX gradient flows. Training is stable and improving. Phase A (routing) maturing, Phase B (content integration) beginning. Sleep cycle tournament works mechanically. Ready for extended training run.
