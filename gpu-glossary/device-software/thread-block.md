---
title: "什么是 CUDA 线程块？"
---


![线程块是[CUDA 编程模型](cuda-programming-model.md)（左）线程组层次结构的中间级别。线程块在单个 [Streaming Multiprocessor](../device-hardware/streaming-multiprocessor.md)（右、中）上执行。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
线程块是一个级别
[CUDA 编程模型](cuda-programming-model.md)
[线程层次结构](thread-hierarchy.md)低于a
[网格](thread-block-grid.md) 但高于 a
[线程](thread.md)。它是
[CUDA 编程模型](cuda-programming-model.md)
具体的抽象等价物
[协作线程数组](cooperative-thread-array.md)
在
[PTX](parallel-thread-execution.md)/[SASS](streaming-assembler.md)。
块是暴露给程序员的最小线程协调单元
的
[CUDA 编程模型](cuda-programming-model.md)。
块必须独立执行，因此块的任何执行顺序都是
有效，从以任何顺序完全串行到所有交错。
一次 CUDA [内核](kernel.md) 启动产生一个
或多个线程块（以
[线程块网格](thread-block-grid.md))，每个
其中包含一个或多个[warps](warp.md)。积木
可以任意大小，在当前设备上最大限制为 1024，但它们是
通常是 [warp](warp.md) 大小的倍数 (32
在当前设备上）。