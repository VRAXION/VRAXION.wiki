# Research Intake — v4 Parameter Sweeps (2026-02-24)

**Source:** Empirical sweeps on INSTNCT v4 (echo task)
**Hardware:** RTX 4070 Ti SUPER, 16GB VRAM
**Ticket:** [#106](https://github.com/VRAXION/VRAXION/issues/106)
**Status:** Complete — findings validated

---

## Key Findings

### 1. Input Width (B): B=8 confirmed optimal

Swept B = [2, 4, 8, 16, 32, 64] at D=64.

- B=2 wins by ~4% (more positions = more gradient signal), but byte granularity is natural
- B/D ratio must be ≥4x to avoid information loss in the input projection
- **Insight:** B and D are linked by ratio, not absolute size. B=16/D=128 ≈ B=8/D=64 at same ratio

**Decision:** B=8 stays default. Now configurable via `INSTNCT(B=8)`.

### 2. Slot Dimension (D): D=256 is the GPU sweet spot

Swept D = [64, 256, 512, 1024, 2048, 4096] on CUDA.

- All configs fit in VRAM (D=4096 = 6.5GB of 17GB)
- D=256 best loss (0.304), D>256 degrades due to insufficient training steps
- **Bottleneck is NOT memory — it's the sequential forward loop** (T × N iterations)

**Decision:** D=256 for production training. D=64 for dev/test.

### 3. Expert Count (N): N=6 confirmed optimal

Swept N = [2, 4, 6, 8, 12, 16, 24] at D=256 on CUDA.

- N=6 best loss (0.2656), N=2 close second (0.2708) at 3x speed
- Speed scales linearly: N=2 = 0.16s/step, N=24 = 1.85s/step
- N>8 provides no benefit — more params but same sequential bottleneck

**Decision:** N=6 default confirmed.

---

## Architectural Insight

The scaling wall is not parameter count or VRAM. It's the sequential `for t in range(T): for i in range(N)` loop in `forward()`. GPU parallelism is wasted because each timestep depends on the previous.

To unlock D>256, the path is **expert parallelization** (batched matmul across N experts simultaneously), not just bigger D.

---

## Code Artifacts

| File | Purpose |
|---|---|
| `v4/sweep_input_width.py` | B sweep script |
| `v4/sweep_bd_ratio.py` | B/D ratio sweep |
| `v4/sweep_experts.py` | N sweep at D=256 |
| `v4/vraxion_config.yaml` | New central config (replaced instnct_config.yaml) |

---

## Config Changes

`instnct_config.yaml` → `vraxion_config.yaml` (sectioned):

```yaml
model:
  ring_slots: 64      # M
  slot_dims: 64       # D (256 for prod)
  beings: 6           # N
  attn_radius: 2      # R
  context_scale: 0.05  # S
  jump_prob: 0.9      # Je
  walk_prob: 0.1      # Jw

data:
  block: 16
  echo_repeat: 8
  delay_gap: 4
  flip_prob: 0.1
```

`instnct.py` now accepts `B` parameter: `INSTNCT(B=8)` — bits per input position.
