---
title: "什么是 Streaming Multiprocessor（SM）？"
abbreviation: SM
---


当我们[编程GPUs](../host-software/cuda-software-platform.md)时，我们
生产
[指令序列](../device-software/streaming-assembler.md)
使其Streaming Multiprocessors得以执行。
![H100GPU的Streaming Multiprocessors的内部架构图。 GPU 核心显示为绿色，其他计算单元显示为栗色，调度单元显示为橙色，内存显示为蓝色。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
NVIDIA GPUs 的Streaming Multiprocessors (SMs) 大致类似于
CPUs的核心。也就是说，SMs既执行计算又存储可用状态
用于寄存器中的计算，以及相关的缓存。与CPU核心相比，GPU
SMs 是简单、弱的处理器。 SMs 中的执行在一个管道内进行
指令（自 20 世纪 90 年代以来几乎所有CPUs），但没有推测性的
执行或指令指针预测（与所有当代的
高性能CPUs）。
然而，GPUSMs可以执行更多
[线程](../device-software/thread.md) 并行。
作为比较：
[AMD EPYC 9965](https://www.techpowerup.com/cpu-specs/epyc-9965.c3904) CPU 抽奖
最多 500 W，有 192 个内核，每个内核可以执行至少 500 W 的指令
一次最多两个线程，总共 384 个并行线程，运行速度
每个线程约 1.25 W。
一个 H100 SXM GPU 最多消耗 700 W 并有 132 个 SMs，每个SMs 有 4 个
[Warp 调度程序](warp-scheduler.md) 每个都可以
向 32 个线程（又名
[warp](../device-software/warp.md)) 每个时钟周期并行，对于
总共 128 × 132 > 16,000 个并行线程，每个线程运行速度约为 5 CW。注意事项
这是真正的并行：16,000 个线程中的每一个都可以取得进展
每个时钟周期。
GPU SMs 还支持大量_并发_线程——线程
其指令是交错执行的。
H100 上的单个SM 最多可以同时执行 2048 个线程
64 个线程组，每组 32 个线程。 132 个SMs，总共超过
250,000 个并发线程。
CPUs还可以同时运行多个线程。但在之间切换
[warps](../device-software/warp.md) 以单个速度发生
时钟周期（比 CPU 上的上下文切换快 1000 倍以上），再次由
SM 的 [Warp 调度程序](warp-scheduler.md)。的
可用量[warps](../device-software/warp.md)和速度
[warp开关](warp-scheduler.md)帮助
[隐藏延迟](../perf/latency-hiding.md)由内存读取、线程引起
同步，或其他昂贵的指令，确保
[算术带宽](../perf/arithmetic-bandwidth.md)由
[CUDA Cores](cuda-core.md) 和
[Tensor Cores](tensor-core.md)很好利用。
这个[延迟隐藏](../perf/latency-hiding.md)是GPUs'的秘密
的优势。 CPUs 寻求通过以下方式向最终用户和程序员隐藏延迟
维护大型、硬件管理的缓存和复杂的指令
预测。这种额外的硬件限制了其硅面积的一部分，
CPUs 可以分配给计算的功率和热量预算。
![与CPUs相比，GPUs将更多的区域用于计算（绿色），而较少的区域用于控制和缓存（橙色和蓝色）。根据 [Fabien Sanglard 博客](https://fabiensanglard.net/cuda) 中的图表修改，本身可能根据 [CUDA C 编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/).](../assets/images/light-cpu-vs-gpu.svg) 中的图表修改
对于神经网络推理或顺序数据库等程序或功能
对于程序员来说相对简单的扫描
[表达](../device-software/cuda-programming-model.md)的行为
[缓存](l1-data-cache.md) — 例如存储一大块
每个输入矩阵并将其保留在缓存中足够长的时间以计算相关
输出——结果是更高的吞吐量。