# A-HiddenNatural Int8 Artifact

Status: `A_HIDDEN_NATURAL_INT8_ARTIFACT_PASS`

The `A-HiddenNaturalMarginPolish` candidate now has a native integer artifact:

```text
tools/a_hidden_natural_margin_int8_v1.json
```

## Format

```text
storage: int8_q6
scale: 64
weight: q / 64
shape: 8 visible bits -> 8 hidden -> 16 A lanes
decoder: transpose chain
```

Examples:

```text
-1.00 -> q=-64
-0.75 -> q=-48
-0.50 -> q=-32
+0.25 -> q=+16
+0.75 -> q=+48
+1.00 -> q=+64
```

## Verification

```text
A_HIDDEN_NATURAL_INT8_ARTIFACT_PASS
exact_byte_acc: 1.0
bit_acc: 1.0
byte_margin_min: 3.515625
hidden_collisions: 0
hidden_in_edge_count: 8
hidden_out_edge_count: 30
```

The verifier runs the full reciprocal path with integer accumulation:

```text
bits -> hidden_acc -> code_acc -> mirror_hidden_acc -> logits_acc
```

## Meaning

This resolves the earlier ambiguity:

```text
Old search output:
  JSON decimal values, NumPy float evaluator

Current artifact:
  native int8_q6 fixed-point weights
  verified to reproduce the same exact byte roundtrip and margin
```

`A-StableCopy16` remains the default shipped A-block until the hidden-natural
candidate passes AB compatibility and integration checks.
