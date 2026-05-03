# A-v2 Native Int8 Seed Sweep

Status: `A_V2_INT8_MARGIN_STRONG_GEOMETRY_NEAR_MISS`

## Result

The native int8 seed sweep found a stronger margin-safe non-copy A candidate:

```text
artifact: tools/a_v2_hidden_natural_int8_candidate.json
storage: int8_q6
hidden_dim: 12
hidden_in_edges: 13
hidden_out_edges: 34
exact_byte_acc: 100%
bit_acc: 100%
byte_margin_min: +4.000
ascii_class_geometry: 0.758
effective_copy_penalty: 0.0
```

Verifier:

```text
A_HIDDEN_NATURAL_INT8_ARTIFACT_PASS
```

## Comparison

```text
A-HiddenNaturalMarginPolish-int8
  margin:   +3.516
  geometry:  0.770

A-v2 H12 int8 candidate
  margin:   +4.000
  geometry:  0.758
```

Interpretation:

```text
The new candidate recovered the StableCopy-level decode margin
without becoming copy-like, but missed the strong geometry gate by ~0.002.
```

## Decision

```text
A-StableCopy16 remains shipped/default.
A-HiddenNaturalMarginPolish-int8 remains best geometry candidate.
A-v2 H12 int8 candidate is best margin-safe non-copy candidate.
```

Next best step: narrow polish around the H12 candidate to recover `geometry >=
0.760` while keeping `margin >= +4.0`.
