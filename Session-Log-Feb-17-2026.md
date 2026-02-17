# Session Log — Feb 17, 2026

> **Version:** v3.1.001 (C19 + bottleneck implemented and validated)
> **Key outcome:** LCX bottleneck projection design locked (3 of 10 levers), C19 activation rediscovered, implemented in model, GPU-validated on full and mini models. Architecture PROVEN: +13.3% bit accuracy over baseline with LCX tt=1.

---

## LCX Read Integration — Problem Diagnosis

The model learns WHERE to look in LCX (Score Margin climbed 11x over 250 Beta steps) but can't USE what it finds (bit_acc stuck at 50% for 500+ steps).

**Root cause:** LCX read values are added RAW to the hidden state with only a scalar zoom_gate. No learned transform to translate "memory-space" into "brain-space."

**Three structural issues identified:**
1. `values.detach()` blocks content gradient through LCX reads
2. Raw add with scalar gate — no compression or learned transformation
3. Write path is entirely `no_grad` — no content learning signal

**Solution:** Add a learned bottleneck projection between LCX read and hidden state.

---

## 3-Pointer Competitive Attention — FAILED

Pointers B and C have gradient collapse at all floor levels (10%, 25%). The competitive attention mechanism doesn't work — only pointer A gets gradient signal.

**Decision:** Revert to 1 pointer (not yet implemented in code).

---

## CPU Probe Campaign — Bottleneck Design (5 probes)

All probes: deterministic (seed=42), CPU only, mini-model (D=128, depth=4).

### Probe 1: Bottleneck Dimension (`probe_lcx_bottleneck.py`)

Isolated bottleneck test: recover byte identity from LCX read mixed with noise.

```
Bottleneck  Acc@10   Acc@100  Steps→50%
BASELINE     9.4%   100.0%      17
64          25.0%   100.0%      20     ← too compressed
256         53.1%   100.0%       9
618         84.4%   100.0%       7     ← BEST early learning
902         59.4%   100.0%       6
1459        75.0%   100.0%       7
2360        62.5%    81.2%       3     ← DROWNING
3819        81.2%    75.0%       7     ← DROWNING
```

**LOCKED: bottleneck_dim = 618** (10:1 squeeze, matches key_dim, golden ratio fractal)

### Probe 2: Layers + Activation in Isolation (`probe_lcx_layers.py`)

10 configs testing layer count × activation function on isolated bottleneck.

Result: 1 layer slightly better than 2L/3L in isolation. BUT this was misleading — the isolated test doesn't capture the real model dynamics. See Probe 4/5 for in-context results.

### Probe 3: Processing Activation (`probe_activation_minimodel.py`)

Mini version of real model architecture (phi EMA + Pre-LN + residual). Task: delay_echo (predict previous byte — requires hidden state memory).

```
Activation  BitAcc@100  Verdict
c19          90.7%      ← WINNER
c13          86.7%
gelu         86.5%      (current model)
tanh         85.9%
softsign     80.9%
```

**C19 beats GELU by +4.2% on memory-dependent task.**

### Probe 4: Full Pipeline (`probe_full_pipeline.py`)

Processing activation × bottleneck activation, with simulated LCX reads.

```
Config          BitAcc@100  ByteAcc@100
c19+c19_BN       94.6%       64.4%    ← OVERALL WINNER
c19+gelu_BN      93.4%       61.2%
gelu+c19_BN      92.1%       56.6%
gelu+gelu_BN     91.0%       56.0%
gelu_noBN        86.1%       39.2%    (current model)
c19_noBN         85.2%       38.4%    (C19 without BN = worse)
```

- Bottleneck adds **+7.1% avg** BitAcc@100
- C19 processing adds **+1.3% avg** over GELU
- C19 WITHOUT bottleneck hurts — it needs the translator to shine

### Probe 5: Architecture Shapes (`probe_bn_architecture.py`)

All C19, full pipeline. Tests 1x vs 2x vs hourglass vs deep shapes.

```
Architecture             Bit@100  Bit@500  BN Params
noBN (raw add)            85.2%   94.0%        0
1x32 (D→32→D)            94.6%   97.8%    4,256
2x32 (D→32→32→D)         95.5%   98.5%    5,280    ← LOCKED
3x32 (D→32→32→32→D)      96.7%   98.2%    6,304
hourglass (D→32→8→32→D)  94.2%   97.5%    4,648
deep_hg                   94.4%   97.6%    4,722
wide (D→64→D)            97.7%   98.4%    8,384
```

- **2x beats 1x** (+0.9%) for only +24% params
- **Hourglass does NOT help** — nested squeeze slightly hurts
- **Wide is best absolute** but costs 2x params — not worth it

