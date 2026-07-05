---
title: "什么是 L1 数据缓存？"
---


L1数据缓存是私有内存
[Streaming Multiprocessor](streaming-multiprocessor.md)
（SM）。
![H100SM的内部架构。 L1 数据缓存以浅蓝色表示。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
每个 SM 将该内存划分为
[线程组](../device-software/thread-block.md) 调度到
它。
L1 数据缓存与 L1 数据缓存位于同一位置，并且仅慢一个数量级
比影响计算的组件（例如
[CUDA Cores](cuda-core.md))。
它是通过 SRAM 实现的，与CPU 中使用的基本半导体单元相同
缓存和寄存器以及在
[Groq LPU 的内存子系统](https://groq.com/wp-content/uploads/2023/05/GroqISCAPaper2022_ASoftwareDefinedTensorStreamingMultiprocessorForLargeScaleMachineLearning-1.pdf)。
L1 数据缓存由
[Load/Store Unit](load-store-unit.md)
[SM](streaming-multiprocessor.md)。
CPUs还维护L1缓存。在 CPUs 中，该缓存完全由硬件管理。
在 GPUs 中，缓存主要由程序员管理，即使在高级语言中也是如此
像[CUDAC](../host-software/cuda-c.md)。
每个 H100 的 SMs 中的每个 L1 数据缓存可以存储 256 KiB（2,097,152 位）。
在 H100 SXM 5 中的 132 个 SMs 中，有 33 MiB（242,221,056 位）缓存
空间。