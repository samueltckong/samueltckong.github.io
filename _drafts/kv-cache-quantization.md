---
title: "How much memory does a quantized KV cache save?"
description: "The arithmetic behind the key-value cache, and why the last few bits are the hard ones."
date: 2026-12-30
topic: machine-learning
cover: kvcache
sample: true
---
When a transformer generates text, it stores the keys and values of every token it has already seen. This avoids recomputing them at each step, but the store grows with every token and every concurrent request.

## Counting the bytes

For each token, the cache holds one key and one value per layer, per key-value head:

```python
def kv_bytes_per_token(layers, kv_heads, head_dim, bits):
    return 2 * layers * kv_heads * head_dim * bits / 8

per_token = kv_bytes_per_token(layers=32, kv_heads=8, head_dim=128, bits=16)
print(per_token / 1024, "KiB per token")          # 128.0
print(per_token * 32768 / 1024**3, "GiB at 32k")  # 4.0
```

A model of that shape spends 4 GiB on one 32k-token conversation at 16 bits. Lower precision scales it down directly:

| Precision | Per token | 32k tokens |
|---|---|---|
| 16-bit | 128 KiB | 4 GiB |
| 8-bit | 64 KiB | 2 GiB |
| 4-bit | 32 KiB | 1 GiB |

The real saving is slightly smaller, because each quantized block also stores a scale and sometimes a zero point.

## Where it gets difficult

Uniform quantization picks one step size for a group of values. A single outlier stretches that step and costs every other value in the group its precision. Choosing the group well matters more as the bits run out, so a scheme that looks harmless at 8 bits can fail at 4.

Average error on the cached tensors is a weak guide to this. Measure the task you care about, at the context length you plan to use.
