---
title: "什么是 CUDA 线程层次结构？"
---


![[CUDA 编程模型](cuda-programming-model.md)的线程层次结构从单个[线程](thread.md)到[线程块](thread-block.md)再到[线程块网格](thread-block-grid.md)（左），映射到硬件上从[CUDA Cores](../device-hardware/cuda-core.md)到[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md) 到整个GPU（右）。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
线程层次结构是一个关键的抽象
[CUDA 编程模型](cuda-programming-model.md),
旁边的
[内存层次结构](memory-hierarchy.md)。它组织
跨多个级别执行并行程序，从个人
线程到整个GPU设备。
最底层是个人
[线程](thread.md)。就像一个执行线程
CPU，每个[CUDA线程](thread.md)执行一个流
的指令。影响算术和逻辑的硬件资源
指令被称为[核心](../device-hardware/core.md)或有时
“管道”。线程被选择执行
[Warp Scheduler](../device-hardware/warp-scheduler.md)。
中级包括
[线程块](thread-block.md)，这也是
被称为
[协作线程数组](cooperative-thread-array.md)
在 [PTX](parallel-thread-execution.md) 和
[SASS](streaming-assembler.md)。每个
[线程](thread.md) 在内部有一个唯一标识符
它的[线程块](thread-block.md)。这些线程
标识符基于索引，支持轻松地将工作分配给基于线程的
输入或输出数组的索引。块内的所有线程都被调度
同时到同一个
[Streaming Multiprocessor（SM）](../device-hardware/streaming-multiprocessor.md)。
他们可以通过协调
[共享内存](shared-memory.md)并同步
有障碍。
在最高级别，多个
[线程块](thread-block.md)被组织成
[线程块网格](thread-block-grid.md) 跨越
整个GPU。 [线程块](thread-block.md) 是
他们的协调和沟通受到严格限制。网格内的块
彼此同时执行，不保证执行
订单。 [CUDA节目](cuda-programming-model.md)
必须这样编写，以便从完全串行开始，任何块的交错都是有效的
至完全平行。这意味着
[线程块](thread-block.md) 不能，对于
例如，与障碍同步。喜欢
[线程](thread.md)，每个
[线程块](thread-block.md)有一个独特的，
基于索引的标识符，支持基于数组索引的工作分配。
该层次结构直接映射到
[GPU硬件](../device-hardware.md):
[线程](thread.md) 在个人上执行
[核心](../device-hardware/core.md),
[线程块](thread-block.md) 被调度到
[SMs](../device-hardware/streaming-multiprocessor.md)，以及
[网格](thread-block-grid.md)利用所有可用的
设备上的 [SMs](../device-hardware/streaming-multiprocessor.md)。