<!-- Canonical source for the mirrored GitHub wiki page. Sync with tools/sync_wiki_from_repo.py. -->

# VRAXION Timeline & Archive

This page is the new dual-mode chronology surface for VRAXION. It is designed to be readable as a latest-first timeline while also serving as a stable archive index for logs, charts, screenshots, and raw evidence leaves.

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
- **Archive Index** links to stable evidence leaves so raw artifacts do not have to live inline forever.

## Milestone Rail

| Era / jump | What changed | Where to read deeper |
|---|---|---|
| Early 2026 — Diamond Code era | Public story still centered on LCX / swarm / external-memory framing before INSTNCT became the active center. | [Project Timeline](Release-Notes), [INSTNCT Architecture](INSTNCT-Architecture) |
| 2026-03-22 — Surface freeze | Canonical docs hardened, archive branches cut, and the active public surface narrowed around English + evidence discipline. | [Project Timeline](Release-Notes), [Validated Findings](Validated-Findings) |
| 2026-03-27 to 2026-03-29 — I/O and schedule breakthrough | Tentacle I/O, SDR input, phi overlap, and compact learnable channel results clarified the current public architecture line. | [INSTNCT Architecture](INSTNCT-Architecture), [Validated Findings](Validated-Findings) |
| 2026-04-02 to 2026-04-05 — Rust v5 beta foundation | `instnct-core` became a real evolution substrate: owned `Network`, snapshots, full mutation API, CSR acceleration, genome persistence, and multi-seed parallel search. | [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks) |
| Current frontier | Language evaluation robustness, seed variance management, and context-dependent task learning. | [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks), [Validated Findings](Validated-Findings) |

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

Short excerpt from the archived seed map:

```text
baseline = 16.9%
mean     = 9.1%
best     = 17.5% @ seed 17
worst    = 0.3%  @ seed 24
spread   = 17.2pp
```

Full evidence leaf: [Archive — 2026-04-05 Seed Sweep 1..100](Archive-2026-04-05---Seed-Sweep-1-100)

**Promotions / Rejections**

- Promoted into the active Rust beta line: genome persistence, rayon multi-seed evolution, and archive-grade seed evidence.
- Not promoted: any claim that there is already a simple “good seed” formula.

**Related pages**

- [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks)
- [Validated Findings](Validated-Findings)
- [Project Timeline](Release-Notes)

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

- [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks)
- [Engineering Protocol](Engineering)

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

**Promotions / Rejections**

- Promoted: compact channel-centric temporal specialization as a serious architecture line.
- Rejected: learnable freq/phase as a practical public default.

**Related pages**

- [Validated Findings](Validated-Findings)
- [INSTNCT Architecture](INSTNCT-Architecture)
- [Project Timeline](Release-Notes)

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

**Promotions / Rejections**

- Promoted: phi overlap as the key active public architecture finding of that moment.
- Rejected: direct 256 output and repeated binary-output simplifications as practical defaults.

**Related pages**

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Validated Findings](Validated-Findings)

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

**Promotions / Rejections**

- Promoted: SDR input and asymmetric sparse-in / dense-out architecture.
- Rejected: 8-bit binary I/O as a public path.

**Related pages**

- [INSTNCT Architecture](INSTNCT-Architecture)
- [Validated Findings](Validated-Findings)

## Older Timeline

- **Early 2026 — Diamond Code / LCX era:** public architecture language still orbited swarm, external-memory, and observability-first framing before INSTNCT became the active center.
- **2026-02-17 to 2026-02-22 — Foundation & evidence discipline:** engineering doctrine stabilized, terminology cleanup happened, and findings began to be separated from live defaults.
- **2026-03-21 — Canonical docs shift:** repo-tracked docs became canonical and the wiki became a mirror surface.
- **2026-03-22 — Surface freeze:** archive branches captured pre-beta exploratory bulk so the active public stack could stay narrower and clearer.

Use [Project Timeline](Release-Notes) for the full historical prose while this newer page continues to absorb the archive function.

## Archive Index

| Category | What lives there now | Link |
|---|---|---|
| Seed variance evidence | Quick base-seed map `1..100`, chart, metrics, full table | [Archive — 2026-04-05 Seed Sweep 1..100](Archive-2026-04-05---Seed-Sweep-1-100) |
| Rust beta benchmark ledger | Performance claims, design decisions, and overnight language-eval evidence | [v5 Rust Port Benchmarks](v5-Rust-Port-Benchmarks) |
| Historical session logs | Detailed February sprint and day logs not yet fully migrated into latest-first entries | [Session Log — Feb 2026 Sprint](Session-Log---Feb-2026-Sprint), [Session Log Feb 17 2026](Session-Log-Feb-17-2026) |
| Older probe archive | Historical result buckets and narrower probe leaves | [Probe Archive v3](Probe-Archive-v3) |

## Update Rule

When a new important finding lands, update this page in this order:

1. Add the new entry at the top of `Latest Entries`.
2. Mark it `Confirmed`, `Inferred`, or `Archived`.
3. Keep `What changed` to 2-3 bullets and `Why it mattered` to 1-2 bullets.
4. Add one inline evidence object: excerpt, chart, table, or image.
5. If the raw artifact is bigger than the entry, create or update a dedicated archive leaf and link it.
6. If the finding changes canon, say so explicitly under `Promotions / Rejections`.
7. If it stays experimental, say that explicitly too.

## Open Gaps / Inferred Spans

### Between 2026-03-30 and 2026-04-01 (Inferred)

The public evidence suggests a transition period rather than a single headline discovery: work appears to have shifted from Python-side architecture gains into Rust-port stabilization and benchmark methodology hardening. This inference is based on the abrupt change in artifact type between the 2026-03-29 architecture cluster and the 2026-04-02/03 Rust-port benchmark cluster.

### Archive migration still incomplete

February session logs, several probe leaves, and some benchmark-era raw dumps still live as separate historical pages instead of being absorbed into latest-first entries. They remain usable, but this page should gradually become the main chronology and archive index over time.
