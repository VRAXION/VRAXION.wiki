# Ant Ratio Frontier (VRA-78)

Last updated: 2026-02-07 UTC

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
