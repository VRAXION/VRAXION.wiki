# Vraxion

> **Vraxion** /vræk.ʃən/ ("VRAK-shun") · **INSTNCT** /ˈɪnstɪŋkt/ ("instinct")

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/vraxion-home-hero.jpg" alt="Vraxion front-door illustration" width="740">
  <br>
  <em>The engineering of the "I"</em>
</p>

Vraxion is building **INSTNCT**: a gradient-free self-wiring architecture that learns by changing its own directed graph instead of training a fixed topology with backpropagation.

> **Core thesis**
>
> **Inference emerges as the fixed point of destructive interference.**
>
> Signal enters a structured recurrent substrate, incompatible propagation paths cancel through destructive interference, and the surviving pattern — the fixed point — is read out as inference. This generalizes the older loop-era framing without claiming that every result on `main` has already proved the full thesis.

Vraxion exists to advance machine consciousness as an engineering reality. In public technical terms, that means building systems that can be instrumented, checked, refined, and argued about without collapsing theory, implementation, and evidence into one blur.

This page is the mission-first technical front door. Use [Pages](https://vraxion.github.io/VRAXION/) for the polished front door — the Blocks ladder ([A Byte Unit](https://vraxion.github.io/VRAXION/blocks/a-byte-unit.html) → [E Brain](https://vraxion.github.io/VRAXION/blocks/e-brain.html)) plus a Legacy detail view. Use the repo [README.md](https://github.com/VRAXION/VRAXION/blob/main/README.md) for the code-facing entry, [Day-to-Day Research Timeline](Day-to-Day-Research-Timeline) for the current D-series status, and [Research Process & Archive](Timeline-Archive) for protocol, chronology, and proof trail.

## Current D-Series Snapshot

As of 2026-05-02, the current trusted release-track artifact is the H384
`top_01` research checkpoint packaged in D13. It passed the D10r-v8
artifact/state gate at promotion-grade length:

```text
D10U_TOP01_16K_SHARDED_PASS
eval_len=16000, 30 fresh seeds, 30/30 pass, 0 fail
min trusted_mo_ci_low: +0.084493
blocking controls: none
```

The current blocker is capability, not artifact cleanliness. D16 showed that
the packaged `top_01` checkpoint is active and artifact-safe but does not yet
carry stable sequential context in the fixed probe:

```text
D16_CONTEXT_BLOCKED
context-dependent predictions: 0/4
```

D16b is therefore searching locally around `top_01` with edge/threshold
mutations and a context-carrying objective. At the current sync, D16b main is
running and has observed multiple accepted context-signal candidates, but no
candidate is final until reload, context-gate, artifact/state-gate, and longer
confirm validation complete. High-H brute force remains blocked because D15B
projection selectivity rejected H16384 raw signals.

## Current D10 Finding

As of 2026-05-01, the HDS basin mapping side quest is closed. The H384 D9/D10
landscape contains real local signal, but not a broad universal release-ready
basin. The beta.8 `seed2042_improved_generalist_v1` checkpoint remains a real
research finding explained by edge + threshold co-adaptation, but D10r-v8
blocked its release path because `state_shuffle_shared` can beat the real
signal.

The current release-path candidate is **D10u top_01**, a state-anchored
edge+threshold candidate found by putting the D10r-v8 artifact controls inside
the search loop. It passed the promotion-grade gate:

```text
D10U_TOP01_16K_SHARDED_PASS
eval_len=16000, 30 fresh seeds, 30/30 pass, 0 fail
min trusted_mo_ci_low: +0.084493
blocking controls: none
```

Decision: `top_01` is a **release-candidate research checkpoint**. It is not yet
the public mainline grower replacement and does not prove H512/H8192
universality by itself. See [D10 HDS Basin & State Identity
Finding](D10-HDS-Basin-State-Identity-Finding) and [D10 Release Readiness
Gate](D10-Release-Readiness-Gate).

## Current D20-D23 Finding

As of 2026-05-02, the context path is reframed around output anchoring. D18/D19
showed context is reachable, but D19 also showed that unconstrained context
search can forget `top_01`'s ordinary output behavior. The recommended D20
direction is therefore function-space anchoring: preserve `top_01`'s output
distribution on ordinary histories while rewarding real-vs-fake context margin.

D21A produced a clean reciprocal byte A-block prototype:

```text
D21A_RECIPROCAL_ABLOCK_PASS
8 visible bits -> 16D abstract code -> 8 visible bit logits
decoder = encoder.T
exact_byte_acc = 100%
bit_acc = 100%
byte_margin_min = +4.0
single_edge_drop_mean_bit = 100%
```

D21B then added a context write lane without breaking zero-context byte
reconstruction:

```text
D21B_CONTEXT_PASS
context_dim = 16
context_edges = 16
zero_exact_byte_acc = 100%
real_context_success = 100%
fake_context_success = 0.4718%
context_selectivity = 0.995282
real_context_margin_min = +12.0
```

This is component-level progress, not a release checkpoint. The next A-block
step was D21C: attach a tiny recurrent/core block behind the byte IO + context
lane.

D21C produced the first complete state-carrying A-block micro-loop:

```text
D21C_PREV_BYTE_CORE_PASS
prev-byte exact acc = 100%
long-sequence exact acc = 100%
reset/time-shuffle/random controls ~= 0.4%
compact crystallized core = 8 edges
```

D21D then moved from one-step memory to delayed marker recall:

```text
input:  MARKER, PAYLOAD, distractor..., QUERY
target: PAYLOAD at QUERY
```

```text
D21D_MARKER_MEMORY_PASS
fresh oracle: 65,536 sequences, exact payload recall 100%
bounded confirm: 32,768 sequences, distractor lengths 1/2/4/8/16/32
best high-margin core: state_dim=32, memory_edges=16, margin_min=+12.0
compact confirmed family: identity_memory, 8 edges, margin_min=+4.0
artifact controls: reset/time-shuffle/marker-shuffle 0%, random state ~=0.31%
```

This is still component-level progress, not a release checkpoint. It proves that
the A-block shell can support a delayed-recall primitive: store a marked
payload, carry it through distractors, and recall it only on query.

D21E then moved from one delayed slot to multi-slot/key-value memory:

```text
D21E_MULTISLOT_MEMORY_PASS
slot_counts: 2 and 4
oracle: 65,536 sequences, exact multi-slot recall 100%
bounded confirm: 32,768 sequences, distractor lengths 1/2/4/8/16/32
best high-margin core: state_dim=64, slot_count=4, memory_edges=64, margin_min=+12.0
compact confirmed core: 32 edges, margin_min=+4.0
artifact controls: reset/time/marker/query shuffle 0%, wrong-slot recall 0%
```

This is the first clean A-block working-memory primitive: the core can remember
several named byte values at once and recall the value belonging to the queried
name.

D22 composes multiple A-blocks into an 8-byte window surface:

```text
D22_COMPACT_WORD_EMBEDDER_PASS
8 bytes -> 8 parallel A-block codes -> 128D word-ish code -> 8 bytes
eval_windows: 65,536
128D robust reference: exact 100%, margin_min=+4.0, single-dim-drop exact 100%
64D compact candidate: exact 100%, margin_min=+2.0, int8 window vector 64 bytes
32D control: fail
```

Current recommendation:

```text
research width: 128D
compact deploy width: 64D
```

D23 then added the first reciprocal B-block abstraction above that D22 surface:

```text
D23_BBLOCK_64D_PASS
8 bytes -> 128D A-window abstract -> 64D B-window abstract -> 128D -> 8 bytes
eval_windows: 65,536
window_exact_acc: 100%
byte_exact_acc: 100%
bit_acc: 100%
collision_count: 0
one_byte_neighbor_closer_rate: 99.9845%
prefix_neighbor_closer_rate: 99.9845%
```

Width decision:

```text
32D / 48D: too compressed
64D: primary B-block latent
96D: reconstructs, but random-projection control is too high
128D: full-width reference
```

Current recommendation:

```text
A-window research surface: 128D
B-window primary latent:   64D
Next step: D24 tiny reversible transformations over the 64D B latent
```

The A+B codec is now prepared as a stable artifact:

```text
AB_WINDOW_CODEC_V1_PASS
tools/ab_window_codec.py
tools/ab_window_codec_v1.json
8 bytes -> A128 -> B64 -> A128 -> 8 bytes
eval_windows: 65,536
window_exact_acc: 100%
artifact_sha256: 537ccf8b58e817b6bf7cf4e703d86f3dadc98317888715ed8d292de38a0bd926
```

D24 then proved exact stateless transforms over that B surface:

```text
D24_BLATENT_TRANSFORM_PASS
B64 -> sparse transform core -> B64 -> decoded 8-byte window
copy/reverse/rotate_left/rotate_right/bit_not: exact 100%
random sparse controls: 0%
```

D25 then proved addressed B64 memory:

```text
D25_BLATENT_MEMORY_PASS
STORE_SLOT_A, PAYLOAD_A, ..., QUERY_SLOT_A -> PAYLOAD_A
slot_counts: 2 and 4
distractor_lengths: 1/2/4/8/16/32
query_window_exact_acc: 100%
reset/time/random/marker/query controls: 0%
```

D26 then checked whether A/B is useful as a core interface:

```text
D26_AB_HAS_COMPONENT_UTILITY
RAW64 vs A128 vs B64 vs B64_composed
memory_transform exact: 100% on all surfaces
controls: 0%

B64 vs A128:
  half the edge/state width for memory+transform

B64 vs RAW64:
  same raw bit capacity, but cleaner D24+D25 module composition
```

D27 then reattached the old ALU idea to the current B64 bus:

```text
D27_B64_ALU_ROUTER_PASS
ops: copy_a / not_a / and / or / xor / add_mod / sub_mod / gt_mask / eq_mask
eval_windows: 65,536
primary ops exact: 100%
random output controls: 0%
```

The current component map is:

```text
A = byte codec
B = B64 data bus
C = router/controller candidate
D = worker blocks: memory / transform / ALU
```

D28 then added the first content-based C-router:

```text
D28_CONTENT_ROUTER_PASS

THE CAT -> LANG
1+888   -> ALU
STORE X -> MEM
REV ABC -> TRANSFORM
THE+CAT -> UNKNOWN

heldout/adversarial route accuracy: 100%
shuffled/random controls: about 20%
```

This is still router-only. The next active step is D29 route-selected execution,
where D28's route decision dispatches to D24 transform, D25 memory, or D27 ALU.

D29 now closes that dispatch loop:

```text
D29_ROUTE_EXECUTION_PASS

REV ABC  -> TRANSFORM -> CBA
1+2      -> ALU       -> 3
STORE X  -> MEM       -> STORED:X
QUERY X  -> MEM       -> X
THE CAT  -> LANG      -> NO_LANG_WORKER
THE+CAT  -> UNKNOWN   -> REJECT

route/output/empty-lane accuracy: 100%
random-route controls: about 20%
```

This is the first complete ABCD switchboard proof on the current AB/B64 bus.
The next step is D30 composed command episodes.

D30A then split the ALU into pruned op-lanes:

```text
D30A_PRUNED_OP_LANE_ALU_PASS

1+2    -> ALU_ADD -> 3
99-4   -> ALU_SUB -> 95
7*8    -> ALU_MUL -> 56
27*852 -> ALU_MUL -> 220
5&3    -> ALU_AND -> 1
5|3    -> ALU_OR  -> 7
5^3    -> ALU_XOR -> 6

all op-lanes exact: 100%
inactive ALU lanes empty: 100%
random-route controls: about 19.5%
```

This makes the ALU physically modular: ADD/SUB/MUL/AND/OR/XOR lanes can be kept
or removed independently. D30A MUL is exact but table/reference based; compact
MUL or decimal output is a later phase.

D30B compacted the MUL lane:

```text
D30B_COMPACT_MUL_PASS

D30A MUL table entries: 65,536
D30B MUL table entries: 0
estimated units: 65,552 -> 256
compression: 256.06x

7*8    -> ALU_MUL -> 56
27*852 -> ALU_MUL -> 220
```

The current ALU output is still bytewise/mod256. Full decimal output is a later
phase.

See [D20 Output Anchor and D21 A-Block](D20-Output-Anchor-and-D21-A-Block).

## At a Glance

- **Architecture line:** `INSTNCT`
- **Stable public release:** [`v5.0.0-beta.6`](https://github.com/VRAXION/VRAXION/releases/tag/v5.0.0-beta.6) is the current Rust public beta tag (Phase D6/D7/D8 research-line checkpoint + doc-drift correction patch on top of the beta.5 SAF lock); see the [release list](https://github.com/VRAXION/VRAXION/releases) for the full beta.1 → beta.6 chain. The legacy `v4.x` Python lane is preserved for context only.
- **Public research lane:** English remains the first-class public lane; task-memory and GPU stay secondary validation surfaces.
- **Implementation momentum:** Rust is the primary implementation surface, and the current mainline path on `main` is the bias-free threshold grower (`instnct-core/examples/neuron_grower.rs`). The released language-evolution beta still records its **24.6% peak** smooth-fitness + 1+9 jackpot result as the historical Rust language line, but the active grower lane has moved past it: see [`docs/PUBLIC_BETA_TRAINING.md`](https://github.com/VRAXION/VRAXION/blob/main/docs/PUBLIC_BETA_TRAINING.md) for the canonical training runbook and [`docs/GROWER_RUN_CONTRACT.md`](https://github.com/VRAXION/VRAXION/blob/main/docs/GROWER_RUN_CONTRACT.md) for the frozen B0 engine contract.
- **Current frontier:** The **byte-level pipeline** is the active project line as of 2026-04-19. L0 Byte Unit and L1 Byte-Pair Merger are both 100% lossless with shipped deploy artifacts. The Brain-side lexical-to-neural bridge (Cluster 16, 2026-04-19) is now scaffolded end-to-end: **Word Tokenizer V2 hybrid champion** (PR #130, 30.43% real Huffman compression on 10 MB FineWeb-EDU — 0.46pp above bzip2, 7.19pp below gzip), **Word Embedder V1** (PR #131, 32,294 × 64 random-init lookup table), and **Nano Brain V1** (PR #132, 2-layer causal transformer with tied embedder/head, 2.18M params total, forward-pass verified). All three are random-init scaffolds; the training loop is the open next step. The earlier **Tokenizer V1** (Cluster 15, 52.22% whole-word compression) is superseded by V2 hybrid. The **L2 reconstruction merger** investigation is deprioritized — geometry probe showed linear PCA cannot losslessly fit 16-byte windows at D≤128, and neural ablation confirmed the direction doesn't scale within current capacity. The earlier character-level abstract-core track (Beukers gate, 83.6% masked char prediction) is a **validated but archived prior track** — see "Earlier exploration" below.

  **Pipeline architecture (current — byte-level):**
  - **L0 Byte Unit** (LOCKED, shipped): C19 architecture, `8 → 24 → 16` tied mirror autoencoder. Input: 1 raw byte (8 bits). Output: 16-dim embedding. Int4 precision, 100% lossless on all 256 bytes. Artifact: `tools/byte_unit_winner_int4.json`. Deploy form: `tools/byte_embedder_lut.h` (256-entry LUT, 4.1 KB).

    **Alternative champion (Cluster 17, 2026-04-19):** An exhaustive (precision × activation × H) sweep found that **binary + C19 + H=16** also reaches 100% lossless on all 256 bytes, with a smaller hidden width (16 vs 24) and a lighter weight JSON (6.5 KB vs 8.9 KB, 26% smaller). The baked int8 LUT size is unchanged at 4 KB raw — it is determined by the 256-entry × 16-dim output shape, not by internal precision. This alternative champion is retained at `output/byte_unit_champion_binary_c19_h16/` alongside the int4 champion. The int4 C19 H=24 artifact (`tools/byte_unit_winner_int4.json`, `tools/byte_embedder_lut.h`) remains the proven production artifact; the binary champion is the candidate for the next deploy surface pending downstream SDK migration. See [Timeline Archive](Timeline-Archive) Cluster 17 for the full activation-precision pairing matrix and reproduction instructions.
  - **L1 Byte-Pair Merger** (CHAMPION, shipped): single-W mirror-tied autoencoder (`C19(x @ W + b1) @ W.T + b2`, one 32×81 matrix, 2592 weight cells). Input: 2 × L0 outputs = 32-dim. Output: 32-dim merged. 100% lossless on all 65,536 byte pairs. Deploy champion: **3440 B (3.36 KB) Huffman-packed** (`output/merger_single_w_huffman_pack/packed_model.bin`, commit `f0ab75a`). Progression: fp32 11.20 KB → fp16 5.60 KB (Cluster 12) → generator+Huffman **3.36 KB (Cluster 13)**. Standard compressors (lzma/bz2/gzip on raw fp16) all beaten by the custom structured encoding. Shannon floor: 2422 B (~42% gap remains).
  - **Brain / higher layers** (NEXT): INSTNCT gradient-free self-wiring on top of frozen L0+L1 byte features.

  **Earlier exploration (character-level abstract-core, archived 2026-04-18):**
  - **L0 Char Embedding** (VALIDATED): 16-dimensional character lookup table. 100% lossless round-trip verified.
  - **L1 Conv with Beukers gate** (VALIDATED): activation `xy/(1+|xy|)`, k=7, nf=128 filters. 83.6% masked character prediction — project record on the char-level task. Record progression: 77.4% → 80.1% → 82.1% → 83.6%. Single layer strictly beats deep; k=7 = 14 chars = 2-3 words receptive field. Novel discovery: the Beukers gate (`f(x,y) = xy/(1+|xy|)`) emerges from zeta-function series manipulation. Brain-on-top: frozen Beukers features + brain layer = 81.8%, +1.4% over end-to-end. The earlier L0 binary byte encoder (flat 8→4 neurons, binary {-1,+1}, 36 bits, POPCOUNT) remains a validated finding for pure-integer deployment paths.
  - This track is **preserved as research history** and is not the active frontier. See [Timeline Archive](Timeline-Archive) Clusters 9-13 for the byte-level continuation and the 2026-04-15/16 session for the Beukers gate full record. See [`docs/wiki/pipeline-architecture.svg`](pipeline-architecture.svg) for the visual pipeline diagram.

## What Vraxion Is

Vraxion is both a company and a research program organized around one architecture line: fixed I/O surfaces, a self-wiring signed hidden graph, persistent internal state across ticks, and mutation-selection training instead of backpropagation through the graph.

The current implementation-facing architecture page is [INSTNCT Architecture](INSTNCT-Architecture).

INSTNCT core anatomy at a glance:

<p align="center">
  <img src="https://raw.githubusercontent.com/VRAXION/VRAXION/main/docs/assets/instnct-at-a-glance-core.png" alt="INSTNCT core anatomy at a glance" width="740">
</p>

## Mission and Method

Vraxion exists to advance machine consciousness as an engineering reality, and to build forms of intelligence and consciousness that can endure beyond any single institution, deployment, or era.

That ambition is not a claim of achieved sentience. The active public standard is stricter: theory, implementation, and proof stay separate on purpose; architecture claims must match shipped code, evidence claims must survive reproducible protocol, and experimental work must be labeled as experimental.

In practice, that means the project is run across four distinct surfaces:

- theory is stated explicitly, not implied
- implementation is described separately from the theory
- chronology and protocol live on a dedicated research surface
- the Rust grower lane is the canonical public implementation surface, and the Python `graph.py` lane is preserved as a historical reference rather than the active default

## Read the Project

- [INSTNCT Architecture](INSTNCT-Architecture) — the current implementation line, including what is shipped, validated, and still experimental
- [Local Constructability Framework](Local-Constructability-Framework) — the current theoretical umbrella; supersedes the older Theory-of-Thought and Structured-Chaos pages. Three sub-documents: [Interference Dynamics](Interference-Dynamics) (signal level), [Mutation-Selection Dynamics](Mutation-Selection-Dynamics) (structure level, the Three Laws and *C_K*), [Constructed Computation](Constructed-Computation) (emergence level), plus [Speculative Cognitive Emergence](Cognitive-Emergence-Speculative)
- [Research Process & Archive](Timeline-Archive) — the run contract, chronology, reversals, and retained proof trail
- [Rust Implementation Surface](v5-Rust-Port-Benchmarks) — the Rust implementation lane, including validation checkpoints, design notes, and archived experiments
