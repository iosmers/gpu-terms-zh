---
title: "什么是 CUDA 内存层次结构？"
---


![[共享内存](shared-memory.md)和[全局内存](global-memory.md)是[CUDA 编程模型](cuda-programming-model.md)（左）中内存层次结构的两个级别，映射到[L1数据缓存](../device-hardware/l1-data-cache.md)和[GPU分别为RAM](../device-hardware/gpu-ram.md)。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
作为
[CUDA 编程模型](cuda-programming-model.md),
每个级别的
[线程层次结构](thread-hierarchy.md) 可以访问
所有人共享的独特内存块
该级别组中的[线程](thread.md)：a
“内存层次结构”。该内存可用于协调和沟通
并由程序员管理（而不是硬件或运行时）。
对于[线程块网格](thread-block-grid.md)，
共享内存位于 [GPU 的 RAM](../device-hardware/gpu-ram.md) 中并且
被称为[全局内存](global-memory.md)。
对该内存的访问可以与原子操作和屏障协调，
但执行顺序跨越
[线程块](thread-block.md) 是不确定的。
对于单个[线程](thread.md)，内存是
的大块
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)
[寄存器文件](../device-hardware/register-file.md)。根据
的原始语义
[CUDA 编程模型](cuda-programming-model.md),
该内存是[线程](thread.md)私有的，但是
添加了某些说明
[PTX](parallel-thread-execution.md) 和
[SASS](streaming-assembler.md) 到目标矩阵
[Tensor Cores](../device-hardware/tensor-core.md) 的乘法
跨[线程](thread.md)共享输入和输出。
在两者之间，[共享内存](shared-memory.md)
[线程块](thread-block.md)级别
线程层次结构存储在
每个的[L1数据缓存](../device-hardware/l1-data-cache.md)
[SM](../device-hardware/streaming-multiprocessor.md)。精心管理
该缓存的 - 例如将数据加载到其中以支持
[新数据加载前算术运算的最大次数](../perf/arithmetic-intensity.md)
— 是设计艺术的关键[高性能](../perf.md) CUDA
[内核](kernel.md)。