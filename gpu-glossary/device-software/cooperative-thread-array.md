---
title: "什么是 Cooperative Thread Array？"
---


![协作线程数组对应于[CUDA 编程模型](cuda-programming-model.md)中线程块层次结构的[线程块](thread-block.md)级别。修改自 NVIDIA 的 [CUDA 复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/) 和 NVIDIA [CUDA C++ 编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
协作线程数组 (CTA) 是调度到
一样
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)。
CTA 是
[PTX](parallel-thread-execution.md)/[SASS](streaming-assembler.md)
的实施
[CUDA 编程模型](cuda-programming-model.md)的
[线程块](thread-block.md)。 CTA 的组成
一个或多个 [warps](warp.md)。
程序员可以在一个线程中指挥[线程](thread.md)
CTA 相互协调。程序员管理的
[共享内存](shared-memory.md)，在
[L1数据缓存](../device-hardware/l1-data-cache.md)
[SMs](../device-hardware/streaming-multiprocessor.md)，使这个
协调快。不同CTA中的线程无法相互协调
与 CTA 中的线程不同，必须通过屏障进行协调
[全局内存](global-memory.md)，例如通过原子
更新说明。由于驾驶员可以控制 CTA 的调度
运行时，CTA 执行顺序不确定，导致一个 CTA 阻塞另一个 CTA
很容易导致死锁。
可以安排到单个 CTA 的数量
[SM](../device-hardware/streaming-multiprocessor.md) 设置
[可实现的入住率](../perf/occupancy.md) 并取决于许多
因素。从根本上来说，
[SM](../device-hardware/streaming-multiprocessor.md) 限量套装
资源 — 行
[寄存器文件](../device-hardware/register-file.md)，“插槽”
[warps](warp.md)，字节
[共享内存](shared-memory.md) 在
[L1 数据缓存](../device-hardware/l1-data-cache.md) — 每个 CTA 使用
一定数量的这些资源（按
[编译](../host-software/nvcc.md)时间)当安排到
[SM](../device-hardware/streaming-multiprocessor.md)。