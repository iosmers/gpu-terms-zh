---
title: "什么是 Compute Capability？"
---


中的说明
[Parallel Thread Execution](parallel-thread-execution.md)
指令集仅与某些物理GPUs兼容。版本控制
用于从指令集中抽象出物理GPUs细节的系统
[编译器](../host-software/nvcc.md)被称为“Compute Capability”。
大多数Compute Capability版本号有两个组成部分：主要版本和
一个小版本。 NVIDIA 承诺向前兼容性（旧
[PTX](parallel-thread-execution.md) 代码在新版本上运行
GPUs）跨主要版本和次要版本
[洋葱层](https://docs.nvidia.com/cuda/parallel-thread-execution/#ptx-module-directives-target)
模型。
与Hopper一起，NVIDIA引入了额外的版本后缀，即`9.0a`中的`a`，
其中包括偏离洋葱模型的特征：它们的未来
即使在主要版本中，也无法保证兼容性。
与Blackwell一起，NVIDIA引入了另一个版本后缀，即`f`
`10.0f`，同样偏离洋葱模型，更接近
[SemVer](https://semver.org/)：保证跨次要版本的兼容性
但不是主要版本。
目标Compute Capability
[PTX](parallel-thread-execution.md)编译即可
调用`nvcc`时指定，
[NVIDIA CUDA Compiler Driver](../host-software/nvcc.md)。默认情况下，
编译器也会生成优化的
[SASS](streaming-assembler.md) 用于匹配
[Streaming Multiprocessor（SM）架构](../device-hardware/streaming-multiprocessor-architecture.md)。
的
[文档](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#virtual-architectures)
对于 [`nvcc`](../host-software/nvcc.md) 指的是Compute Capability
“虚拟GPU架构”与“物理GPU架构”对比
由[SM](../device-hardware/streaming-multiprocessor.md)表示
版本。
每个Compute Capability版本的技术规范可以在
的
[NVIDIA CUDA C 编程指南的Compute Capability 部分](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html)。