---
title: "Your correlation network might be made of noise"
description: "With thousands of genes and twenty samples, random data gives you a very convincing graph."
date: 2026-12-04
topic: computational-biology
cover: layers
sample: true
---
A common first step in network biology is to correlate every pair of genes and draw an edge wherever the correlation is strong. The number of pairs grows much faster than the number of samples, and that causes trouble.

## Try it on random numbers

```python
import numpy as np

rng = np.random.default_rng(0)
genes, samples = 2000, 20
x = rng.normal(size=(genes, samples))      # no structure at all
r = np.corrcoef(x)
pairs = np.triu_indices(genes, k=1)
print(len(pairs[0]))                       # 1999000
print((abs(r[pairs]) > 0.561).sum())       # about 20,000 edges
```

With 20 samples, a correlation of about 0.561 has a p-value of 0.01. Two million pairs at that threshold give roughly 20,000 edges, and none of them mean anything.

## What helps

1. Correct for the number of pairs tested, not the number of genes.
2. Shuffle the samples within each gene, rebuild the network, and compare. Any property that survives shuffling is not a finding.
3. Check that edges reappear in held-out samples or an independent dataset.

Adding a second omics layer multiplies the pairs again, so these checks matter more after integration than before it.
