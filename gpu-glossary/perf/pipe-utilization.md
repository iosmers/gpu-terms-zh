---
title: "什么是流水线利用率？"
---


管道利用率衡量如何有效地
[kernel](../device-software/kernel.md) 使用执行资源
每个内
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)。
每个[SM](../device-hardware/streaming-multiprocessor.md)包含
针对不同指令类型优化的多个独立执行管道 -
[CUDA Cores](../device-hardware/cuda-core.md) 用于一般浮点
算术，[Tensor Cores](../device-hardware/tensor-core.md) 对于张量
收缩，[加载/存储单位](../device-hardware/load-store-unit.md)
用于内存访问，以及用于分支的控制流单元。管道利用率显示
每个管道的[峰值速率](peak-rate.md)的百分比是多少
当该管道正在主动执行至少一个时即可实现
[warp](../device-software/warp.md)，所有活动的平均值
[SMs](../device-hardware/streaming-multiprocessor.md)。
在管道利用率级别调试应用程序性能之前，GPU
程序员首先应该考虑
[GPU 内核利用率](https://modal.com/blog/gpu-utilization-guide) 和
[SM利用率](streaming-multiprocessor-utilization.md)。
管道利用率可在
`sm__inst_executed_pipe_*.avg.pct_of_peak_sustained_active` 指标来自
[NSight Compute](https://developer.nvidia.com/nsight-compute) (`ncu`)，其中
星号代表特定的管道，例如
[`fma`](../device-hardware/cuda-core.md),
[`tensor`](../device-hardware/tensor-core.md),
[`lsu`](../device-hardware/load-store-unit.md)，或`adu`（地址）。