---

## Activation Function Archaeology

Investigation revealed C19 was NEVER the default activation in any codebase version:

| Codebase | Default | C19 Available? |
|----------|---------|----------------|
| instnct/absolute_hallway.py | softsign | Yes (in `_apply_activation()`) |
| platinum/hallway.py | tanh | Yes (in `_apply_activation()`) |
| Diamond Code/swarm_model.py | **GELU (hardcoded)** | **No** (configurable system dropped) |

Diamond Code was written by ChatGPT as a new architecture, not ported from Platinum. The configurable activation system was lost in the rewrite. GELU was hardcoded at `swarm_model.py:2604`.

---

## Locked Design (Levers 1-3 of 10)

```
lcx_read [6180] → Linear(6180→618) → C19 → Linear(618→618) → C19 → Linear(618→6180) × zoom_gate → + hidden
```

| Lever | Decision | Params Impact |
|-------|----------|---------------|
| 1. Bottleneck dim | **618** | 10:1 squeeze |
| 2. Architecture | **2x618** (3 linears, 2 C19s) | ~8.4M BN params (~2% of model) |
| 3. Activation | **C19 everywhere** (processing + BN) | Zero extra params |

### Remaining Levers (4-10)
4. Where it applies (input-time only? think-tick reads too?)
5. Read only or write too (reverse projection for writes?)
6. Zoom gate interaction (keep scalar? vector? remove?)
7. Initialization (Xavier, near-identity, zero)
8. Normalization (LayerNorm before/after?)
9. Residual skip (`proj(x)` vs `x + proj(x)`)
10. Shared vs per-tick (same projection or separate?)

---

## Implementation — C19 + Bottleneck in swarm_model.py

All changes applied to `Diamond Code/swarm_model.py`:

### 1. C19 Activation Function (new, line ~27)
```python
def c19_activation(x, rho=4.0):
    """C19 periodic parabolic wave activation (probe-validated: +4.2% vs GELU)."""
```
Piecewise parabolic arcs with alternating sign, linear tails beyond ±6π, rho=4.0.

### 2. GELU → C19 Replacement (6 sites)
All `torch.nn.functional.gelu(layer(norm(...)))` replaced with `c19_activation(layer(norm(...)))`.
Lines: 1336, 1590, 2619, 2622, 2841, 2844.

### 3. Bottleneck Init (after zoom_gate, ~line 863)
```python
_bn_dim = max(1, embedding_dim // 10)  # 618 at D=6180
self.lcx_bn_layers = nn.ModuleList([
    nn.Linear(embedding_dim, _bn_dim),
    nn.Linear(_bn_dim, _bn_dim),
    nn.Linear(_bn_dim, embedding_dim),
])
```

### 4. Bottleneck Method (before _lcx_flat_read)
```python
def _lcx_bottleneck(self, x):
    """Translate LCX read from memory-space to brain-space: D→618→C19→618→C19→D."""
```
Applied at all 4 LCX read integration points (vec input, vec think, loop input, loop think).

### 5. Bug Fixes — being_output_projs / being_input_projs
Pre-existing bugs: `full_view=True` paths assumed `being_output_projs` and `being_input_projs` exist, but they're None in non-heterogeneous mode (num_beings=1). Added `and self.being_*_projs is not None` checks at 4 locations.

---

## GPU Test — Full Model (D=6180, 432M params)

Script: `tools/_scratch/test_c19_bottleneck.py` (gitignored)
Config: batch=1, 50 steps/tt, AMP bf16, seed=42

```
  tt  Loss@50    Bit@50  ZoomGate  BN Grad     s/step   VRAM
   1    23.08    50.6%    0.110    9.1e+03     5.29s   8.14 GB
   2   261.32    47.1%    0.098    1.4e+02     7.96s   8.14 GB
   3   297.52    50.6%    0.095    5.9e+02     9.81s   8.14 GB
   4   283.20    53.7%    0.103    8.1e+03    12.24s   8.14 GB
```

**Mechanical validation PASSED:**
- Builds and runs (432M params + 8M bottleneck)
- VRAM: 8.14 GB peak (well within 16 GB)
- Gradient flow through bottleneck confirmed (bn_grad > 0 everywhere)
- Step time scales linearly: ~2.3s per additional tt
- No crashes, OOM, or timeouts

**Learning: inconclusive** — batch=1 with 50 steps on a 432M param model is pure noise. Loss diverged at higher tt due to gradient variance.

---

## GPU Test — Mini Model Learning Proof (D=128, 60K params)

