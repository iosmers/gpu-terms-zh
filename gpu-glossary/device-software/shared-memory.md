---
title: "什么是共享内存？"
---


![共享内存是与 CUDA 线程组层次结构（左）的 [线程块](thread-block.md) 级别（左、中）关联的抽象内存。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
共享内存的级别是
[内存层次结构](memory-hierarchy.md)对应
到 [线程块](thread-block.md) 级别
[线程层次结构](thread-hierarchy.md)
[CUDA 编程模型](cuda-programming-model.md)。
通常预计它会更小但更快（在吞吐量和
延迟）比[全局内存](global-memory.md)。
因此，一个相当典型的[内核](kernel.md)看起来
像这样的东西：
- 从[全局内存](global-memory.md)加载数据
  进入共享内存
- 通过该数据执行一些算术运算
  [CUDA Cores](../device-hardware/cuda-core.md) 和
  [Tensor Cores](../device-hardware/tensor-core.md)
- 可选地，同步[线程](thread.md)
  [线程块](thread-block.md) 通过
  执行这些操作时的障碍
- 将数据写回
  [全局内存](global-memory.md)，可选
  防止跨界比赛
  [线程块](thread-block.md) 通过
  原子学
共享内存存储在
GPU的[L1数据缓存](../device-hardware/l1-data-cache.md)
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)。