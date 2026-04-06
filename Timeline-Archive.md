# VRAXION Research Process & Archive

This page is the merged research-process and chronology surface for VRAXION. It is designed to be readable as a latest-first timeline while also carrying the run contract behind public evidence: how experiments are described, checked, and retained after the noise is stripped away. The goal is to keep protocol, chronology, and archive residue on one canon page instead of scattering them across a separate process stub and older raw leaves.

## Current Snapshot

| Topic | Current status |
|---|---|
| Canonical public release | [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0) remains the current stable public release. |
| Active internal code path | [`instnct/`](https://github.com/VRAXION/VRAXION/tree/main/instnct) on `main`; public next-step work is converging toward `v5.0.0 Public Beta`. |
| Strongest validated Python evidence | Voltage medium leak remains the strongest public schedule result at `22.11%` peak / `21.46%` plateau. |
| Strongest active Rust signal | `instnct-core` on `v5.0.0-beta`: 10 mutations, CSR skip-inactive, genome save/load, rayon multi-seed search, best reported next-char result **18.5%**. |
| Biggest unresolved line | Context-dependent task learning and a robust, reproducible language-eval stack that can survive seed variance. |
| Freshest big finding | Seed variance is structural enough to deserve its own archive trail; quick and stable reranks both show a rugged search landscape, not a simple lucky-seed story. |

## How To Read This Page

- **Confirmed** means the entry is backed by direct logs, code, charts, releases, or rerunnable evidence.
- **Inferred** means the span is reconstructed from surrounding evidence and is marked as such on purpose.
- **Archived** means the item is historical context, not the live default.
- **Latest Entries** are newest-first and should be the default reading path.
- Large tables and raw evidence can live inside collapsed `<details>` blocks on this page when that keeps the canon surface self-contained.

## Quick Index

- [Current Snapshot](#current-snapshot)
- [Research Protocol](#research-protocol)
- [What Matters Now](#what-matters-now)
- [Milestone Rail](#milestone-rail)
- [Latest Entries](#latest-entries)
- [Public Beta Checklist](#public-beta-checklist)
- [Open Proof Gates](#open-proof-gates)
- [Older Timeline](#older-timeline)
- [Archive Index](#archive-index)
- [Key Terms](#key-terms)
- [Open Gaps / Inferred Spans](#open-gaps--inferred-spans)

## Research Protocol

This is the run contract behind VRAXION results: how experiments are described, checked, and accepted as public evidence.

### At A Glance

- Every meaningful run needs an objective metric, one budget mode, hard fail gates, and a required artifact bundle.
- The minimum evidence bundle is `run_cmd.txt`, `env.json`, `metrics.json`, and `summary.md`.
- A **Current mainline** claim must match code on `main`; everything else belongs under **Validated finding** or **Experimental branch**.

### Run Contract

Every meaningful run must declare:

- an objective metric
- one budget mode
- hard fail gates
- a required artifact bundle

Results outside that contract can still be useful probes, but they should not be promoted as canonical evidence.

### Required Evidence

| Artifact | Purpose |
|---|---|
| `run_cmd.txt` | Exact command and flags used for the run |
| `env.json` | Environment snapshot: OS, GPU/runtime, Python, package versions |
| `metrics.json` | Time series and summary metrics for the run |
| `summary.md` | Human verdict, including PASS/FAIL and the reason |

Optional extras such as checkpoints, plots, CSV exports, or live logs are useful, but they do not replace the core evidence bundle.

For public `main`, bulky raw run dumps should not remain tracked indefinitely once their conclusions are captured in canon surfaces. Preserve them on archive branches or inline `<details>` blocks instead of treating `main` as a results warehouse.

### Fail Gates

| Gate | Trigger |
|---|---|
| OOM / runtime failure | Any out-of-memory or driver/runtime failure invalidates the run |
| NaN / Inf | Any NaN or Inf in tracked metrics invalidates the run |
| Step-time explosion | `p95(step_time) > 2.5 × median(step_time)` |
| Heartbeat stall | No progress after warmup for `max(60s, 10 × median step time)` |
| VRAM guard breach | Peak reserved VRAM exceeds `0.92 × total VRAM` |

These gates apply to probes, sweeps, and training runs alike.

### Sweep Discipline

- Choose exactly one budget mode per sweep: `iso-VRAM`, `iso-params`, or `iso-FLOPs/step`.
- Run the systems curve first: throughput, stability, step-time tails, and resource limits.
- Only run the quality curve after the systems curve is stable.
- Start with a coarse sweep, then rerun the best cells with multiple seeds under the same contract.
- If a result does not reproduce under the same contract, treat it as unconfirmed.

### Status Labels

- **Current mainline** means the setting is actually shipped in code on `main`.
- **Validated finding** means the result is reproducible, but not yet promoted into the canonical code path.
- **Experimental branch** means the direction is active, but should not be described as a default.

Use those labels consistently across the repo front door, the architecture page, this chronology surface, and the Rust beta surface. If code and docs disagree about **Current mainline**, the code wins.

## What Matters Now

- The active public architecture line is [INSTNCT Architecture](INSTNCT-Architecture); older architecture lines are historical context only.
- The strongest current public signals now split on purpose: [Vraxion Home](Home) carries the lean summary, [INSTNCT Architecture](INSTNCT-Architecture) carries implementation-facing status, and this page keeps the historical carry-over.
- The Rust `v5.0.0-beta` line is now substantial enough to deserve chronology treatment alongside the Python mainline, but it is still a beta branch rather than the shipped public default.
- Context-dependent task learning, language-eval stability, and seed-variance management remain the biggest unresolved lines before stronger promotion claims.
- The point of this page is to keep canon, chronology, and evidence discoverable in one place instead of spreading them across prose history, benchmark pages, and orphaned log dumps.

## Milestone Rail

| Era / jump | What changed | Where to read deeper |
|---|---|---|
| Early 2026 — Diamond Code era | Public story still centered on LCX / swarm / external-memory framing before INSTNCT became the active center. | This page, [INSTNCT Architecture](INSTNCT-Architecture) |
| 2026-03-22 — Surface freeze | Canonical docs hardened, archive branches cut, and the active public surface narrowed around English + evidence discipline. | This page, [Vraxion Home](Home) |
| 2026-03-27 to 2026-03-29 — I/O and schedule breakthrough | Tentacle I/O, SDR input, phi overlap, and compact learnable channel results clarified the current public architecture line. | [INSTNCT Architecture](INSTNCT-Architecture), [Vraxion Home](Home) |
| 2026-04-02 to 2026-04-05 — Rust v5 beta foundation | `instnct-core` became a real evolution substrate: owned `Network`, snapshots, full mutation API, CSR acceleration, genome persistence, and multi-seed parallel search. | [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) |
| Current frontier | Language evaluation robustness, seed variance management, and context-dependent task learning. | [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks), [INSTNCT Architecture](INSTNCT-Architecture) |

## Latest Entries

---

### 2026-04-05 — Rust v5 beta hardening, seed variance mapping, and archive discipline

**Status:** Confirmed

**What changed**

- The Rust port crossed from “fast forward pass” into “real evolution substrate”: `NetworkSnapshot`, full 10-op mutation API, CSR skip-inactive, genome save/load, refractory support, and rayon-backed multi-seed evolution all landed in the active beta line.
- Language-eval work exposed seed variance as a first-class problem rather than anecdotal noise.
- A separate GPT quick map of **base seeds `1..100`** showed a rugged landscape with weak and strong bands, not a simple seed formula.

**Why it mattered**

- Multi-seed search became practical enough to treat seed quality as a search problem instead of luck.
- Evidence handling also changed: seed maps, charts, and log extracts now deserve stable archive leaves instead of only living inside transient benchmark prose.

**Evidence**

| Metric | Result |
|---|---|
| Rayon 12-seed run | `1m57s` on 12 cores |
| Best reported Rust next-char result | **18.5%** |
| GPT quick base-seed map mean | **9.1%** |
| Quick map best / worst | **17.5%** (`seed 17`) / **0.3%** (`seed 24`) |

> The important update is not that one seed won; it is that the landscape is visibly rugged enough to justify stable rerank, archive-grade tracking, and multi-seed workflow discipline.

![GPT Seed Sweep Check 2](seed-sweep-check-2.png)

Short excerpt from the seed map:

```text
baseline = 16.9%
mean     = 9.1%
best     = 17.5% @ seed 17
worst    = 0.3%  @ seed 24
spread   = 17.2pp
```

<details>
<summary>Open full quick seed table (1..100)</summary>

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

</details>

**Promotions / Rejections**

- Promoted into the active Rust beta line: genome persistence, rayon multi-seed evolution, and archive-grade seed evidence.
- Not promoted: any claim that there is already a simple “good seed” formula.

**Related pages**

- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks)
- [Vraxion Home](Home)

---

### 2026-04-02 to 2026-04-03 — Deterministic benchmarking and owned Rust `Network`

**Status:** Confirmed

**What changed**

- `v5.0.0-beta` became a clean Rust-port branch with an owned `Network` abstraction, checked propagation, and topology cleanup.
- Deterministic benchmark discipline replaced looser micro-optimization claims: core pinning, repeated runs, noise-floor control, and same-logic comparisons became the standard.
- Several tempting optimizations were re-tested and downgraded from “fast” to “rejected or inconclusive”.

**Why it mattered**

- This was the shift from “bench anecdotes” to reproducible performance claims.
- It also turned `instnct-core` into a library surface that could safely absorb snapshots, mutation API, persistence, and later multi-seed search.

**Evidence**

- `Network` landed as an owned topology + params + state object with deterministic hand-calculated tests.
- H=1024 throughput improved after redundant edge storage was removed.
- AVX2, edge sorting, and PGO claims were all re-checked under deterministic harness rules instead of being trusted from noisy runs.

**Promotions / Rejections**

- Promoted: deterministic benchmark policy, topology cleanup, owned `Network`.
- Rejected or downgraded: early overstated micro-optimization claims that did not survive controlled reruns.

**Related pages**

- [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks)
- [Research Process & Archive](Timeline-Archive)

---

### 2026-03-29 — Compact parameter stack, learned channel, and breed breakthrough

**Status:** Confirmed

**What changed**

- Wave/freq/phase learning was overturned: frozen random temporal diversity beat learnable freq/phase, and the line was compressed into a compact per-neuron `channel`.
- The compact parameter stack became much clearer: mask + polarity + theta + channel carry the learnable burden; decay and rho moved toward fixed/baked roles.
- `breed + crystallize` hit **24.4%**, becoming the first reported result to beat the best fixed schedule line of that phase.

**Why it mattered**

- This was the point where the architecture stopped paying rent for several expensive floating control surfaces and moved toward a smaller, more evolvable parameterization.
- It also showed that consensus structure plus pruning could beat pure single-line mutation search.

**Evidence**

| Signal | Result |
|---|---|
| Learnable channel | **23.8%** |
| Breed + crystallize | **24.4%** |
| Reverse-heavy schedule | `20.8%` and strong structural role |

<details>
<summary>Compact parameter stack carry-over</summary>

| Finding | Signal |
|---|---|
| Theta int4 | `15.6%` vs float `13.5%`; compact discrete theta beat float search |
| Theta Pareto | 1-bit `10.1%`, 2-bit `12.7%`, 4-bit `15.6%`; float32 was dominated |
| Rho fix | fixed `0.3` hit `14.5%`, close to int4 `15.2%` and ahead of float `14.1%` |
| Decay fix | fixed `0.16` held `19.4%` vs learnable `20.8%`, showing small fixed tradeoffs could buy huge simplicity |
| Binary wave | `21.4%`; 2-bit wave types outperformed heavier temporal parameterizations |
| Learnable channel | `23.8%`; one compact `channel` byte beat the older freq/phase stack |
| Reverse-heavy schedule | `20.8%`; `enhance/reverse/mirror` made topology shaping visibly stronger |
| Breed + crystallize | `24.4%`; consensus structure plus pruning beat the best single-line fixed schedule |
| Big ReLU controller | `23.6%`; learned phase transitions got close to the fixed schedule line but did not clearly replace it |

</details>

<details>
<summary>Negative controls and doctrine carry-over</summary>

- `Tree-Wired Scaffold Init` reached `15.6%` versus random 5% prefill at `22.4%`; structured beauty kept losing to evolvable chaos.
- `Learnable Schedule (empty start)` reached `14.9%` with only `89` edges; quality-per-edge was impressive, but the line still trailed the stronger prefill schedule family.
- The `Navigable infinity principle` hardened here: compact discrete or fixed controls consistently beat wider continuous alternatives on the core sweeps of that phase.

</details>

**Promotions / Rejections**

- Promoted: compact channel-centric temporal specialization as a serious architecture line.
- Rejected: learnable freq/phase as a practical public default.

**Related pages**

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Vraxion Home](Home)

---

### 2026-03-28 — Phi overlap and richer output readout become the public center

**Status:** Confirmed

**What changed**

- Output-dimension sweeps, phi-style proportioning, and overlap experiments converged into the strongest public architecture story of that week.
- `output_dim=160` and then phi overlap pushed the architecture to new reported peaks.
- The public framing shifted from “more hidden is always better” to “the overlap/readout geometry matters more”.

**Why it mattered**

- It clarified that the network’s representational bottleneck sat at the I/O and overlap geometry, not just raw neuron count.
- It also reinforced the asymmetry that sparse input + smooth output is the winning public pattern.

**Evidence**

- Output dim sweep found **20.0%** at `out_dim=160`.
- Phi overlap reached **20.8%**.
- Multi-seed confirmation and scale sweep made the result harder to dismiss as a one-off.

<details>
<summary>Overlap and output carry-over</summary>

| Finding | Signal |
|---|---|
| Output-dim sweep | `out_dim=160` peaked at `20.0%`; multi-seed mean `18.2%` with `0.6%` std |
| Scale sweep | `0.625` output ratio held across H=`128/192/256/384`, keeping the phi-style downshift alive beyond one size |
| Phi overlap | `20.8%` at H=256 with in=out=158 and overlap=60; zero dedicated hidden neurons were needed |
| Language-aware output projection | `FREQ_ORDER=22.4%` beat `BIGRAM_SVD=21.8%` and random `20.8%`; output topology had to respect target distribution |
| Full overlap | `14.7%` vs phi overlap `20.8%`; too much overlap added noise instead of signal |
| Direct 256 output | `7.1%`; slow, too few accepts, and worse than projection-based readout |
| Later input confirmation | SDR phi overlap stayed best at `22.4%`, ahead of FREQ `12.3%` and one-hot `9.5%` |

</details>

**Promotions / Rejections**

- Promoted: phi overlap as the key active public architecture finding of that moment.
- Rejected: direct 256 output and repeated binary-output simplifications as practical defaults.

**Related pages**

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Vraxion Home](Home)

---

### 2026-03-27 — I/O architecture overhaul makes sparse-in / dense-out the live line

**Status:** Confirmed

**What changed**

- Tentacle I/O beat holographic projection.
- SDR input beat the other tested input encodings and was baked into the Python stack.
- Charge readout beat state readout, and learnable theta opened the next quality jump.

**Why it mattered**

- This was the public evidence pivot that made the present I/O story legible.
- It also killed several cleaner-looking but weaker representations before they could pollute the active architecture line.

**Evidence**

| Result | Outcome |
|---|---|
| Tentacle I/O vs holographic | `4.7%` vs `1.2%` |
| SDR input | **7.3%** |
| Learnable theta | **14.1%** |
| Charge readout vs state | `14.1%` vs `10.3%` |

<details>
<summary>I/O sweep carry-over</summary>

| Finding | Signal |
|---|---|
| Tentacle I/O vs holographic | `4.7%` vs `1.2%`; random 5% prefill + BFS tentacles beat both holographic projection and structured resonator init |
| 8-bit binary I/O baseline | `0.2%` vs `4.4%` for 64-dim projection; compact binary I/O starved the architecture of signal richness |
| SDR input | `7.3%` vs random `4.4%`; sparse distributed input cleaned up the routing problem enough to become the live Python default |
| Random vs SDR output | random 64-dim out `7.3%` vs SDR out `3.4%`; sparse-in / dense-out became the winning asymmetry |
| Learnable theta | `14.1%` vs fixed theta `7.3%`; low-start full-resample theta clearly beat fixed thresholds |
| Charge readout | `14.1%` vs state `10.3%`; charge stayed the richer readout surface even though spikes remained load-bearing internally |
| 8-bit I/O v2 | 8-bit in + random 64 out reached `9.1%`, but SDR input still won cleanly and 8-bit in + 8-bit out stayed dead at `0.0%` |

</details>

**Promotions / Rejections**

- Promoted: SDR input and asymmetric sparse-in / dense-out architecture.
- Rejected: 8-bit binary I/O as a public path.

**Related pages**

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Vraxion Home](Home)

---

### 2026-03-22 to 2026-03-26 — English evidence board hardens around schedules, controls, and edge format

**Status:** Archived

**What changed**

- The English line settled around a conservative public recipe while multiple side branches competed on schedules, mutation rules, decay handling, and edge representation.
- Voltage medium leak, decision-tree control, and sign+mag magnitude resample became the strongest historical schedule/control/edge-quality results of that phase.
- Several side probes clarified what not to over-promote: potential-aware fitness, controller-heavy alternatives, and codepath variants could score locally without displacing the simpler public line.

**Why it mattered**

- This was the last phase where a separate evidence-board page still made sense; the surviving signal now lives here as chronology instead of as a standalone hub.
- It explains why the public English line stayed relatively conservative even while stronger-looking local variants kept appearing around it.

<details>
<summary>English schedule and mutation carry-over</summary>

| Finding | Signal |
|---|---|
| Flip mutation | `+1.89%` over float weight perturbation on English 1024n |
| Low theta + `INJ_SCALE=1.0` | `12.91%` vs `11.01%`; smaller scale and lower theta beat the harsher baseline |
| 8 ticks + current English candidate schedule | `8` ticks beat `6`, and the line settled on `2 add / 1 flip / 5 decay` for the public English recipe candidate |
| Decay resample mutation | full single-neuron resample in `[0.01, 0.5]` beat local perturbation and produced differentiated decay bands |
| Voltage medium leak schedule | strongest historical schedule result at `22.11%` peak / `21.46%` plateau |
| Decision-tree schedule | `20.05%` at `156` edges, the strongest compact learnable control policy of that phase |
| Sign+mag + magnitude resample | `18.69%` at `155` edges (`q=0.121`), the best quality-per-edge result in the edge-format sweep |

</details>

<details>
<summary>Legacy architecture side branches and negative controls</summary>

| Finding | Signal |
|---|---|
| Potential-aware fitness | standard `14.1%` beat both weighted variants (`11.3%`, `8.3%`); false positives through the projection surface made the idea too brittle |
| Claude vs Gemini `graph.py` A/B | Claude `14.1%` beat Gemini `11.3%`; C19 clip and batch refractory remained load-bearing |
| Control neurons / binary toggles | `15.8%` / `14.9%`; controller-heavy meta-learning still lost to the simpler fixed schedule line |
| C edge port | `95K` tokens/sec vs Python `3.2K` — a `29.4x` speedup, but as an edge-side branch rather than the public default |

</details>

## Older Timeline

### Early 2026 — Diamond Code Era

**Status:** Archived

**What changed**

- Diamond Code / LCX dominated the public architecture story before INSTNCT became the active center.
- External memory, dreaming, observability, and Goldilocks-style probes were still the visible front line.
- The surviving signal from that phase now lives here as chronology, not as a current architecture recommendation.

**Why it mattered**

- This is the historical substrate that the later INSTNCT line replaced rather than a current public recommendation.

### Early Feb 2026 — Research intake wave around swarm scaling, memory stability, and dimensionality

**Status:** Archived

**What changed**

- Early intake pages gathered swarm scaling postmortems, memory stability research, and biological dimensionality arguments while the public architecture line was still unsettled.
- The swarm/bus postmortem had already started collapsing “more beings / wider bus” into later bounded-bandwidth and stable-semantics doctrine.
- VRA-43 and dimensionality notes kept the theory pressure alive even before the architecture surface was clean enough to promote durable claims.
- A first explicit "resolution over reshuffling" doctrine also formed here: keep the global interface fixed-width, prefer local checkpoint-time refinement over global rewiring, preserve stable address semantics, and recover state from explicit pointers before broad rescans.

**Why it mattered**

- This was an intake layer underneath later doctrine, not doctrine itself.
- It explains why a small number of research pages still remain as hidden archive despite no longer being part of the canon stack.
- It was also the clearest early statement that scaling should mean bounded-bandwidth resolution plus deterministic recovery, not just wider buses or repo-wide reshuffling.

### 2026-02-08 to 2026-02-10 — Swarm sprint, AGC diagnostics, and pre-INTSNCT consolidation

**Status:** Archived

**What changed**

- A 34-session sprint established the AGC diagnostic campaign, pushed the architecture away from older GRU-style framing toward `think_proj`, and made dashboard-style observability mandatory.
- Swarm topology, ant-ratio exploration, GPU scaling, and visualization concepts were still first-class workstreams.
- VRA-78 frontier scans explicitly separated GPU "biomass" pressure from expert-count "brain mass", ranking swarm-era expert layouts against device-fit limits rather than treating head count as a free scaling knob.
- Early legacy probes also established that depth plus embedding capacity, not dual-pointer ornamentation, unlocked addition and small multi-task learning, while simplified phase embeddings outperformed mathematically cleaner Mobius-style variants.
- Platinum-code-era consolidation reached the point where several older concepts were already being triaged into keep / discard / migrate buckets.

**Why it mattered**

- This was the last dense burst before the wiki and architecture surfaces started splitting proof, doctrine, and raw sprint logs into cleaner layers.
- It also marks one of the earliest explicit capacity-budget framings later inherited by cleaner architecture budgeting, even though the swarm-era artifact pages themselves were retired.
- It was also an early lesson that learnability beat elegance: the project kept whichever inductive bias actually trained, even when the mathematically prettier formulation lost.

<details>
<summary>Legacy probe carry-over</summary>

| Legacy probe | Historical takeaway |
|---|---|
| Addition ablation | depth + embedding capacity mattered more than dual-pointer ornamentation |
| Minimal multi-task model | a compact 128D / 2-layer line was enough to solve small arithmetic/logical tasks |
| Mobius vs simplified phase | simplified phase embeddings beat the more mathematically "correct" Mobius variant |

</details>

### 2026-02-14 to 2026-02-18 — Diamond Code v3 consolidation and bottleneck redesign

**Status:** Archived

**What changed**

- VRAM leak bugs, detach mistakes, and observability gaps were identified and fixed during the Diamond Code v3 consolidation sprint.
- Score-margin telemetry, LCX bottleneck design, and one-level LCX architecture decisions were hardened during this period.
- Goldilocks Nano / Goldilocks Ant, binary-bits encoding, and the first major parameter-efficiency push became the dominant direction by 2026-02-18.
- A larger probe wave locked the LCX read path into a two-layer C19 squeeze around a 10:1 bottleneck at D=6180, with read-only LCX and non-residual/no-norm variants beating more ornamental alternatives.
- Binary-bits encoding beat byte-token baselines on parameter efficiency, and a pre-beta 4096D harvest showed a sharp late crystallization phase plus one-level LCX dominance.
- Theme-based dialogue training switched from opaque `.traindat` streams to explicit JSONL input/output pairs, with curriculum/gist mixing and alternating input/output positions as the training format.

**Why it mattered**

- This is the bridge between the older LCX-heavy story and the later insistence on compact, testable, architecture-facing claims.
- Several later doctrine pages inherited their evidence discipline from this consolidation window even though the architecture itself was later superseded.
- It also marked an early move toward more inspectable data contracts and clearer training semantics, even though the whole theme-training surface stayed in the pre-INSTNCT lineage.
- It converted a pile of aesthetic defaults into measured rules and helped kill the multi-level LCX story in favor of one-level-plus-grow.

<details>
<summary>Diamond Code v3 probe carry-over</summary>

| Finding | Historical takeaway |
|---|---|
| 2x618 C19 bottleneck | the learned squeeze, not raw width, carried LCX integration |
| Binary-bits vs byte-token | binary-bits was dramatically more parameter-efficient at edge scale |
| Pre-beta 4096D harvest | phase transition near step 945 and only L0 active, reinforcing one-level-first design |

</details>

### 2026-02-19 — Probe ladder and cold-brain sweep burst

**Status:** Archived

**What changed**

- A dense probe burst tested cold-brain activation, depth, learning rate, attention temperature, state EMA, jump tau, LCX tau, top-k, and undetach behavior on small deterministic harnesses.
- The cold-brain ladder mostly closed obvious low-cost hyperparameter questions instead of revealing a single dominating fix.
- A dedicated LCX bootstrap probe showed that LCX slightly hurts cold training on tasks the brain can already solve alone, while still bootstrapping routing behavior in parallel.
- Slot count made no meaningful difference to bootstrap speed or accuracy in the cold regime, so the real issue was when to enable LCX, not how many slots to expose.
- A focused top-k sweep then showed that retrieval count barely moved accuracy at small slot counts, but at 1000 slots `k=2` matched or beat higher values while running much faster.
- The output of this day became a pile of narrow probe leaves rather than durable doctrine.

**Why it mattered**

- This is the clearest example of why raw probes now live as hidden archive pages instead of canon surfaces.
- The useful signal was mostly eliminative: which knobs were flat, which fixes were overclaimed, and which bottlenecks were probably elsewhere.
- It was also one of the clearest arguments for progressive training: let the brain learn first, then switch LCX on after the base path is stable.
- It explained why several earlier CPU probes looked inconclusive: the harness was testing LCX before the model had a chance to bootstrap cleanly.
- It also killed one of the more aesthetic but weak defaults: phi-derived `top_k=6` lost to the simpler `k=2` operating point once speed and robustness were measured together.

<details>
<summary>LCX bootstrap mini table</summary>

| Config | mean_tail | Reading |
|---|---|---|
| `tt0_noLCX` | **1.0000** | perfect on the trivial baseline task |
| `tt1_50slots` | 0.9935 | slight LCX drag, routing still bootstraps |
| `tt1_500slots` | 0.9932 | same story; slot count did not matter |

</details>

<details>
<summary>LCX top-k mini table</summary>

| k | mean_tail | seed_gap | s/step | Reading |
|---|---|---|---|---|
| 1 | 0.811 | 0.007 | 0.47s | faster, but noisier and borderline weaker |
| **2** | **0.816** | **0.003** | **0.61s** | locked floor |
| 4 | 0.815 | 0.001 | 0.95s | similar quality, slower |
| 6 | 0.813 | 0.002 | 1.29s | slower baseline, no quality gain |

- Final production reading: `k=2` kept the same quality band while cutting LCX retrieval cost by roughly 2.1x versus `k=6`.

</details>

### 2026-02-20 to 2026-02-22 — LCX bottleneck, contamination, and plateau diagnosis

**Status:** Archived

**What changed**

- BN width, D ablation, depth, bootstrap, LCX write-strategy, catastrophic-forgetting, and plateau probes converged on a harsher picture of memory-side behavior.
- LCX whiteboard underperformance was traced to cross-batch contamination and weak write-selection signal rather than a clean universal scaling win.
- A dedicated bottleneck-width series then showed that the D=2048 choke was a pipe-width problem rather than a brain-width problem: widening the BN pipe let D=2048 match D=4096-class results at far lower parameter cost.
- The same series showed that the learned squeeze transform was essential: no-BN and single-layer full-width variants underperformed, while a 2:1 BN:bits ratio emerged as the production sweet spot.
- A stressed D-ablation then showed that 8-bit I/O had been hiding the real dimension question: under 200-bit pressure D=2048 clearly choked, while D=4096, D=6180, and D=8192 all escaped the bottleneck.
- Above that choke point, larger D mostly changed learning trajectory rather than final quality: D=6180 led earlier, while D=4096 and D=8192 accelerated later and finished in the same narrow tail band.
- A full-scale depth probe showed that shallower stacks beat deeper ones across both easy and hard tasks, locking `depth=2` and killing the older golden-ratio depth aesthetic.
- The depth result sharpened the interpretation that LCX carried the real integration burden while the processing stack mostly acted as translation/plumbing.
- Write-strategy probes showed that the whiteboard mechanism could help when reads stayed relevant, but random-batch training turned it into a contamination channel rather than a reliable memory boost.
- Evolutionary selection and raw-overwrite variants failed to rescue the effect, shifting attention from "how do we write?" to "how do we preserve read relevance across batches?"
- The curriculum-transition failure was eventually traced away from simple replay lore toward a three-factor optimization stack: too-low LR, LCX noise from random init, and the extra overhead of the full SwarmByteRingModel.
- The early offset-selectivity theory was investigated hard, but later probes showed echo256 was learnable without explicit position encoding; the real failure mode was optimization and interference, not a hard architectural impossibility.
- The first real GPU English-text training run on FineWeb-Edu still showed the brain could learn, but LCX-on variants and eval-time sweeps exposed how fragile the story was.

**Why it mattered**

- This window explains the shift from “LCX as obvious scaling win” to a much more adversarial attitude toward memory-side claims.
- It also marks the last major English-training result in the pre-INSTNCT architecture family before the public center moved elsewhere.
- It was the cleanest evidence that LCX read quality depended on the translation pipe, not just on making the whole model bigger.
- It also exposed a future scaling trap: the old fixed `D/10` rule would eventually collapse to a 1:1 pipe at higher bit widths, so bottleneck sizing had to become capacity-aware rather than aesthetic.
- It turned the D question from "which size wins?" into a more precise diagnosis: once the bottleneck ratio cleared the choke zone, wider brains alone stopped being the main limiter.
- It also preserved the historical reason D=6180 stayed in the public line: not because it crushed D=4096 empirically, but because it sat in the safe band while keeping the golden-ratio framing and reasonable VRAM.
- It turned a vague architecture hunch into a concrete resource win: fewer params, less VRAM, and slightly better quality by making the stack shallower instead of deeper.
- It also gave the clearest mechanistic explanation for why LCX-on variants kept underdelivering in practice: the issue was read-side relevance across batches, not just the write formula.
- That diagnosis is what made later sleep / double-buffer style consolidation ideas feel like engineering follow-through instead of pure metaphor.
- It also prevented the project from overfitting to the wrong story: the event looked like pure catastrophic forgetting, but the actual stack mixed negative transfer, slow learning, and LCX-induced noise.
- That revision tightened later curriculum doctrine: test learnability and optimization first, then talk about replay, distillation, or anti-forgetting machinery.

<details>
<summary>Processing depth mini table</summary>

| Depth | Params | VRAM | Final acc | Reading |
|---|---|---|---|---|
| 1 | 12M | 1.3G | 53.6% | converged fast but chosen as too minimal |
| **2** | **50M** | **2.0G** | **53.2%** | locked compromise |
| 6 | 203M | 4.6G | 52.1% | slower, larger, and worse |

- Reported savings versus `depth=6`: roughly 153M fewer params, 2.6G less VRAM, and about 23% faster throughput.

</details>

<details>
<summary>D-ablation mini table</summary>

| D | Tail acc | VRAM | Reading |
|---|---|---|---|
| 2048 | 50.39% | 0.5 GB | choked at 1.0:1 |
| 4096 | 50.63% | 1.1 GB | late accelerator |
| **6180** | **50.60%** | **2.0 GB** | early leader, later plateau |
| 8192 | 50.67% | 3.1 GB | late accelerator, no clear practical win |

- Key takeaway: `D >= 4096` beat `D=2048` clearly, but `D=4096 / 6180 / 8192` stayed statistically close at the tail.
- This kept `D=6180` as a historical operating point inside the safe band rather than a decisive empirical knockout.

</details>

<details>
<summary>Catastrophic-forgetting root-cause stack</summary>

| Factor | Impact | Reading |
|---|---|---|
| LR too low | -19.9% | strong contributor, but not fatal alone |
| LCX noise from random init | -12.8% | major interference source |
| Architecture overhead | -6.4% | real but smaller tax |
| **Total explained** | **~39%** | layered optimization/interference failure |

</details>

<details>
<summary>Why the first offset-selectivity theory was revised</summary>

- Early inspection made the failure look like an architectural position/offset problem.
- That hypothesis was useful as a probe generator, but later position-encoding tests showed echo256 could be learned without explicit positional machinery.
- The mini model learned the task cleanly; the full model failed mainly because optimization and LCX-side interference buried the signal.
- The final diagnosis therefore moved from "architecturally impossible" to "learnable, but easy to sabotage with bad training conditions."

</details>

<details>
<summary>Supporting probes</summary>

- Position encoding: no meaningful gain on the mini probe.
- LR ablation: a major contributor, but not the whole failure.
- Real-model ablation: the architecture cleared; LCX added substantial noise from random init.
- Weight decay: effectively irrelevant on this task.

</details>

<details>
<summary>Bottleneck width mini table</summary>

| Config | Tail acc | Reading |
|---|---|---|
| no BN | 50.13% | raw LCX add was basically unusable |
| BN=204 | 50.39% | native `D/10` pipe, still choked |
| **BN=409** | **50.64%** | sweet spot, matched D=4096-class result |
| BN=618 | 50.63% | no real gain beyond 2:1 |

- Key takeaway: `D=2048 + BN=409` reached `D=4096`-level quality with far fewer params, proving the pipe was the limiter.

</details>

<details>
<summary>LCX write-strategy mini table</summary>

| Probe | Core result |
|---|---|
| Evo whiteboard | no real gain; selection behaved like a coin flip |
| Fixed batch | clear gain; cross-batch contamination confirmed |
| Snapshot tournament | whiteboard content did matter once held against fixed weights |
| Raw writes | write rule barely mattered; read relevance stayed the real problem |
| Double-buffer | emerged as the proposed fix direction |

</details>

### 2026-02-26 — Hidden/slot split and v4 precompute sprint

**Status:** Archived

**What changed**

- Training-run analysis turned up major GPU bottlenecks in the v4 line.
- On 2026-02-24, parameter sweeps locked the byte-granular baseline around `B=8`, `D=256`, and `M=256`-class ring sizing, while showing throughput was constrained by the sequential `T x N` loop rather than raw VRAM.
- Two optimizations landed: precomputed attention weights and the hidden_dim / slot_dim split.
- The split architecture dramatically reduced ring-clone VRAM pressure and reset the next training configuration around a more explicit capacity model, separating expert-brain width from ring-memory width.

**Why it mattered**

- This was the point where raw GPU systems work started feeding into cleaner architecture budgeting rather than ad hoc scaling.
- It was the first clean bridge from sweep-heavy parameter tuning into explicit capacity budgeting in the v4 line.
- The result belongs to the historical pre-INSTNCT line, but it is still part of the path that produced the later evidence discipline.
- It also clarified that several apparent "scaling" questions were really throughput and memory-layout questions rather than evidence for widening the whole system.

<details>
<summary>Locked v4 baseline and 2026-02-26 split</summary>

| Field | Locked value / decision |
|---|---|
| Input width `B` | `8` (byte-granular baseline) |
| Legacy width `D` | `256` sweep winner before hidden/slot split |
| Ring size `M` | `256` for `seq_len <= 128`; scale with longer sequences |
| Expert count `N` | `6` sweep winner, later reduced to `2` after the split for roughly 3x speed at less than 2% loss cost |
| Hidden width | `hidden_dim = 4096` |
| Ring-cell width | `slot_dim = 32` |
| Other locked defaults | `R=2`, `S=0.05`, `Je=0.9`, `Jw=0.1` |

- Ticket context: [#106](https://github.com/VRAXION/VRAXION/issues/106), [#107](https://github.com/VRAXION/VRAXION/issues/107), and [#108](https://github.com/VRAXION/VRAXION/issues/108).
- Precomputed attention weights landed alongside the split and were recorded as roughly a 40% speedup with bit-identical outputs.

</details>

<details>
<summary>Key v4 sweep tables</summary>

**Input width sweep at `D=256` (GPU, echo task)**

| B | D/B ratio | best_loss | converged? |
|---|---|---|---|
| **8** | 32x | **0.924** | yes |
| 16 | 16x | 1.159 | no |
| 32 | 8x | 1.298 | no |
| 64 | 4x | 1.755 | no |
| 128 | 2x | ~2.1 | no |

**Slot-width sweep**

- `D=256` was the best loss point (`0.304`).
- `D > 256` still fit in VRAM, but degraded under the available step budget; memory was not the binding constraint.

**Expert-count sweep**

| N | best_loss | note |
|---|---|---|
| **6** | **0.2656** | best quality |
| 2 | 0.2708 | close result, roughly 3x faster |

**Ring-size sweep at `seq_len=64`**

| M | echo | delay_echo |
|---|---|---|
| 32 | 0.502 | 0.566 |
| 64 | 0.380 | 0.383 |
| 128 | 0.282 | 0.303 |
| 256 | 0.269 | 0.290 |
| 512 | 0.272 | 0.280 |

- Working rule: `M >= 2 x seq_len`.

</details>

### 2026-03-21 — Canonical Docs & Schedule Research

**Status:** Archived

**What changed**

- Repo-tracked docs became canonical and the GitHub wiki became the mirror surface.
- Schedule-control work became the main live research frontier.
- Roadmap, theory, archive, and glossary roles collapsed into a single timeline-style public surface.

**Why it mattered**

- This was the documentation governance pivot that made later consolidation possible.

### 2026-03-22 — Recipe Consolidation & Surface Freeze

**Status:** Archived

**What changed**

- Triangle convergence distilled into the fixed English recipe: `2 add / 1 flip / 5 decay`.
- Sign+mag edge representation became the best quality-per-edge evidence line of that phase.
- Task-learning experiments started displacing the older swarm line.
- Surface freeze and archive branches were cut ahead of the public beta push.

**Why it mattered**

- This narrowed the tracked public surface and made archive discipline a first-class rule.

### 2026-03-25 — Resonator Theory

**Status:** Archived

**What changed**

- Resonator Chamber theory was formalized with FlyWire validation.
- The public theory framing locked onto destructive interference as the fixed-point mechanism.

**Why it mattered**

- This is the major theory milestone connecting the public architecture line to biological-scale evidence.

## Retired Surfaces and Replacements

<details>
<summary>Open retired surface map</summary>

| Retired surface | What it was | Why it was retired | Replacement |
|---|---|---|---|
| `Glossary` | Standalone terminology page | The useful live terms were short enough to live inline with the canon chronology surface. | `Key Terms` on this page |
| `Legacy Vault` | Archive index / historical directory | The archive index role was more useful as a curated timeline than as a standalone vault page. | This page |
| `Hypotheses` | Open-question tracker | Active public open questions were already coupled to current status and promotion gates. | `Open Proof Gates` on this page |
| `Theory of Thought` (original) | Legacy theory / hypothesis ledger | The original was retired as it no longer described the active architecture. | [Theory of Thought](Theory-of-Thought) |
| `Chapter 11 - Roadmap` | Public roadmap/status page | The project needed one canon chronology surface, not a separate roadmap page. | This page |
| `Diamond Code v3 Architecture` | Earlier architecture hub | It no longer described the active VRAXION architecture line. | [INSTNCT Architecture](INSTNCT-Architecture) and this page |
| `Proven Findings` | Earlier evidence hub | Its current-summary role was split between the front door, the architecture page, and the chronology carry-over. | [Vraxion Home](Home), [INSTNCT Architecture](INSTNCT-Architecture), and this page |

</details>

## Public Beta Checklist

### Already in place

- [`v4.2.0`](https://github.com/VRAXION/VRAXION/releases/tag/v4.2.0) exists as the current latest stable GitHub release on `main`.
- Repo front door, wiki Home, and the public framing already separate current canon from the next public milestone.
- CI and public-surface checks already exist.
- The public surface has already been narrowed so English remains the first-class lane while task-memory and GPU stay secondary.
- Contributor and safety posture already exist through the repo’s policy documents and reporting paths.

### Still planned before Public Beta

- Tighten the newcomer path with a beta-grade quickstart and explicit known-limitations language.
- Improve public intake so bug reports, usage questions, and security reports route cleanly under higher traffic.
- Keep canonical code, validated evidence, and experimental work visibly separated as outside traffic increases.

## Archive Index

| Category | What lives there now | Link |
|---|---|---|
| Seed variance evidence | Quick base-seed map `1..100`, chart, metrics, and full table are now embedded directly on this page. | [This page](Timeline-Archive) |
| Rust beta surface | Validation checkpoints, design decisions, performance claims, and overnight language-eval evidence | [Rust v5 Beta Surface](v5-Rust-Port-Benchmarks) |
| Historical session summaries | The February sprint and Diamond Code era are now summarized in `Older Timeline`; the raw day logs were retired after summary capture, and the retained public record now lives here. | [Older Timeline](#older-timeline) |
| Probe result surfaces | Historical probe carry-over from the Feb 8-22 windows is now summarized directly on this page, with the most durable details preserved inline. | [This page](Timeline-Archive) |
| Research intake surfaces | The early-Feb intake wave and the retained v4 parameter-sweep tables are now embedded directly on this page. | [This page](Timeline-Archive) |
| Legacy chapter stubs | Archived stubs from the older chapter system; durable doctrine has already been promoted into canon pages such as this page and `INSTNCT Architecture`. | [Research Process & Archive](Timeline-Archive) |

## Hidden Archive Policy

- Keep a raw page only if it still carries unique config, ticket, source, script, or long-form result detail that is not safely compressed into canon prose.
- Demote raw pages out of the primary stack and point back to the canon replacement surface.
- Delete only stub pages or pages whose durable content has already been migrated.
- If a hidden archive page and a canon page disagree, the canon page wins.

## Update Rule

When a new important finding lands, update this page in this order:

1. Add the new entry at the top of `Latest Entries`.
2. Mark it `Confirmed`, `Inferred`, or `Archived`.
3. Keep `What changed` to 2-3 bullets and `Why it mattered` to 1-2 bullets.
4. Add one inline evidence object: excerpt, chart, table, or image.
5. If the raw artifact is bigger than the entry, create or update a dedicated archive leaf and link it.
6. If the finding changes canon, say so explicitly under `Promotions / Rejections`.
7. If it stays experimental, say that explicitly too.

## Open Proof Gates

| Topic | What still must be proven | What promotion would mean | Current status |
|---|---|---|---|
| Context-dependent task learning | Show that word-pair memory, framed tasks, and windowed input gains hold under reruns and stronger evaluation without collapsing back to context-free behavior. | Promote the task-learning line from active frontier to validated finding, and make it the next serious architecture-update candidate. | Active |
| Input-window promotion | Show that `w=2` superposition keeps winning across reruns and task families without creating unstable overflow or masking effects. | Promote a windowed injection policy from evidence into the current recipe discussion. | Active |
| Voltage-aware schedule pressure | Show that a voltage-style schedule policy wins on plateau accuracy under confirmation reruns, not only on isolated peaks. | Promote the policy from interesting schedule evidence to a stronger recipe candidate. | Active |
| Compact learnable schedule control | Show that a low-parameter learnable controller, such as the 3-angle tree, can match or beat the best fixed schedules without unstable drift or overflow. | Promote the controller from exploratory mechanism to validated schedule candidate. | Active |
| Edge representation promotion | Show matched-budget reruns that sign+mag + magnitude resample keeps its quality-per-edge advantage and justifies changing the current English candidate. | Promote a new edge format / mutation policy into the current recipe line instead of leaving sign+mag as evidence only. | Active |
| Decay resample promotion | Show that single-neuron decay resample in `[0.01, 0.5]` keeps winning over local perturbation across reruns and budgets. | Promote the resample mutation policy into the current recipe line. | Active |
| Low-theta / low-scale generalization | Re-run `INJ_SCALE=1.0` with low theta against the stronger current English recipe stack instead of the older baseline only. | Promote the low-scale line from older validated evidence into the current recipe discussion. | Active |

## Key Terms

<details>
<summary>Open key terms</summary>

**Current mainline**
What is actually shipped in code on `main`. If a public page and the code disagree about current behavior, the code wins.

**Validated finding**
An experiment-backed result that has not yet been promoted into the canonical shipped code path.

**Experimental branch**
An active build target, design direction, or beta line that is not the live public default.

**Confirmed**
Backed by direct evidence such as logs, code, charts, releases, or a reproduced run.

**Inferred**
Reconstructed from surrounding evidence; useful, but explicitly not first-hand proof.

**Archived**
Historical context preserved for lookup, not a current default or active public recommendation.

</details>

## Open Gaps / Inferred Spans

### Between 2026-03-30 and 2026-04-01 (Inferred)

The public evidence suggests a transition period rather than a single headline discovery: work appears to have shifted from Python-side architecture gains into Rust-port stabilization and benchmark methodology hardening. This inference is based on the abrupt change in artifact type between the 2026-03-29 architecture cluster and the 2026-04-02/03 Rust-port benchmark cluster.

### Archive migration still incomplete

Several probe leaves, research-intake pages, workbench-era notes, and benchmark-era raw dumps still live as separate historical pages instead of being fully summarized or retired. This page is the canon chronology surface and should keep absorbing signal-level summaries, but the raw source pages should only disappear once their unique ticket/config/source value is safely captured elsewhere.
