# CUDA lab notebook

> **What:** small CUDA C++ experiments on an NVIDIA RTX 2070 Max-Q, to learn where GPU execution time really goes.
> **Why:** I'm moving toward GPU and edge AI work, and the first lesson is that a naive timing number can be wrong by an order of magnitude.
> **Proof:** a 17× timing error found and traced to its cause · vector add on 1,048,576 floats at 0.043 ms per launch · 294 GB/s effective bandwidth · 0 wrong results.
> **Status:** personal learning work, in progress.

## Setup

| | |
|---|---|
| GPU | NVIDIA GeForce RTX 2070 Max-Q · compute capability 7.5 · 36 SMs · 8 GB |
| Machine | Windows laptop, WSL2 Ubuntu |
| Toolkit | CUDA 13.3, built with `nvcc -O3 -arch=sm_75` |

## Lesson 1: hello kernel

Launched 2 blocks × 4 threads. Block 1 printed before block 0: **blocks run in no guaranteed order**, so code must never depend on it.

## Device query (`info.cu`)

Read the device properties at runtime: compute 7.5, 36 SMs, 48 KB shared memory per block, warp size 32.

## Vector add benchmark (`vadd.cu`)

**Workload:** `c[i] = a[i] + b[i]` on 1,048,576 floats (4 MB per array), 256 threads per block, 4,096 blocks.

**Method**
1. `cudaMalloc` device memory, `cudaMemcpy` host to device.
2. Time with **CUDA events** (recorded on the GPU itself).
3. One untimed warm-up launch, then average **100 launches**.
4. Check every result against a CPU reference.

**Results**

| Measurement | Value |
|---|---|
| CPU loop | 1.031 ms |
| Host-to-device copy (8 MB, pageable memory) | 1.532 ms |
| Kernel | **0.043 ms** per launch |
| Effective bandwidth (3 × 4 MB moved per launch) | **294 GB/s** |
| Wrong results | 0 of 1,048,576 |

### The 17× timing error

The first measurement said **0.757 ms and 16 GB/s**, about 17× too slow.

**Cause:** the timer included **lazy module loading**. Since CUDA 12.3, the CUDA Programming Guide documents lazy loading as on by default, so the first launch also pays to load the kernel.

**Fix:** a warm-up launch before timing, plus averaging over 100 launches.

### What it shows

- **The kernel is memory-bound.** Vector add does one addition per 12 bytes moved, so bandwidth, not compute, is the number that matters.
- **The copy costs more than the work.** Copying the data to the GPU (1.532 ms) takes longer than the whole CPU loop (1.031 ms). For a job this small, the GPU only wins if the data already lives on the device.

## Next experiments (not done yet)

- [ ] Pinned host memory (`cudaMallocHost`) vs pageable copies
- [ ] Block-size sweep, 32 to 1,024 threads
- [ ] Error-check macro + `compute-sanitizer`
- [ ] Shared-memory reduction (sum of 1M floats)
- [ ] Streams: overlap copy and compute
- [ ] Tiled matrix multiplication vs cuBLAS, with Nsight profiles
