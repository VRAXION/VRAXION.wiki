# Scaling Protocol --- Resolution Over Reshuffling (v1)

> **Hidden secondary protocol page.** This page preserves an older scaling doctrine surface whose durable ideas now live across [INSTNCT Architecture](INSTNCT-Architecture), [Engineering](Engineering), and [Timeline & Archive](Timeline-Archive). It remains for historical protocol context, not as the primary public canon.

![NOTE](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/note.svg) ![PROTOCOL](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/protocol.svg) ![SCALING](https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/badges/v2/scaling.svg)

**Stage:** Secondary protocol / historical doctrine

This page codifies a **normative protocol** for how VRAXION should scale and how agents should recover state deterministically.

**Style rule:** Use MUST/SHOULD/MUST NOT. Avoid "story" summaries when a pointer/artifact can be queried.

---

## 1) Core Scaling Law (Resolution, Not Reshuffling)

### Bounded global bandwidth (fixed-width interface)

- The global shared interface ("bus") MUST remain **fixed width** (bounded per-step bandwidth).
- Scaling MUST NOT be achieved by "just widen the hidden state / bus" as the default.

### Local refinement (checkpoint-time growth)

- When capacity is insufficient, scaling MUST occur via **local refinement**:
  - Identify an overloaded region ("hot arc") deterministically,
  - Clone/split capacity **at checkpoint boundaries** (offline),
  - Redirect only that region's routing to new capacity.
- Runtime SSD paging/demand-loading during the forward path MUST NOT be introduced until restore semantics are redesigned to restore only routed experts.

### Stable coordinate semantics (address space is the anchor)

- The address space MUST be stable across growth:
  - Adding/removing experts MUST NOT globally reshuffle meanings.
  - Only a bounded, local subset of keys/addresses may move on membership change.

---

## 2) Deterministic Invariants (Routing + Refinement Contract)

### Address-space truth

- The routed address-space length MUST be taken from `len(router_map)` (call this `L`).
- Any separate "ring_len" config is optional metadata; if it disagrees with `L`, treat `L` as truth and record the mismatch.

### Arc selection MUST be parent-owned (mask-first)

If selecting a "hot arc" to split:

- First choose the parent expert deterministically (e.g., max share).
- Then compute activity counts per address and **mask by ownership**:
  - counts_parent[addr] = counts[addr] if router_map[addr] == parent_expert else 0
- The arc selection MUST operate on `counts_parent`, not global counts.

Rationale: global hotspot selection can pick an arc mostly owned by other experts, producing a near-empty split and fake progress.

### Hot addresses MUST be parent-only ("no stealing")

- The split set MUST be:
  - hot_addresses = { addr in selected arc | router_map[addr] == parent_expert }
- The meta generator MUST assert that every emitted address maps to parent_expert at generation time.

### Determinism requirements

- Tie-breaks MUST be stable (lowest start index; stable ordering).
- Output JSON MUST be stable across repeated runs on identical input (byte-for-byte if possible).

---

## 3) Forensic Cache Recovery (Agent Rule for "Where did we leave off?")

When asked to recover state ("what happened", "where is the last run", "which ticket is next"):

- Agents MUST use the Forensic Hierarchy before any broad scan:

### Level 0 (Tool cache / explicit pointers)

Query the most likely explicit pointers first:
- latest `metrics.json` / `summary.md` / `run_cmd.txt` for the relevant run root
- known "current summary" files (if present)
- open PR list / last merge commit (if state is a code change)

### Level 1 (System journal cues)

If Level 0 fails:
- recent git commits, reflog, and branch head pointers
- filesystem modified-time of run directories

### Level 2 (Sidecar artifacts)

If Level 0/1 fail:
- search for sidecar logs or JSONL event streams written by watchdog/supervisor tooling

### Prohibited default

- Agents MUST NOT start with "reshuffling":
  - do not reread/re-summarize large logs or context windows as the first move
  - do not crawl the entire repo unless pointers are missing

---

## 4) Hierarchy Vocabulary (Alpha/Beta/Gamma)

- **Alpha (Global / Coarse):** fixed-width sketch/bus over all nodes.
- **Beta (Active arcs):** variable capacity in selected address regions (local refinement via mitosis).
- **Gamma (Zoom refinement):** 2-3 level resketching/refinement within a query-selected region (still fixed width per level).

---

## 5) Deep References (Collapsed, URL-Backed)

<details>
<summary>A) Stable routing under growth (minimal disruption)</summary>

