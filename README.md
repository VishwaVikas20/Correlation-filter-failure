# Failure of Correlation Filters in Selecting Contributing Features

**Author:** Vishwa Vikas, IIITDM Kurnool
**Date:** December 2026

When data is made of groups (partitions), the pooled correlation of a feature
with the target can be small or have the opposite sign, even when the feature
is strongly correlated with the target inside every group. A correlation filter
can then drop a feature that matters. This paper derives when that happens
and tests it on 17 real datasets.

## Files
- `Partitioning_Features.pdf`: the paper
- `partitioned_features.tex`, `figure1.png`: LaTeX source
- `Derivation.pdf`: original handwritten derivation (3 Dec 2026)

## Cite
Vishwa Vikas, "Failure of Correlation Filters in Selecting Contributing Features," 2026.
https://github.com/VishwaVikas20/Correlation-filter-failure
