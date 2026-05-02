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
The next quality target is not more reconstruction accuracy, but better
normalized distance, error-correction, and context-lane compatibility.

## Next

```text
D21B:
  error-correcting A-block
  maximize normalized byte separation
  preserve 100% reconstruction
  test noise / edge-drop / bit-flip tolerance

D21C:
  16D byte lane + 4/8D context lane
  context must improve without degrading byte reconstruction
```

Release relevance: component-level progress. This is not a release checkpoint,
but it gives a clean byte-to-abstract-to-byte gate for D20/D21 context work.