Script: `tools/_scratch/test_c19_bn_mini.py` (gitignored)
Config: batch=32, 200 steps/tt, AMP bf16, seed=42, proportionally scaled

```
  tt  LCX   Tail Bit   vs Baseline   Byte@200   s/step
   0  OFF    58.2%       ---           6.2%      0.33s
   1   ON    71.6%      +13.3%         9.0%      3.07s   <-- WINNER
   2   ON    52.4%       -5.8%         0.9%      4.53s
   3   ON    51.4%       -6.9%         0.5%      6.70s
   4   ON    50.3%       -8.0%         0.4%      7.94s
```

### Key Finding: ARCHITECTURE PROVEN

**tt=1 with C19 + bottleneck reaches 71.6% bit accuracy — +13.3% over no-LCX baseline.**

The bottleneck does exactly what probes predicted: translates memory-space reads into brain-space, allowing the model to USE LCX content (not just find the right slots).

### Think Tick Scaling — Critical Insight

Higher tt values (2, 3, 4) perform WORSE than baseline from random init:
- tt=1: +13.3% (one read of LCX → model filters useful signal)
- tt=2: -5.8% (two reads of garbage → amplifies confusion)
- tt=3: -6.9% (three reads of garbage → worse)
- tt=4: -8.0% (four reads of garbage → worst)

**This validates the progressive training strategy:**
1. Train at tt=1 until LCX learns WHERE and WHAT to store
2. Only increase tt AFTER content is meaningful
3. "Address before content" pattern confirmed empirically

### Zoom Gate Behavior
Gate starts at sigmoid(-2.0) ≈ 0.12, declines to 0.07 over 200 steps at all tt values. Model learns DESPITE conservative gate, not because it opens. Gate init (-2.0) may be too conservative — consider -1.0 for faster signal throughput.

---

## Bit accuracy learning curves

```
  Step  tt=0(noLCX)  tt=1(+LCX)  tt=2(+LCX)  tt=3(+LCX)  tt=4(+LCX)
     0     50.5%       49.5%       49.5%       49.2%       49.2%
    40     50.3%       52.8%       49.5%       50.4%       49.2%
    80     53.0%       58.6%       50.6%       50.2%       48.2%
   120     57.0%       64.2%       52.6%       51.4%       49.6%
   160     58.4%       70.8%       50.4%       52.2%       50.3%
   200     59.9%       77.0%       51.8%       51.5%       49.5%
```

tt=1 shows clear, steady learning curve. All others flat or declining.

---

## Lever 6+9 Probe: Zoom Gate Init x Residual Skip

Script: `tools/_scratch/probe_lever6_9.py` (gitignored)
Config: D=128, depth=4, batch=32, tt=1, 100 steps, seed=42

### Probe Results

```
Config                       TailBit  FinalZG  vs Current
zg=-2.0 noRes (CURRENT)      60.2%   0.0923   baseline
zg=-1.0 noRes                60.6%   0.2142   +0.4%
zg=-0.5 noRes                60.6%   0.3151   +0.3%
zg=+0.0 noRes                61.0%   0.6002   +0.8%  <- WINNER
zg=-2.0 +Res                 50.8%   0.0915   -9.4%
zg=-1.0 +Res                 50.6%   0.2048   -9.6%
```

### Key Findings

**Lever 9 (Residual): DECISIVELY REJECTED**
- `x + proj(x)` kills learning entirely (50.8% vs 60.2%)
- Memory-space vectors are fundamentally different from brain-space
- You can't add a correction -- you need the full transform

**Lever 6 (Zoom Gate Init): LOCKED at 0.0**
- Marginal accuracy win (+0.8%) but compelling behavioral evidence
- At balanced init (0.0): gate actively RISES 0.50 -> 0.60 (model opens it)
- At conservative init (-2.0): gate FALLS 0.12 -> 0.09 (model gives up)
- Input-time reads are UNGATED -- zoom gate only affects think-tick reads

### Levers Locked: 5 of 10

| Lever | Decision | Method |
|-------|----------|--------|
| 1. Bottleneck dim | 618 (10:1 squeeze) | CPU probe |
| 2. Architecture | 2x618 (3 linears, 2 C19s) | CPU probe |
| 3. Activation | C19 everywhere | CPU probe |
| 6. Zoom gate init | 0.0 (balanced) | GPU probe |
| 9. Residual skip | OFF (proj(x) only) | GPU probe |

Remaining (4, 5, 7, 8, 10): low-impact, not blocking training.

---

## Lever 4+7+8 Probe: Placement x Init x Normalization

