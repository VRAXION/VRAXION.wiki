# D20 Output Anchor and D21 A-Block

Updated: 2026-05-02

## Current Finding

The D18/D19 context line showed that VRAXION can produce context signal, but
the hard blocker is retaining the existing `top_01` behavior while adding that
context.

The D20 deep-research synthesis recommends a function-space anchor:

```text
real_context_margin
- fake_context_penalty
- output_anchor_divergence_vs_top01
- smooth/accuracy/unigram/echo safety penalties
```

Plain English: a candidate may learn context, but it must remain top_01-like on
ordinary next-token states where `top_01` is already the desired behavior.

## D21A Reciprocal Byte A-Block

D21A built the base byte gate:

```text
byte -> 8 visible bits -> 16D abstract code -> 8 bit logits -> byte logits
decoder = encoder.T
```

This makes the A-block reciprocal by construction. The same surface acts as
both microphone and speaker.

## D21A Result

```text
D21A_RECIPROCAL_ABLOCK_PASS
candidate scan: 29,718
gate-pass candidates: 1,618
best: 16D redundant_copy_2x, 16 reciprocal edges
exact_byte_acc: 100%
bit_acc: 100%
byte_argmax_acc: 100%
byte_margin_min: +4.0
hidden_collisions: 0
reciprocity_error: 0
single_edge_drop_mean_bit: 100%
```

Crystallize found a compact gate-pass version:

```text
compact candidate: 14 reciprocal edges
exact_byte_acc: 100%
bit_acc: 100%
byte_margin_min: +2.0
single_edge_drop_mean_bit: 0.991071
```

Interpretation: the base byte round-trip gate is solved at the prototype level.
The next quality target was not more reconstruction accuracy, but adding a
context write lane without breaking zero-context byte reconstruction.

## D21B Context-Extended A-Block

D21B added a sparse context lane on top of the fixed D21A byte lane:

```text
byte lane:
  byte -> 8 visible bits -> 16D byte code -> byte logits

context lane:
  target byte context -> output byte bias
```

The hard invariant was:

```text
zero context => D21A behavior remains exact
real context => can steer output byte
fake/shuffled/random context => should not match real context
```

## D21B Result

```text
D21B_CONTEXT_PASS
best confirmed context_dim: 16
context_edges: 16
context_target_count: 256
context_capacity_bits: 8.0
zero_exact_byte_acc: 100%
zero_bit_acc: 100%
real_context_success: 100%
fake_context_success: 0.4718%
context_selectivity: 0.995282
real_context_margin_min: +12.0
```

Atlas:

```text
4D context: insufficient for full byte steering
8D context: full pass
16D context: full pass, best high-margin confirmed lane
```

Interpretation: the A-block now has a clean prototype IO shell:

```text
stable byte adapter + explicit context write channel
```

This still is not a release checkpoint. It is a component that can be used for a
small recurrent/core experiment.

## Next

```text
D21C:
  A-block byte IO + context lane + tiny recurrent/core block
  core emits context vectors that solve a simple byte-sequence task
  fake/shuffled context controls fail
```

Release relevance: component-level progress. This is not a release checkpoint,
but it gives a clean byte-to-abstract-to-context-to-byte gate for D20/D21
context work.

## D21C Tiny Recurrent A-Block Core

D21C attached a tiny state/core block behind the D21A/D21B A-block shell.

Task:

```text
input sequence: [A, B]
target output:  A when B arrives
```

Result:

```text
D21C_PREV_BYTE_CORE_PASS
best high-margin core: state_dim=16, core_edges=16
prev_byte_exact_acc: 100%
long_sequence_exact_acc: 100%
prev_byte_margin_min: +12.0
reset_each_token_acc: 0.3906%
time_shuffle_state_acc: 0.4105%
random_state_acc: 0.3967%
current_byte_cheat_rate: 0%
zero_context_byte_reconstruction_acc: 100%
```

Crystallize found a compact pass:

```text
state_dim=16
core_edges=8
prev_byte_exact_acc: 100%
long_sequence_exact_acc: 100%
prev_byte_margin_min: +4.0
```

Interpretation:

```text
byte input -> fixed byte lane -> tiny recurrent state -> context lane -> output byte
```

