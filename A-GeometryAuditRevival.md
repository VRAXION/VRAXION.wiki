# A-GeometryAuditRevival

Date: 2026-05-03

## Summary

This revives the older byte-embedding similarity audit:

```text
Is A16 only a reversible byte code,
or do related bytes land close together?
```

Result after margin polish:

```text
A-HiddenNaturalMarginPolish wins the natural byte-geometry audit.
A-StableCopy16 remains shipped/default because its decode margin is safer.
```

## Main Table

```text
name                exact margin geom  rank pca95 avgCos copy audit
------------------- ----- ------ ----- ---- ----- ------ ---- ------
A-HiddenNatural16   1.000  3.516 0.770  7.8     8  0.310 0.00  29.15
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

A-HiddenNaturalMarginPolish:
  A -> @, E, C, 0x01, a ...
  a -> `, c, e, !, A ...
  0 -> 1, 2, 4 ...
  , -> -, (, . ...
  closer to intended natural ASCII geometry
```

## Decision

```text
Ship/default:
  A-StableCopy16

A_v2 research lead:
  A-HiddenNaturalMarginPolish

Next A work:
  AB compatibility testing with A-HiddenNaturalMarginPolish
```

The key finding:

```text
Hidden link locations can create better byte geometry and now a much stronger
margin, but the shipped AB artifact still needs compatibility testing before replacement.
```