Script: `tools/_scratch/probe_lever4_7_8.py` (gitignored)
Config: D=128, depth=4, batch=32, tt=1, 100 steps, seed=42

### Probe Results

```
Config                          TailBit  FinalZG  vs Current
CURRENT (both,kaiming,noLN)      61.0%   0.6002   baseline
input-only BN                    56.8%   0.4660   -4.2%
think-only BN                    50.6%   0.6023   -10.4%
xavier init                      58.6%   0.6186   -2.4%
zero-last init                   60.4%   0.6120   -0.6%
orthogonal init                  61.8%   0.6154   +0.8%  <- WINNER
LN-before BN                    60.5%   0.6059   -0.4%
LN-after BN                     58.6%   0.5617   -2.4%
```

### Key Findings

**Lever 4 (Placement): BOTH wins decisively**
- Removing input-time BN: -4.2% (model loses initial memory translation)
- Removing think-tick BN: -10.4% (nearly kills learning — gated read needs transform)
- LOCK: bottleneck at BOTH integration points

**Lever 7 (Init): Orthogonal wins marginally (+0.8%)**
- Orthogonal preserves norms through C19 periodic activation
- Xavier hurts (-2.4%), zero-last neutral (-0.6%)
- LOCK: orthogonal init for all BN layers

**Lever 8 (Norm): No normalization wins**
- LN-before: -0.4% (slight hurt)
- LN-after: -2.4% (actively harmful)
- LOCK: no LayerNorm in bottleneck path

### Analytically Resolved

**Lever 5 (Read only vs write too): READ ONLY**
- Writes use values.detach() / no_grad -- bottleneck there gets no gradient signal
- No test needed, locked by analysis

**Lever 10 (Shared vs per-tick): SHARED**
- At tt=1, only one tick exists -- per-tick is meaningless
- Will revisit if/when tt>2 becomes relevant

---

## ALL 10 LEVERS LOCKED -- Architecture Complete (v3.2.000)

| Lever | Decision | Method | Impact |
|-------|----------|--------|--------|
| 1. Bottleneck dim | 618 (10:1 squeeze) | CPU probe | +7.1% avg |
| 2. Architecture | 2x618 (3 linears, 2 C19s) | CPU probe | +0.9% vs 1x |
| 3. Activation | C19 everywhere | CPU probe | +4.2% vs GELU |
| 4. Placement | Both (input + think-tick) | GPU probe | removing hurts -4% to -10% |
| 5. Read/Write | Read only | Analysis | writes have no gradient |
| 6. Zoom gate init | 0.0 (balanced) | GPU probe | +0.8%, gate rises to 0.6 |
| 7. Weight init | Orthogonal | GPU probe | +0.8% vs kaiming |
| 8. Normalization | None | GPU probe | LN hurts -0.4% to -2.4% |
| 9. Residual skip | OFF (proj(x) only) | GPU probe | residual kills learning -9.4% |
| 10. Shared/per-tick | Shared | Analysis | moot at tt=1 |

**Final locked design:**
```
lcx_read [D] -> Lin(D->D/10) -> C19 -> Lin(D/10->D/10) -> C19 -> Lin(D/10->D)
  x zoom_gate(sigmoid=0.5) -> + hidden
Init: orthogonal. No LayerNorm. Both integration points. No residual.
```

---

## Updated Status -- Checklist

### Done
- [x] 5 CPU probes: bottleneck dim, layers, activation, full pipeline, architecture
- [x] Locked levers 1-3 (dim=618, 2x618, C19 everywhere)
- [x] C19 activation added to swarm_model.py
- [x] GELU -> C19 in all 6 processing sites
- [x] LCX bottleneck init, method, wired at all 4 integration points
- [x] being_output_projs + being_input_projs bug fixes
- [x] Full model GPU smoke test (VRAM, gradient flow, timing)
- [x] Mini model learning proof (+13.3% from LCX at tt=1)
- [x] Lever 6+9 GPU probe (zoom gate init + residual skip)
- [x] Zoom gate init: 0.0 locked (balanced, gate rises to 0.6)
- [x] Residual skip: REJECTED (-9.4%, kills learning)
- [x] Revert 3 pointers -> 1 pointer (run_goldilocks.bat)
- [x] v3.1.002 committed, merged to main, pushed
- [x] Lever 4+7+8 GPU probe (placement, init, normalization)
- [x] Orthogonal init applied to BN layers
- [x] ALL 10 levers locked -- architecture complete
- [x] v3.2.000 committed, merged to main, pushed

### Open
- [ ] Resume real training at tt=1 with fully-locked architecture
- [ ] Break 50% eval plateau (Phase B content integration)