This proves the first complete state-carrying A-block micro-loop. It is still a
component-level result, not a release model. The next step is D21D marker-memory
or multi-step recall.

## D21D Marker-Memory A-Block Core

D21D moved from one-step previous-byte memory to delayed marker recall.

Task:

```text
input:  MARKER, PAYLOAD, distractor..., QUERY
target: PAYLOAD at QUERY
```

Result:

```text
D21D_MARKER_MEMORY_PASS
```

Fresh oracle:

```text
eval_sequences: 65536
distractor_lengths: 1,2,4,8,16
query_payload_exact_acc: 100%
query_payload_bit_acc: 100%
query_payload_margin_min: +12.0
payload_state_collision_count: 0
non_query_byte_reconstruction_acc: 100%
reset_state_acc: 0%
time_shuffle_state_acc: 0%
marker_shuffle_acc: 0%
query_removed_false_positive_rate: 0%
prev_byte_baseline_acc: 0%
current_byte_cheat_rate: 0%
```

Bounded confirm:

```text
eval_sequences: 32768
distractor_lengths: 1,2,4,8,16,32
pass_count: 12 / 16
best high-margin core: state_dim=32, memory_edges=16
query_payload_exact_acc: 100%
long_sequence_payload_acc: 100%
random_state_acc: ~0.31%
```

Compact confirmed family:

```text
identity_memory, 8 edges
query_payload_exact_acc: 100%
query_payload_margin_min: +4.0
random-state control: ~0.34-0.41%
```

Rescope note: the full atlas/crystallize shape was too slow on this machine, so
the evidence run was bounded. The result is a clean component-level memory
primitive, not a release checkpoint or H512/H8192 unlock.

Interpretation:

```text
The A-block core can store a marked payload,
carry it through distractors,
and recall it only on query.
```

Next step:

```text
D21E multiple-slot / key-value memory
```

## D21E Multi-Slot Memory A-Block Core

D21E moved from one delayed memory slot to slot-addressed key-value memory.

Task:

```text
MARKER_A -> PAYLOAD_A
MARKER_B -> PAYLOAD_B
MARKER_C -> PAYLOAD_C
MARKER_D -> PAYLOAD_D
distractor...
QUERY_B -> PAYLOAD_B
QUERY_A -> PAYLOAD_A
```

Result:

```text
D21E_MULTISLOT_MEMORY_PASS
```

Oracle:

```text
slot_counts: 2,4
distractor_lengths: 1,2,4,8,16
eval_sequences: 65536
query_payload_exact_acc: 100%
query_shuffle_acc: 0%
wrong_slot_recall_rate: 0%
```

Bounded confirm:

```text
eval_sequences: 32768
distractor_lengths: 1,2,4,8,16,32
pass_count: 10 / 16
best high-margin core: state_dim=64, slot_count=4, memory_edges=64
query_payload_exact_acc: 100%
query_payload_margin_min: +12.0
reset/time/marker/query shuffle controls: 0%
random_state_acc: ~0.19%
wrong_slot_recall_rate: 0%
```

Crystallize:

```text
64-edge high-margin reference -> 32-edge compact confirmed core
compact query_payload_exact_acc: 100%
compact query_payload_margin_min: +4.0
verdict: D21E_MULTISLOT_MEMORY_PASS
```

Rescope note: the full atlas/confirm target was too slow on this machine, so
the evidence run was bounded. The result is a clean component-level
working-memory primitive, not a release checkpoint or H512/H8192 unlock.

Interpretation:

```text
The A-block core can remember several named byte values,
ignore distractors,
and recall the value belonging to the queried name.
```

Next step:

```text
D21F tiny sequence reasoning over stored byte facts
```

## D22 Byte-to-Word Embedder

D22 composes multiple A-blocks side by side:

```text
8 bytes -> 8 parallel A-block codes -> 128D word-ish code -> 8 bytes
```

Result:

```text
D22_COMPACT_WORD_EMBEDDER_PASS
eval_windows: 65536
```

Pack result:

```text
128D robust reference:
  window_exact_acc: 100%
  byte_margin_min: +4.0
  single_dim_drop_mean_window_exact: 100%
  int8 window vector: 128 bytes
  byte LUT: 4096 bytes

64D compact candidate:
  window_exact_acc: 100%
  byte_margin_min: +2.0
  single_dim_drop_mean_bit: 99.1972%
  int8 window vector: 64 bytes
  byte LUT: 2048 bytes

32D control:
  window_exact_acc: 0.2%
  verdict: fail
```

Interpretation:

```text
A-block = one byte IO/memory cell
D22     = 8-byte window embedder
```

Recommendation:

```text
research width: 128D
compact deploy width: 64D
```

## D23 Reciprocal B-Block Word/Window Abstraction

D23 adds the first B-block above the D22 A-window surface:

```text
8 bytes
  -> D22 128D A-window code
  -> reciprocal B-block latent
  -> 128D A-window code
  -> 8 bytes
```

Result:

```text
D23_BBLOCK_64D_PASS
eval_windows: 65536
geometry_pairs: 200000
```

Best candidate:

```text
family: B0_block_average
latent_width: 64
window_exact_acc: 100%
byte_exact_acc: 100%
bit_acc: 100%
byte_margin_min: +2.0
collision_count: 0
encoder_weight_count: 64
reciprocity_error: 0
```

Geometry:

```text
one_byte_neighbor_closer_rate: 99.9845%
prefix_neighbor_closer_rate: 99.9845%
random_far_margin: +0.872942
```

Width conclusion:

```text
32D / 48D: too compressed, reconstruction fails
64D: primary pass, exact and controls clean
96D: reconstructs, but random_projection_control is too high (~9.8%)
128D: full-width reference pass
```

Interpretation:

```text
A-block: byte <-> byte abstract
D22:     8 bytes <-> 128D A-window abstract
D23:     128D A-window abstract <-> 64D B-window abstract
```

Next step:

```text
D24 tiny reversible byte-window transformations over the 64D B latent
```

## AB Window Codec V1

The A+B path is now prepared as a deployment-facing codec artifact:

```text
8 bytes -> A128 -> B64 -> A128 -> 8 bytes
```

Tracked implementation:

```text
tools/ab_window_codec.py
tools/ab_window_codec_v1.json
docs/AB_WINDOW_CODEC_V1_CONTRACT.md
```

Acceptance:

```text
AB_WINDOW_CODEC_V1_PASS
eval_windows: 65536
window_exact_acc: 100%
byte_exact_acc: 100%
bit_acc: 100%
byte_margin_min: +2.0
b_collision_count: 0
a_window_dims: 128
b_window_dims: 64
b_encoder_weight_count: 64
artifact_sha256: 537ccf8b58e817b6bf7cf4e703d86f3dadc98317888715ed8d292de38a0bd926
```

Important detail:

```text
B inverse restores an A-decodable 128D surface.
It does not restore the redundant D22 copy lanes; those are zero by design.
```

## D24 B-Latent Transform Probe

D24 tested whether the `64D` B latent can do work, not just reconstruct:

```text
B64 input -> sparse transform core -> B64 output -> decoded 8-byte window
```

Result:

```text
D24_BLATENT_TRANSFORM_PASS
eval_windows: 65536
control_repeats: 8
```

Task results:

```text
copy:         exact 100%, random control 0%
reverse:      exact 100%, random control 0%
rotate_left:  exact 100%, random control 0%
rotate_right: exact 100%, random control 0%
bit_not:      exact 100%, random control 0%
```

Shared metrics:

```text
byte_margin_min: +2.0
b_output_collision_count: 0
transform_edge_count: 64
position_shuffle_control_acc: 0.0001220703125
```

Interpretation:

```text
AB codec: 8-byte window <-> B64
D24:      B64 -> exact sparse transform -> B64
```

The B layer is now a usable exact stateless transform surface. The v1 transform
is minimal and edge-drop fragile, not redundant.

## D25 B-Latent Marker Memory

D25 moved from stateless B64 transforms to addressed B64 memory:

```text
STORE_SLOT_A, PAYLOAD_WINDOW_A
STORE_SLOT_B, PAYLOAD_WINDOW_B
distractor windows...
QUERY_SLOT_B
  -> PAYLOAD_WINDOW_B
```

