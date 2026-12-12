---
title: 'Why Memory Bandwidth Still Rules Modern AI and HPC'
description: 'A quick first note on arithmetic intensity, roofline limits, and why moving bytes remains harder than doing FLOPs.'
pubDate: 'Dec 12 2026'
---

Modern accelerators deliver extraordinary peak FLOP/s, yet real-world kernels in both scientific computing and LLM inference regularly stall waiting on memory.

## The Arithmetic Intensity Bottleneck

When a kernel performs only a few floating-point operations per byte loaded from HBM or DRAM, execution sits firmly in the **memory-bound** region of the Roofline model:

```c
// Low arithmetic intensity: 1 FLOP per 12 bytes read/written (FP32)
void vec_add(const float * restrict a, const float * restrict b, float * restrict c, int n) {
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}
