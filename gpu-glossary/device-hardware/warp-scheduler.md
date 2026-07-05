---
title: "什么是 Warp Scheduler？"
---


的Warp Scheduler
[Streaming Multiprocessor (SM)](streaming-multiprocessor.md)
决定哪组[线程](../device-software/thread.md)
在每个时钟周期执行。
![H100SM的内部架构。 Warp Scheduler 和调度单元以橙色显示。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
这些[线程](../device-software/thread.md)组，称为
[warps](../device-software/warp.md)，在每个时钟上切换
周期基础 - 大约一纳秒 - 非常类似于细粒度线程级别
CPUs 中同时多线程（“超线程”）的并行性，但在
规模更大。 Warp 调度程序快速切换的能力
一旦收到指令，就可以在大量并发任务之间进行处理”
操作数可用是关键
[延迟隐藏](../perf/latency-hiding.md)GPUs的功能。
完整的CPU线程上下文切换需要几百到几千个时钟
由于需要保存周期（更像是微秒而不是纳秒）
一个线程的上下文并恢复另一个线程的上下文。此外，上下文
打开 CPUs 会导致局部性降低，从而进一步降低性能
增加缓存未命中率（参见
[大亨和博格，1991](https://www.researchgate.net/publication/220938995_The_Effect_of_Context_Switches_on_Cache_Performance))。
因为每个[线程](../device-software/thread.md)都有自己的私有
[寄存器](../device-software/registers.md) 分配自
[寄存器文件](register-file.md)
[SM](streaming-multiprocessor.md)，上下文切换
在 GPU 上不需要任何数据移动来保存或恢复上下文。
并且因为GPUs上的[L1缓存](l1-data-cache.md)
可以完全由程序员管理并且是
[共享](../device-software/shared-memory.md) 之间
[warps](../device-software/warp.md) 一起安排到
[SM](streaming-multiprocessor.md)（参见
[协作线程数组](../device-software/cooperative-thread-array.md)),
GPU 上的上下文切换对缓存命中率的影响要小得多。对于
有关程序员管理的缓存之间交互的详细信息
GPUs 中的硬件管理缓存，请参阅
[《CUDA C 编程指南》的“最大化内存吞吐量”部分](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#maximize-memory-throughput)。
Warp 调度程序还管理
[warps的执行状态](../perf/warp-execution-state.md)。