Goal: When membership changes, only a small fraction of keys move ("minimal disruption").

Core metric (finite keyspace):
- Let `route(key, nodes)` map keys to nodes.
- Key-move fraction for adding one node:
  - `move_frac = mean_k 1[ route(k, nodes_old) != route(k, nodes_new) ]`
  - For a bounded address space, this can be measured exactly over `L` addresses.

- Consistent hashing (original caching motivation):
  - Karger et al. (ACM): https://dl.acm.org/doi/10.1145/258533.258660
- Chord DHT (consistent hashing in practice): https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
- Rendezvous / Highest Random Weight (HRW) hashing:
  - Microsoft Research (Thaler & Ravishankar): https://www.microsoft.com/en-us/research/publication/using-name-based-mappings-increase-hit-rates/
- Jump consistent hash (fast, low-memory membership mapping):
  - Lamping & Veach (arXiv): https://arxiv.org/abs/1406.2294
- Hierarchical placement (optional inspiration for failure domains):
  - CRUSH (Ceph): https://ceph.io/assets/pdfs/weil-crush-sc06.pdf

Practical mapping notes (informal, not binding):
- Consistent hashing: good when you want a stable "ring" with virtual nodes/weights. More moving parts; good generality.
- HRW hashing: simplest "minimal disruption" rule for arbitrary node sets; naive lookup is O(N) per key.
- Jump hash: O(1) for integer bucket counts; great when your membership is "buckets 0..N-1" (less flexible than general sets).
- CRUSH: deterministic hierarchical placement; useful if you later need failure domains/weights.

Implementation note: pick one primitive, then measure:
- key-move fraction under membership changes
- load imbalance (max share / entropy)
- lookup cost (per-key compute)

</details>

<details>
<summary>B) Fixed-width bus / sketching (bounded bandwidth)</summary>

Goal: compress many contributors into a fixed-size representation.

- Count-Min Sketch (frequency estimation, sublinear memory):
  - Cormode & Muthukrishnan (overview + paper links): https://dimacs.rutgers.edu/~graham/pubs/html/CormodeMuthukrishnan04CMJalg.html
- CountSketch / signed hashing (unbiased estimators under collisions):
  - Charikar et al. (ScienceDirect landing page): https://www.sciencedirect.com/science/article/pii/S0022000003000572
- Feature hashing ("hashing trick") for fixed-width projections:
  - Weinberger et al. (arXiv): https://arxiv.org/abs/0902.2206

Signed vs unsigned (rule of thumb):
- Signed hashing is useful when you need collision bias to cancel (unbiased inner products / sketch estimates).
- Unsigned accumulation is useful when you want consensus-like "only add" semantics.

Common failure mode to measure:
- Over-collision: too many contributors per bucket -> interference increases; downstream becomes unstable.
- The fix is NOT widening everything by default; first try multi-resolution refinement (next section).

</details>

<details>
<summary>C) Multi-resolution / zoom refinement (2-3 levels)</summary>

Goal: refine a congested sketch without widening the global interface.

- Two-stage / hierarchical sketch patterns (example paper; treat as inspiration, not requirement):
  - SF-sketch (two-stage sketch for data streams): https://arxiv.org/abs/2309.10995
- Locality mappings (optional):
  - Space-filling curves (Morton/Z-order, Hilbert) are optional if you want locality-preserving address neighborhoods.

Design constraint:
- Depth MUST remain small and deterministic (2-3 levels), or you recreate unbounded compute.

Minimal "zoom" pattern (conceptual):
1) Level 0 sketch: write all contributors into M buckets.
2) Select a deterministic subset `S` (the "region"):
   - Option 1: S is keyed by the query (hash(query) selects a slice).
   - Option 2: S is keyed by the state pointer (ptr_int selects a slice).
   - Option 3: S is top-energy buckets, but the selection MUST be deterministic for the same input.
3) Resketch only that subset into another fixed-width sketch of the same size.
4) Repeat for 2-3 levels max.

What to measure:
- collision pressure (bucket occupancy / dominance)
- quality proxy (task metric or retrieval proxy)
- cost (extra passes per step; bounded)

</details>

<details>
<summary>D) Forensic cache recovery (engineering prior art)</summary>

The general principle: use stable pointers and journals before rescans.

- Git reflog (local pointer history): https://git-scm.com/docs/git-reflog
- SQLite WAL mode (append-only journal for recoverable state): https://www.sqlite.org/wal.html

</details>
