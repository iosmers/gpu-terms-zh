---
title: "什么是 CUDA 线程？"
---


![线程是线程组层次结构的最低级别（顶部、左侧），并映射到 [Streaming Multiprocessor](../device-hardware/streaming-multiprocessor.md) 的 [核心](../device-hardware/core.md)。修改自 NVIDIA 的 [CUDA 复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/) 和 NVIDIA [CUDA C++ 编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
_执行线程_（或简称“线程”）是最小的执行单元
为 GPUs 编程，它的基础和原子
[CUDA 编程模型](cuda-programming-model.md)的
[线程层次结构](thread-hierarchy.md)。一个线程有
它自己的[寄存器](registers.md)，但除此之外就没有什么了。
[SASS](streaming-assembler.md) 和
[PTX](parallel-thread-execution.md) 程序目标
线程。将此与 POSIX 环境中的典型 C 程序进行比较，
目标是一个进程，它本身是一个或多个线程的集合。与 POSIX 不同
线程，[CUDA](cuda-programming-model.md) 线程
不用于进行系统调用。
就像CPU上的线程一样，GPU线程可以有私有指令
指针/程序计数器。然而，出于性能原因，GPU程序
通常这样写，以便一个中的所有线程
[warp](warp.md)共享相同的指令指针，
锁步执行指令（另见
[Warp Scheduler](../device-hardware/warp-scheduler.md))。
与 CPUs 上的线程一样，GPU 线程也有堆栈
[全局内存](../device-hardware/gpu-ram.md)用于存储溢出
寄存器和函数调用堆栈，但高性能
[内核](kernel.md) 通常限制两者的使用。
单个 [CUDA Core](../device-hardware/cuda-core.md) 执行
来自单个线程的指令。