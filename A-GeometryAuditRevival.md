# A-GeometryAuditRevival

Date: 2026-05-03

## Summary

This revives the older byte-embedding similarity audit:

```text
Is A16 only a reversible byte code,
or do related bytes land close together?
```

Result:

```text
A-HiddenNatural16 wins the natural byte-geometry audit.
A-StableCopy16 remains shipped/default because its decode margin is safer.
```

## Main Table

```text
name                exact margin geom  rank pca95 avgCos copy audit
------------------- ----- ------ ----- ---- ----- ------ ---- ------
A-HiddenNatural16   1.000  2.500 0.777  7.8     8  0.309 0.00  29.04
A-NaturalSparse16   1.000  2.500 0.764  7.8     8  0.305 0.00  28.85
A-HiddenBitGain16   1.000  4.000 0.731  7.9     8  0.313 0.94  27.17
A-StableCopy16      1.000  4.000 0.669  8.0     8  0.270 1.00  26.49
```

## What It Measures

```text
A-B should be closer than A-Z.
A-a should be closer than A-7.
1-2 should be closer than 1-Z.
digits / letters / punctuation / space should form useful groups.
nearest neighbors should be explainable, not arbitrary.
```

## Concrete Example

```text
A-StableCopy16:
  A -> 0x01, Q, a, E, C, @ ...
  mostly Hamming-bit identity behavior

A-HiddenNatural16:
  A -> C, E, @, 0xC1, a, G ...
  a -> c, e, `, 0xE1, A, g ...
  0 -> 2, 4, 1 ...
  , -> (, ., - ...
  closer to intended natural ASCII geometry
```

## Decision

```text
Ship/default:
  A-StableCopy16

A_v2 research lead:
  A-HiddenNatural16

Next A work:
  margin polish on A-HiddenNatural16
```

The key finding:

```text
Hidden link locations can create better byte geometry,
but the candidate still needs margin polish before replacing the stable copy block.
```
