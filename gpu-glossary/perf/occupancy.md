---
title: "什么是占用率？"
---


占用率是指
[活跃warps](warp-execution-state.md)至最大数量
设备上的 [活动 warps](warp-execution-state.md)。
![四个时钟周期中的每个周期有四个warp时隙，因此总共有16=4*4个warp时隙，其中15个中有活动的warps，占用率为~94%。该图的灵感来自于 GTC 2025 上的 [*CUDA 最大化计算和指令吞吐量的技术*](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72685/) 演讲。](../assets/images/light-cycles.svg)
占用率测量有两种类型：
- _理论占用率_表示由于以下原因导致的占用率上限
  内核启动配置和设备功能。
- _实现的入住率_衡量期间的实际入住率
  [kernel](../device-software/kernel.md) 执行，又名 on
  [活动周期](active-cycle.md)。
作为
[CUDA 编程模型](../device-software/cuda-programming-model.md),
a 中的所有 [线程](../device-software/thread.md)
[线程块](../device-software/thread-block.md) 被调度到
一样
[Streaming Multiprocessor（SM）](../device-hardware/streaming-multiprocessor.md)。
每个[SM](../device-hardware/streaming-multiprocessor.md)都有资源
（就像[共享内存](../device-software/shared-memory.md)中的空间）
必须划分为
[线程阻塞](../device-software/thread-block.md) 从而限制
可以的[线程块](../device-software/thread-block.md)的数量
安排在
[SM](../device-hardware/streaming-multiprocessor.md)。
让我们来看一个例子。考虑一个 NVIDIA H100 GPU，它有这些
规格：
```
Maximum warps/SM: 64
Maximum blocks/SM: 32
(32 bit) Registers: 65536
Shared memory (smem): 228 KB
```

对于使用 32 的 [内核](../device-software/kernel.md)
[线程](../device-software/thread.md) 每
[线程块](../device-software/thread-block.md), 8
[寄存器](../device-software/registers.md) 每
[线程](../device-software/thread.md)，和 12 KB
[共享内存](../device-software/shared-memory.md) 每
[线程块](../device-software/thread-block.md)，我们最终受到限制
[共享内存](../device-software/shared-memory.md):
```
64 > 1   = warps/block = 32 threads/block ÷ 32 threads/warp
32 < 256 = blocks/register-file = 65,536 registers/register-file ÷ (32 threads/block × 8 registers/thread)
32       = blocks/SM
19       = blocks/smem = 228 KB/smem ÷ 12 KB/block
```

尽管我们的[寄存器文件](../device-hardware/register-file.md)是
足够大，可支持 256 个
[线程块](../device-software/thread-block.md) 同时，我们的
[共享内存](../device-software/shared-memory.md) 不是，所以我们
每个只能运行 19 个 [线程块](../device-software/thread-block.md)
[SM](../device-hardware/streaming-multiprocessor.md)，对应
19 [warps](../device-software/warp.md)。这是常见的情况
程序中间体的大小存储在
[寄存器](../device-software/registers.md) 比
该计划的要素
需要保留的[工作集](https://en.wikipedia.org/wiki/Working_set)
[共享内存](../device-software/shared-memory.md)。
当没有足够的资源时，低占用率可能会损害性能
[符合资格 warps](warp-execution-state.md) 至
[隐藏指令的延迟](latency-hiding.md)，其中
显示为低指令
[发射效率](issue-efficiency.md) 和
[未充分利用的管道](pipe-utilization.md)。然而，有一次
占用足以[延迟隐藏](latency-hiding.md)，
进一步增加它实际上可能会降低性能。入住率越高，减少
每个[线程](../device-software/thread.md)的资源，可能
[寄存器上的内核瓶颈](register-pressure.md) 或
降低[算术强度](arithmetic-intensity.md)
现代GPU架构就是为了利用这一点而设计的。
更一般地说，占用率衡量的是最大并行任务的比例
GPU同时处理，这本质上不是目标
大多数内核中的优化。相反，我们想要最大化
计算资源的[利用率](pipe-utilization.md)，如果我们
是[compute-bound](compute-bound.md)或内存资源，如果我们
是[memory-bound](memory-bound.md)。
特别是Hopper和Blackwell上的高性能GEMM内核
[建筑](../device-hardware/streaming-multiprocessor-architecture.md)
GPUs 通常以个位数的占用率运行，因为它们不需要
许多[warps](../device-software/warp.md)完全饱和
[Tensor Cores](../device-hardware/tensor-core.md)。