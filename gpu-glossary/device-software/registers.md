---
title: "什么是寄存器？"
---


![寄存器是与各个[线程](thread.md)（左）关联的[内存层次结构](memory-hierarchy.md)的内存。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
在最底层
[内存层次结构](memory-hierarchy.md) 是
寄存器，存储由单个操作操作的信息
[线程](thread.md)。
寄存器中的值一般存储在
[寄存器文件](../device-hardware/register-file.md)
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md),
但它们也可能溢出到
[全局内存](global-memory.md)中
[GPU RAM](../device-hardware/gpu-ram.md) 表现出色
处罚。
当编程CPUs时，这些寄存器不是直接操作的
高级语言如 [CUDA C](../host-software/cuda-c.md)。他们是
仅对较低级语言可见，此处
[Parallel Thread Execution (PTX)](parallel-thread-execution.md)。
它们通常由像`ptxas`这样的编译器管理。其中编译器的
目标是限制每个使用的寄存器空间
[线程](thread.md)以便更多
[线程块](thread-block.md) 可以
同时安排到单个
[SM](../device-hardware/streaming-multiprocessor.md)，增加
[入住](../perf/occupancy.md)。
中使用的寄存器
[PTX](parallel-thread-execution.md)指令集
架构已记录
[这里](https://docs.nvidia.com/cuda/parallel-thread-execution/#register-state-space)。
[SASS](streaming-assembler.md)中使用的寄存器
据我们所知，没有记录。