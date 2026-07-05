---
title: "什么是 CUDA 编程模型？"
---


CUDA 编程模型是一种用于大规模编程的编程模型
并行处理器。
CUDA 代表_Compute Unified Device Architecture_。根据上下文，
“CUDA”可以指代多个不同的事物：
[高层设备架构](../device-hardware/cuda-device-architecture.md),
具有该设计的架构的并行编程模型，或者
[软件平台](../host-software/cuda-software-platform.md)
扩展了 C 等高级语言以添加该编程模型。
CUDA 的愿景阐述于
[Lindholm 等人，2008](https://www.cs.cmu.edu/afs/cs/academic/class/15869-f11/www/readings/lindholm08_tesla.pdf)
白皮书。我们强烈推荐这篇论文，它是
NVIDIA 中的许多主张、图表，甚至特定的措辞
文档。
在这里，我们重点关注CUDA_编程模型_。
根据
[NVIDIA CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/#a-scalable-programming-model),
CUDA 编程模型中有三个关键抽象：
- [**线程组的层次结构**](thread-hierarchy.md)。
  程序在线程中执行，但可以引用线程组
  在嵌套层次结构中，从
  [块](thread-block.md) 至
  [网格](thread-block-grid.md)。
- [**内存层次结构**](memory-hierarchy.md)。
  层次结构每个级别的线程组都可以访问内存资源
  用于组内交流。访问
  内存的[最底层](shared-memory.md)
  层次结构应该是
  [几乎与执行指令一样快](../device-hardware/l1-data-cache.md)。
- **屏障同步。**线程组可以通过手段协调执行
  的障碍。
执行和内存的层次结构及其映射
[设备硬件](../device-hardware.md)总结如下
图表。
![左：CUDA 编程模型的抽象线程组和内存层次结构。右图：实现这些抽象的匹配硬件。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
这三个抽象一起鼓励以某种方式表达程序
随着 GPU 设备在并行执行中的扩展而透明地扩展
资源。
挑衅地说：这种编程模型阻止程序员编写
NVIDIA 的程序
[CUDA-架构](../device-hardware/cuda-device-architecture.md) GPUs
当程序的用户购买新的 NVIDIA GPU 时，速度无法变得更快。
例如，每个[线程块](thread-block.md)
CUDA 程序可以紧密协调，但块之间的协调是
有限。这确保块捕获程序的可并行组件
并且可以按任何顺序安排——用计算机体系结构的术语来说，
程序员将这种并行性“暴露”给编译器和硬件。当
程序在具有更多调度单元的新GPU上执行（具体来说，
更多
[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md)),
更多的这些块可以并行执行。
![具有八个 [块](thread-block.md) 的 CUDA 程序在具有两个 [SMs](../device-hardware/streaming-multiprocessor.md) 的 GPU 上以四个连续步骤（波）运行，但在具有两倍 [SMs](../device-hardware/streaming-multiprocessor.md) 的一个上，步骤数量减半。改编自[CUDA编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/).](../assets/images/light-wave-scheduling.svg)
CUDA 编程模型抽象可供程序员使用
高级CPU编程语言的扩展，例如
[CUDA C++ C++ 的扩展](../host-software/cuda-c.md)。编程
模型通过指令集架构在软件中实现
[(并行线程执行，或PTX)](parallel-thread-execution.md)
和低级汇编语言
[(Streaming Assembler，或SASS)](streaming-assembler.md)。
例如，[线程块](thread-block.md)
[线程层次结构](thread-hierarchy.md)的级别
是通过实现
[协作线程数组](cooperative-thread-array.md)
在这些语言中。