Result:

```text
D25_BLATENT_MEMORY_PASS
confirm eval_sequences: 32768
slot_counts: 2,4
distractor_lengths: 1,2,4,8,16,32
```

Slot results:

```text
2-slot:
  query_window_exact_acc: 100%
  state_dim: 128
  memory_edge_count: 128
  wrong_slot_recall_rate: 0%

4-slot:
  query_window_exact_acc: 100%
  state_dim: 256
  memory_edge_count: 256
  wrong_slot_recall_rate: 0%
```

Controls:

```text
reset/time/random/marker/query shuffle exact: 0%
prev-window baseline:
  2-slot: 50%
  4-slot: 25%
```

Interpretation:

```text
AB codec: 8-byte window <-> B64
D24:      B64 exact stateless transforms
D25:      B64 addressed key-value memory
```

## D26 AB Utility Benchmark

D26 tested whether A/B is useful to a core, or only a roundtrip codec.

Compared surfaces:

```text
raw64        direct 8-byte signed bit lanes
a128         D21/D22 A-window lanes
b64          AB codec latent
b64_composed D24 transform + D25 memory composed over B64
```

Result:

```text
D26_AB_HAS_COMPONENT_UTILITY
eval_windows: 65,536
slot_counts: 2 and 4
distractor_lengths: 1/2/4/8/16/32
control_repeats: 2
```

Memory + transform summary:

```text
raw64:        exact 100%, controls 0%, edges 192-320, state 256
a128:         exact 100%, controls 0%, edges 384-640, state 512
b64:          exact 100%, controls 0%, edges 192-320, state 256
b64_composed: exact 100%, controls 0%, edges 192-320, state 256
```

Interpretation:

```text
B64 does not beat RAW64 on pure bit-level tasks.
B64 does beat A128 on width/state/edge count.
B64_composed cleanly connects D24 transform + D25 memory.
```

This is component/interface utility, not semantic-compression proof. The next
step is stronger B64 composition such as `store X -> query reverse(X)`.

## D27 B-Latent ALU Router

D27 checked the old ALU/router idea against the current AB/B64 bus.

Old ALU artifacts found:

```text
docs/BYTE_OPCODE_V1_CONTRACT.md
instnct-core/examples/byte_opcode_grower.rs
instnct-core/alu_integer_log.txt
instnct-core/holo_alu_log.txt
```

Old results were real but not directly B64-wired:

```text
integer gate library:
  4-bit adder/subtractor/comparator: 256/256
  8-bit adder: 1000/1000 sampled

holographic ALU selector:
  ADD/SUB/AND/OR/XOR/CMP>: 1536/1536
  selector accuracy: 100%
```

New D27 result:

```text
D27_B64_ALU_ROUTER_PASS
eval_windows: 65,536
control_repeats: 2

ops:
  copy_a, not_a, and, or, xor, add_mod, sub_mod, gt_mask, eq_mask

all primary ops:
  exact 100%
  byte_margin_min: +2.0

random output controls:
  exact 0%
```

Updated block map:

```text
A = byte codec
B = B64 data bus
C = router/controller candidate
D = worker blocks: D24 transform, D25 memory, D27 ALU
```

## D28 Content-Based C-Router

D28 added the first content router over the frozen AB/B64 surface:

```text
bytes -> A/B codec -> B64 -> C-router -> route label
```

Route labels:

```text
LANG       THE CAT, HELLO
ALU        27*852, 1+888, 99-4
MEM        STORE X, QUERY A
TRANSFORM  REV ABC, ROT XYZ
UNKNOWN    ambiguous/noisy/unsupported input
```

Confirm result:

```text
D28_CONTENT_ROUTER_PASS
samples_per_class: 8,192
heldout_per_class: 4,096
control_repeats: 8

train route accuracy:       100%
heldout route accuracy:     100%
adversarial route accuracy: 100%
all primary classes:        100%

shuffled/random controls:   about 19.4% to 20.3%
```

Integration smoke:

```text
1+888    -> ALU
REV ABC  -> TRANSFORM
STORE X  -> MEM
THE CAT  -> LANG
THE+CAT  -> UNKNOWN
```

