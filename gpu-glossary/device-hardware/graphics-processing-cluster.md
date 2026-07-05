---
title: "什么是 Graphics/GPU Processing Cluster（GPC）？"
abbreviation: GPC
---


GPC 是一个集合
[Texture Processing Cluster（TPC）](texture-processing-cluster.md)
（他们自己的团体
[Streaming Multiprocessors](streaming-multiprocessor.md)
或SMs）加上光栅引擎。显然，有些人使用 NVIDIA GPUs
图形，光栅引擎对此非常重要。相关地，该名称用于
代表 Graphics Processing Cluster，但现在是，例如在
[NVIDIA CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html),
扩展为“GPU Processing Cluster”。
自推出以来
[Compute Capability](../device-software/compute-capability.md) 9.0 GPUs
与 H100 一样，还有一个附加层
[CUDA 编程模型](../device-software/cuda-programming-model.md)的
[线程层次结构](../device-software/thread-hierarchy.md)，一个“集群”
[线程块](../device-software/thread-block.md)
调度到相同的GPC，就像a的线程一样
[线程块](../device-software/thread-block.md) 被调度到
相同的 [SM](streaming-multiprocessor.md)，并且有
自己的水平
[内存层次结构](../device-software/memory-hierarchy.md)，分布式
共享内存。在其他地方，我们省略了对此功能的讨论。