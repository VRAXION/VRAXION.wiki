<!-- Canonical source for the mirrored GitHub wiki page. Sync with tools/sync_wiki_from_repo.py. -->

# Archive — 2026-04-05 Seed Sweep 1..100

This archive leaf preserves the quick **standard base-seed sweep** that GPT ran outside the main repo to map the current seed landscape without changing the canonical code path.

## Status

- **Status:** Confirmed
- **Date:** 2026-04-05
- **Purpose:** preserve the chart, headline metrics, and full seed table in one stable place

## Method

- current normal `evolve_language` setup
- base seeds `1..100`
- `2000` evolution steps per seed
- `stable_final` = mean of **3 fixed 2000-char windows**
- standard derived streams kept intact:
  - projection seed = `seed + 200`
  - SDR seed = `seed + 100`
  - eval seed = `seed + 1000`

## Headline Metrics

| Metric | Result |
|---|---|
| Frequency baseline | **16.9%** |
| Stable mean across 100 seeds | **9.1%** |
| Best seed | **17.5%** (`seed 17`) |
| Worst seed | **0.3%** (`seed 24`) |
| Spread | **17.2pp** |

![GPT Seed Sweep Check 2](seed-sweep-check-2.png)

## Why This Archive Matters

- It preserves a concrete picture of the seed landscape instead of only a prose summary.
- It shows that the current standard path is rugged enough that a single good seed is not representative.
- It gives later timeline entries a stable evidence leaf to point at instead of re-embedding the entire table every time.

## Full Results

| Seed | Score | Seed | Score | Seed | Score | Seed | Score | Seed | Score |
|---|---:|---|---:|---|---:|---|---:|---|---:|
| 1 | 16.4% | 21 | 7.1% | 41 | 6.3% | 61 | 16.9% | 81 | 16.5% |
| 2 | 10.7% | 22 | 14.1% | 42 | 9.7% | 62 | 12.1% | 82 | 1.0% |
| 3 | 9.1% | 23 | 7.1% | 43 | 4.5% | 63 | 6.7% | 83 | 7.7% |
| 4 | 4.1% | 24 | 0.3% | 44 | 3.7% | 64 | 14.8% | 84 | 16.9% |
| 5 | 7.2% | 25 | 3.8% | 45 | 4.5% | 65 | 2.0% | 85 | 8.6% |
| 6 | 4.5% | 26 | 9.1% | 46 | 7.7% | 66 | 3.8% | 86 | 7.5% |
| 7 | 1.1% | 27 | 12.9% | 47 | 3.4% | 67 | 6.7% | 87 | 6.9% |
| 8 | 16.9% | 28 | 7.1% | 48 | 4.6% | 68 | 16.9% | 88 | 16.9% |
| 9 | 6.6% | 29 | 17.0% | 49 | 5.7% | 69 | 16.3% | 89 | 16.9% |
| 10 | 11.8% | 30 | 16.9% | 50 | 7.2% | 70 | 7.2% | 90 | 13.4% |
| 11 | 6.6% | 31 | 3.4% | 51 | 5.7% | 71 | 16.9% | 91 | 16.1% |
| 12 | 15.2% | 32 | 7.6% | 52 | 3.0% | 72 | 6.3% | 92 | 5.3% |
| 13 | 9.3% | 33 | 14.6% | 53 | 0.8% | 73 | 6.1% | 93 | 16.9% |
| 14 | 16.1% | 34 | 8.5% | 54 | 5.3% | 74 | 16.9% | 94 | 7.2% |
| 15 | 6.7% | 35 | 7.2% | 55 | 7.6% | 75 | 9.1% | 95 | 7.6% |
| 16 | 7.5% | 36 | 16.4% | 56 | 7.5% | 76 | 16.9% | 96 | 6.2% |
| 17 | 17.5% | 37 | 7.7% | 57 | 7.2% | 77 | 3.2% | 97 | 1.2% |
| 18 | 3.3% | 38 | 16.9% | 58 | 2.8% | 78 | 10.4% | 98 | 16.8% |
| 19 | 4.5% | 39 | 1.5% | 59 | 10.1% | 79 | 16.9% | 99 | 5.8% |
| 20 | 15.3% | 40 | 4.5% | 60 | 7.2% | 80 | 5.9% | 100 | 14.8% |

## Takeaways Frozen With The Archive

- There is visible structure in the seed map, including a weaker band around `41..60` and denser near-baseline hits after `61`.
- The structure is not clean enough to justify a simple seed formula.
- Practical implication: quick seed sweeps are useful, but stable rerank is still required before promotion or breed decisions.

Back to the main chronology: [Timeline & Archive](Timeline-Archive)
