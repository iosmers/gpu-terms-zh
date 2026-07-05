---
title: "什么是 CUDA Tile 编程模型？"
---


CUDA Tile 编程模型是一种基于图块的编程模型，目标是
NVIDIAGPUs。
传统的
[CUDA 编程模型](cuda-programming-model.md)
公开[线程层次结构](thread-hierarchy.md)
和[内存层次](memory-hierarchy.md)
接收指针并同时执行以改变内存的用户程序
相对于那些指针。同一指令被发送给多个
[线程](thread.md) 并行，所以这个
编程模型是“单指令、多线程”（SIMT）编程
模型。例如，这是使用的编程模型：
[CUDA C/C++](../host-software/cuda-c.md) 和
[PTX](parallel-thread-execution.md) IR 使用者
预CUDA-针对 NVIDIA GPUs 的 Tile 程序。
该编程模型是为
[“统一”硬件基板](../device-hardware/cuda-device-architecture.md)
——“CUDA”中的“U”。即同质
[Streaming Multiprocessors (SMs)](../device-hardware/streaming-multiprocessor.md)
使用同质 [CUDA Cores](../device-hardware/cuda-core.md) 实现
大多数操作，而不是包含专用内核的设备，
异构编程，就像图形编程中的一般情况一样
CUDA之前。
这种编程模型不太适合最新的GPUs
[SM架构](../device-hardware/streaming-multiprocessor-architecture.md),
其中绝大多数
[算术带宽](../perf/arithmetic-bandwidth.md)在
[Tensor Cores](../device-hardware/tensor-core.md)。 Tensor Cores可以
只执行矩阵乘法并且必须用编程
[线程](thread.md)级指令和
异步，而不是 [warp](warp.md) 级别
异步用于对硬件的其余部分进行编程。
在CUDA Tile编程模型中，程序表达为
_tile-kernels_，它们是同时运行的程序实例
_tile 块_ 的网格，每个块都是一个执行线程。
Tile-kernels 在快乐的路径上操作_结构化指针_，它结合了
包含有关数组信息的指针：其总范围（形状）及其
访问模式（步幅）。注意与以下内容的相似之处
[CuTe](../host-software/cute.md) `Layout`s 的类型系统和
`Tensor`s。
与 CUDA C/C++ 和 PTX IR 中的传统“CUDA SIMT”一样，此编程模型
在高级语言和中间表示之间共享——
在这里，
[平铺红外](https://docs.nvidia.com/cuda/tile-ir/latest/sections/prog_model.html)。
截至 2026 年中撰写本文时，CUDA Tile 编程模型是新的，并且
它将在多大程度上取代现有的“CUDA SIMT”编程模型
不清楚。 CUDA Tile 编程模型目前可通过
[cuTile Python](https://docs.nvidia.com/cuda/cutile-python/quickstart.html)。它
也可以通过，尽管处于实验形式
[cuTile BASIC](../host-software/cutile-basic.md) 和
[cuTile Rust](https://github.com/nvlabs/cutile-rs)。