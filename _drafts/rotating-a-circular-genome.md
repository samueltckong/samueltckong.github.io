---
title: "Rotate the genome: a simple test for sequence models"
description: "A circular genome has no real first base. That gives you a free check on what a model has learned."
date: 2026-12-18
topic: interpretability
cover: genome
sample: true
---
Mitochondrial genomes are circular, but sequence files are not. Someone had to choose where to cut. The human reference, 16,569 bases long, starts at an agreed position, and nothing biological begins there.

## A label-preserving change

Moving the cut gives a different string for the same molecule:

```python
def rotate(seq, k):
    k %= len(seq)
    return seq[k:] + seq[:k]

seq = "ACGTTGCA"
print(rotate(seq, 3))                      # TTGCAACG
print(rotate(rotate(seq, 3), -3) == seq)   # True
```

A model that has learned about the sequence itself should score a region similarly wherever the cut falls. A model that has memorized the reference file may do noticeably better on the original cut.

## Reading the result carefully

A gap between cuts is a clue and not a proof. Three other things can cause one:

- Position embeddings may treat early and late positions differently.
- The context window may be shorter than the genome, so each cut shows the model different neighbours.
- Bases near the start of the string have little left context under any cut.

Compare the same bases with the same amount of context, and try many cuts. The original one should stand out against that spread before you call it memorization.
