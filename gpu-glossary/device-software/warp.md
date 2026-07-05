---
title: "什么是 warp？"
---


warp 是一组[线程](thread.md)，它们是
一起安排并并行执行。全部
warp 中的[线程](thread.md) 被调度到
单身
[Streaming Multiprocessor（SM）](../device-hardware/streaming-multiprocessor.md)。
通常是单个 [SM](../device-hardware/streaming-multiprocessor.md)
执行多个warps，至少来自同一个的所有warps
[Cooperative Thread Array](cooperative-thread-array.md),
又名[线程块](thread-block.md)。
Warps 是GPU 上的典型执行单元。正常执行时，所有
warp 的 [线程](thread.md) 执行相同的操作
并行指令——所谓的“单指令、多线程”或
SIMT模型。当warp中的[线程](thread.md)
彼此拆分以执行不同的指令，也称为
[warp发散](../perf/warp-divergence.md)，表现一般
急剧下降。
Warp 尺寸在技术上是一个与机器相关的常数，但在实践中（并且
在本术语表的其他地方）它是 32。
当warp发出指令时，一般无法得到结果
在单个时钟周期内，因此不能发出相关指令。
虽然对于从以下位置获取数据来说这显然是正确的
[全局内存](global-memory.md)，一般来说
[去片外](../device-hardware/gpu-ram.md)，对于某些人来说也是如此
算术指令（参见
[CUDA C++最佳实践指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#arithmetic-instructions)
对于特定指令的每个时钟周期的结果表）。
下一条指令由于缺少操作数而延迟的 warp 被称为
[停滞](../perf/warp-execution-state.md)。
当多个warps时，而不是等待指令的结果返回
被安排到一个单一的
[SM](../device-hardware/streaming-multiprocessor.md)，
[Warp Scheduler](../device-hardware/warp-scheduler.md) 将选择
另一个要执行的warp。这个
[延迟隐藏](../perf/latency-hiding.md) 是GPUs 如何实现高
吞吐量并确保工作始终可供所有核心使用
执行。因此，最大化数量通常是有益的。
warps 安排在每个
[SM](../device-hardware/streaming-multiprocessor.md)，确保有
始终是 [合格](../perf/warp-execution-state.md) warp
[SM](../device-hardware/streaming-multiprocessor.md) 运行。的
发出指令 warp 的周期分数称为
[发射效率](../perf/issue-efficiency.md)。程度
warp 调度中的并发称为
[入住](../perf/occupancy.md)。
Warps 实际上并不是
[CUDA 编程模型](cuda-programming-model.md)的
[线程层次结构](thread-hierarchy.md)。相反，
它们是该模型在 NVIDIA 上实现的实现细节
GPUs。从这个角度来看，它们有点类似于
[缓存线](https://www.nic.uoregon.edu/~khuck/ts/acumem-report/manual_html/ch03s02.html)
在 CPUs 中：您不直接控制且不可以使用的硬件功能
需要考虑程序的正确性，但这对于实现
[最大性能](../perf.md)。
Warps 的命名参考了编织，“第一个并行线程技术”，
根据
[Lindholm 等人，2008](https://www.cs.cmu.edu/afs/cs/academic/class/15869-f11/www/readings/lindholm08_tesla.pdf)。
其他GPU编程模型中warps的等价物包括
WebGPU 中的[子组](https://github.com/gpuweb/gpuweb/pull/4368)，
[波浪](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_WaveSize.html)
在 DirectX 中，以及
[simdgroups](https://developer.apple.com/documentation/metal/compute_passes/creating_threads_and_threadgroups#2928931)
在金属中。