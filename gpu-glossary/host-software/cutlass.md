---
title: "什么是 CUTLASS？"
---


CUDA 线性代数子例程和求解器模板 (CUTLASS) 是一个库
用于实现高性能线性代数的抽象
[CUDA](../device-software/cuda-programming-model.md)
[内核](../device-software/kernel.md)。
与 [cuBLAS](cublas.md) 一样，CUTLASS 在参考文献中命名
到
[基础线性代数子程序(BLAS)](https://netlib.org/blas/blast-forum/)
线性代数计算低级例程的标准。不像
cuBLAS、CUTLASS是一个构建内核的工具包，而不是一个库
准备调用例程。 CUTLASS 主要与第三级相关
BLAS 层次结构，通用矩阵乘法（“GEMM”）。
顾名思义，CUTLASS 包括一系列
[CUDA C++](cuda-c.md) 模板抽象。
[模板](https://en.cppreference.com/cpp/language/templates) 是C++
实施
[参数多态性](https://bartoszmilewski.com/2014/09/22/parametricity-money-for-nothing-and-theorems-for-free/),
您可能遇到过以下形式的
[泛型](https://doc.rust-lang.org/rust-by-example/generics.html) 其他
语言。多态函数编写一次，但可以对输入进行操作
不同类型。
现代CUTLASS的核心是[CuTe](cute.md)
库，它定义了 `Layout` 和 `Tensor` 类型，用于可组合地描述和
操纵[数据](../device-software/memory-hierarchy.md)的张量
和[线程](../device-software/thread-hierarchy.md)。事实并非如此
与 [CuTe DSL](cute-dsl.md) 混淆，它暴露了
通过 Python 中的领域特定语言 (DSL) 实现CuTe/CUTLASS 模板。
在 CuTe 之上，CUTLASS 公开了一个仅标头的 CUDA C++ 库，该库在 3
关卡：整体`device`、单个
[`kernel`](../device-software/kernel.md)，或`collective`
[线程](../device-software/thread.md)（通常是
[线程块](../device-software/thread-block.md))。在`collective`
层，矩阵-矩阵乘法通常分为“主循环”和
“尾声”。主循环表达核心算法，如平铺策略。
尾声描述了后处理步骤，例如缩放的应用
因子或标量非线性（在神经网络中流行）。
CUTLASS 非常常用于编写一些性能最高的内核，
特别是最近硬件上的矩阵-矩阵乘法
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)。
这些内核需要仔细编程
[Tensor Cores](../device-hardware/tensor-core.md) 实现任何目标
就像巅峰[性能](../perf.md)。
CUTLASS 是
[开源并可在 GitHub 上获取](https://github.com/nvidia/cutlass)。的
库还包括许多高性能开源的实现
使用 CUTLASS 的内核，它们经常在其他地方用作参考
开源内核开发。我们强烈推荐
[Colfax International 的 Jay Shah 的热门教程](https://research.colfax-intl.com/),
详细解释了CUTLASS的关键组件是如何实现的
最大性能。但请注意，就像大多数 C++ 模板元编程一样，
CUTLASS 不适合胆小的人！