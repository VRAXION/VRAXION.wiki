# Session Log — Feb 17, 2026

> **Version:** v3.0.001 (no code changes yet — design probes only)
> **Key outcome:** LCX bottleneck projection design locked (3 of 10 levers), C19 activation rediscovered, processing activation swap to C19 validated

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

## Next Steps
- [ ] Implement LCX read bottleneck projection in `swarm_model.py`
- [ ] Swap GELU → C19 in processing layers (`swarm_model.py:2604`)
- [ ] Revert 3 pointers → 1 pointer in ring memory
- [ ] Lock remaining levers 4-10 (may require code-level decisions, not probes)
- [ ] Resume training and break 50% plateau
