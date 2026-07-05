---
title: "什么是线程块网格？"
---


![线程块网格是[CUDA 编程模型](cuda-programming-model.md)（左）线程组层次结构的最高级别。它们映射到多个 [Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md)（右、下）。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
当CUDA [内核](kernel.md)启动时，它
创建一个 [线程](thread.md) 的集合，称为
线程块网格。网格可以是一维、二维或三维的。他们被制成
最多 [线程块](thread-block.md)。
的匹配级别
[内存层次结构](memory-hierarchy.md) 是
[全局内存](global-memory.md)。
[线程块](thread-block.md)有效
独立的计算单位。它们同时执行，即
不确定的顺序，在 GPU 的情况下，范围从完全顺序
单身
[Streaming Multiprocessor](../device-hardware/streaming-multiprocessor.md)
在 GPU 上运行时完全并行，有足够的资源来运行它们
同时。