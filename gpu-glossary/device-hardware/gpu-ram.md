---
title: "什么是 GPU RAM？"
---


![在高性能数据中心 GPUs 与 H100 一样，RAM 位于紧邻处理器的芯片上。改编自维基百科页面 [高带宽内存](https://en.wikipedia.org/wiki/High_Bandwidth_Memory).](../assets/images/light-hbm-schematic.svg)
GPU的底层内存很大（很多兆字节到千兆字节）
所有GPU均可寻址的内存存储
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)。
它也称为 GPU RAM（随机存取存储器）或视频 RAM (VRAM)。它使用
动态 RAM (DRAM) 单元，比静态 RAM 更慢但更小
(SRAM) 用于[寄存器](register-file.md) 和
[缓存](l1-data-cache.md)。 DRAM详情
和 SRAM，我们推荐 Ulrich Drepper 2007 年的文章
[“每个程序员都应该了解内存”](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)。
它通常不在同一个芯片上
[SMs](streaming-multiprocessor.md)，虽然在
最新数据中心级GPUs与H100一样，位于共享
[中介层](https://en.wikipedia.org/wiki/Interposer) 可减少延迟并
增加了[带宽](../perf/memory-bandwidth.md)。这些GPUs使用
[高带宽内存(HBM)](https://en.wikipedia.org/wiki/High_Bandwidth_Memory)
技术，而不是更熟悉的双倍数据速率（DDR）内存
消费者GPUs和CPUs。
RAM用于实现
[全局内存](../device-software/global-memory.md)
[CUDA 编程模型](../device-software/cuda-programming-model.md)
并存储[寄存器](../device-software/registers.md)数据
从[寄存器文件](register-file.md)溢出。
H100 可以在其RAM 中存储 80 GiB（687,194,767,360 位）。