D28 is router-only. It chooses a lane; it does not execute the worker yet. The
next step is D29 route-selected execution:

```text
ALU        -> D27
TRANSFORM  -> D24
MEM        -> D25
LANG       -> label only until a language worker exists
UNKNOWN    -> reject / no-op
```

## D29 Route-Selected Execution

D29 connected the D28 route decision to the existing D worker probes:

```text
bytes -> A/B codec -> B64 -> C-router -> selected D worker -> output
                              |
                              '-- inactive lanes empty
```

Confirm result:

```text
D29_ROUTE_EXECUTION_PASS
sample_count: 57,353

route_acc:                 100%
selected_output_acc:       100%
inactive_lanes_empty_acc:  100%
executable_worker_acc:     100%
policy_acc:                100%
unsupported_alu_ok:        true

wrong_route_control:       0%
random_route_controls:     about 19.8% to 20.4%
```

Integration smoke:

```text
REV ABC  -> TRANSFORM -> CBA
ROT XYZ  -> TRANSFORM -> YZX
1+2      -> ALU       -> 3
99-4     -> ALU       -> 95
STORE X  -> MEM       -> STORED:X
QUERY X  -> MEM       -> X
THE CAT  -> LANG      -> NO_LANG_WORKER
THE+CAT  -> UNKNOWN   -> REJECT
27*852   -> ALU       -> UNSUPPORTED_ALU_OP
```

D29 is the first complete ABCD switchboard proof over the current AB/B64 bus:

```text
A = byte codec
B = B64 data bus
C = content router / switchboard
D = worker blocks: transform, memory, ALU
```

It is still a probe/reference system, not a learned general AI. The next step
is D30 composed command episodes.

## D30A Pruned Op-Lane ALU Sandwich

D30A split the D29 monolithic `ALU` lane into independently removable op-lanes:

```text
1+2    -> ALU_ADD -> 3
99-4   -> ALU_SUB -> 95
7*8    -> ALU_MUL -> 56
5&3    -> ALU_AND -> 1
5|3    -> ALU_OR  -> 7
5^3    -> ALU_XOR -> 6
```

Confirm result:

```text
D30A_PRUNED_OP_LANE_ALU_PASS
eval_pairs: 65,536

ADD/SUB/MUL/AND/OR/XOR: 100%
byte_margin_min:        +2.0
inactive ALU lanes:     100% empty
wrong-op max exact:     13.35%
random-route controls:  about 19.47% to 19.73%
```

Integration examples:

```text
1+2    -> route_family ALU -> ALU_ADD -> 3
99-4   -> route_family ALU -> ALU_SUB -> 95
7*8    -> route_family ALU -> ALU_MUL -> 56
27*852 -> route_family ALU -> ALU_MUL -> 220
5&3    -> route_family ALU -> ALU_AND -> 1
5|3    -> route_family ALU -> ALU_OR  -> 7
5^3    -> route_family ALU -> ALU_XOR -> 6
```

The ALU is now a pruned sandwich:

```text
ALU_ADD [keep/remove]
ALU_SUB [keep/remove]
ALU_MUL [keep/remove]
ALU_AND [keep/remove]
ALU_OR  [keep/remove]
ALU_XOR [keep/remove]
```

Caveat: D30A `MUL` is exact but table/reference based. Compact multiplication
or full decimal output is D30B.

## D30B Compact MUL Lane

D30B replaced the D30A `ALU_MUL` table/reference lane with an exact compact
partial-product multiplier.

```text
D30B_COMPACT_MUL_PASS

D30A MUL:
  table_entries: 65,536
  estimated units: 65,552

D30B MUL:
  table_entries: 0
  estimated compact units: 256
  compression_vs_d30a_table: 256.06x
```

Confirm result:

```text
eval_pairs: 65,536
compact_partial_product_mul exact_acc: 100%
byte_margin_min: +2.0
partial_product_count: 36
column_count: 8
max_column_width: 8
```

Integration examples:

```text
7*8    -> ALU_MUL -> 56
27*852 -> ALU_MUL -> 220
```

The compact multiplier computes:

```text
output = (a * b) mod 256
```

It does not yet produce full decimal strings such as `23004`.
