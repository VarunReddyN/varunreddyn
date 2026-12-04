# CUDA lab notebook

> **What:** small CUDA C++ experiments on an NVIDIA RTX 2070 Max-Q, to learn where GPU execution time really goes.
> **Why:** I'm moving toward edge AI and GPU work, and the first lesson is that a naive timing number can be wrong by an order of magnitude.
> **Proof:** a 17× timing error found and fixed · vector add on 1,048,576 floats at 0.043 ms per launch · 294 GB/s effective bandwidth.

## Experiment 1: vector addition (done)

**Setup:** `c[i] = a[i] + b[i]` on 1,048,576 floats.

**The mistake.** The first measurement was **17× too high**. A first, unwarmed launch pays one-time costs that have nothing to do with the kernel itself.

**The fix.**
1. Warm up the GPU with untimed launches first.
2. Time with CUDA events, which record on the GPU itself.
3. Average over 100 launches.

**Result:** **0.043 ms** per launch.

### The bandwidth math

Vector add reads two floats and writes one per element:

```
bytes moved = 3 arrays × 1,048,576 elements × 4 bytes = 12,582,912 bytes (≈ 12.58 MB)
bandwidth   = bytes moved / kernel time
            ≈ 12.58 MB / 0.043 ms ≈ 293 GB/s   (294 GB/s from the unrounded measured time)
```

Vector add does almost no math per byte, so it is limited by memory bandwidth, not compute. That's why bandwidth, not FLOPs, is the right number for this kernel.

## Next experiments

- [ ] Pinned host memory vs pageable transfers
- [ ] Overlapping transfers and compute with CUDA streams
- [ ] Tiled matrix multiplication vs cuBLAS
