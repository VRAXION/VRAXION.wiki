# Ant Ratio Frontier (VRA-78)

> **Hidden raw archive page.** This is a retained external results surface from the swarm-era ant-ratio exploration. It is no longer part of the primary wiki canon and remains only as a source artifact linked from historical session material.

Last updated: 2026-02-08 UTC

## Live surfaces

- Overview page: https://vraxion.github.io/VRAXION/results/ant_ratio/index.html
- Interactive 3D frontier: https://vraxion.github.io/VRAXION/results/ant_ratio/frontier_latest.html
- Static SVG frontier: https://vraxion.github.io/VRAXION/results/ant_ratio/frontier_latest.svg
- Public DB CSV: https://vraxion.github.io/VRAXION/results/ant_ratio/db_v0.csv
- Public DB JSONL: https://vraxion.github.io/VRAXION/results/ant_ratio/db_v0.jsonl

![Ant Ratio Frontier (SVG)](https://vraxion.github.io/VRAXION/results/ant_ratio/frontier_latest.svg)

## Rankable gate

- `steps >= 30`
- `assoc_eval_n >= 512`
- `status = ok`

Only rows passing the gate are eligible for top-list ranking.

## Snapshot from seed run

Seed run tag: `20260207_082612-full_rankable`

| Band | Tier | Heads | Batch | VRAM | Tok/s | Acc | abs(VRAM-0.85) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TOP | real | 1 | 3 | 0.858 | 171.9 | 0.001953 | 0.008 |
| TOP | real | 2 | 3 | 0.858 | 151.0 | 0.005859 | 0.008 |
| TOP | real | 4 | 3 | 0.858 | 142.7 | 0.001953 | 0.008 |
| TOP | real | 8 | 3 | 0.859 | 130.0 | 0.007812 | 0.009 |
| TOP | real | 16 | 3 | 0.860 | 123.1 | 0.003906 | 0.010 |
| BOTTOM | stress | 1 | 1 | 0.763 | 53.5 | 0.005859 | 0.087 |
| BOTTOM | stress | 2 | 1 | 0.763 | 49.9 | 0.003906 | 0.087 |
| BOTTOM | stress | 4 | 1 | 0.763 | 48.8 | 0.007812 | 0.087 |
| BOTTOM | small | 16 | 27 | 0.864 | 707.9 | 0.007812 | 0.014 |
| BOTTOM | small | 8 | 27 | 0.864 | 927.2 | 0.003906 | 0.014 |

## Notes

- Runtime artifacts and local run roots are intentionally not published.
- Stress rows are retained even when floor-limited at batch 1.
---

## Biomass notes (GPU memory) vs brain mass (params)

Think of each run as two different "masses":

- **Biomass (VRAM reserved):** will the farm fit on the GPU without paging/stalling/OOM?
- **Brain mass (params):** how much "thinking meat" exists inside the farm?

On OD1, biomass is dominated by the ring buffer (batch/synth_len/ring_len/slot_dim). Changing expert count
mostly changes brain mass and compute, but only nudges VRAM.

### Field biomass anchor (RTX 4070 Ti SUPER, 16376 MiB)

Observed peak reserved from rankable/near-rankable VRA-78 runs:

| Tier | Ring | Slot | Batch | Peak reserved (MiB) | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| small | 2048 | 256 | 27 | ~14168 | 0.865 |
| real | 8192 | 576 | 3 | ~14072 | 0.859 |
| stress | 16384 | 768 | 1 | ~12488 | 0.763 |

Takeaway: if we want to push closer to "full tank" (e.g. 0.90-0.92 reserved), we tune **batch/synth_len/ring/slot**,
not expert heads.

<details>
<summary>Local evidence pointer (biomass scan)</summary>

- `S:\\AI\\work\\VRAXION_DEV\\bench_vault\\_tmp\\biomass_scan_20260208_003953\\biomass_report.md`
- `S:\\AI\\work\\VRAXION_DEV\\bench_vault\\_tmp\\biomass_scan_20260208_003953\\biomass_runs.csv`

</details>

---

## Ant brick ratios (how heads change params)

Within each tier, params scale almost perfectly like:

`total_params = core_body + heads * ant_brick`

Measured bricks (from run metadata):

| Tier | core_body params | ant_brick params (per head) |
| --- | ---: | ---: |
| small | 466,435 | 65,792 |
| real | 2,347,845 | 147,712 |
| stress | 4,173,573 | 196,864 |

How to read this:

- **E1** is "one ant + the soil" (core + 1 brick).
- **E16** is "16 ants on the same soil" (core + 16 bricks).
- Going from E1 -> E16 adds `15 * ant_brick` params (brain mass) but only weakly changes VRAM (biomass).

---

## Minimum viable ant (next logic)

Goal: find the smallest "ant brick" that is still **alive** (can climb above the floor) before we try fancy
farms (Fibonacci / uneven experts / golden split).

**Definition (alive):**

- Passes the rankable gate: `steps >= 30`, `assoc_eval_n >= 512`, `status = ok`
- Shows a real learning slope with longer training (not just a noisy blip)
- Reaches a meaningful margin over chance (example target: `acc_delta >= +0.005` by the long rung)

**Method (ant atom search):**

1) Lock the arena: same dataset, same eval suite, same `eval_n` (>=512), **batch=1**.
2) Run a short step ladder on **E1 only** (single ant):
   - R0: 40 steps (is it moving at all?)
   - R1: 120 steps (is the slope real?)
   - R2: 360 steps (does it keep climbing?)
   - Optional: 1000 steps only for the most promising candidates (saturation check).
3) Shrink the ant size knobs (slot_dim / ring_len) until it dies (flat-at-floor).
4) The smallest alive point becomes the "atomic ant" baseline for the rest of VRA-78B.

### Ant Atom Sweep v0 (pulse check evidence)

Purpose: find the **Minimum Viable Ant (MVA)** by scanning tiny `ring_len/slot_dim` bodies at `batch=1 heads=1`,
then doing a cheap train rung + postmortem CPU eval (high `eval_n` for confidence).

Run tag: `20260208_003849` (agentB, `ant_atom_sweep_v0`)  
Git rev: `41cdd07ee7c58a00ecb56dc623e3b56fbad34c83`

#### Probe grid (batch=1, heads=1, OD1 small)

- 30/30 stable (no OOM/NAN/INF)
- `peak_reserved_ratio` range: 0.001588 to 0.018198
- `throughput_tokens_per_s` range: 54.6 to 63.2

#### Pulse check: `ring_len=64 slot_dim=16` (steps=40 rung)

This is a pulse check only (not a winner declaration).

| ring_len | slot_dim | heads | batch | steps | params | peak_reserved_ratio | tok/s | eval_n | val_range | eval_acc |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 64 | 16 | 1 | 1 | 39 | 6805 | 0.001588 | 60.0 | 8192 | 256 | 0.004761 |

Interpretation:
- chance = `1/256 = 0.003906` (32 / 8192)
- observed = `0.004761` (39 / 8192) = +7 hits vs chance (not significant yet)
