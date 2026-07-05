---
title: "什么是 CuTe DSL？"
---


CuTe DSL 是一种基于 Python 的领域特定语言 (DSL)，用于编写和
高动态编译[内核](../device-software/kernel.md)
性能和高开发人员生产力。
CuTe DSL 是 [CUTLASS](cutlass.md) 的一部分，集合
[CUDA C++](cuda-c.md) 模板和 DSL。不像
[cuBLAS](cublas.md) 或
[cuDNN](cudnn.md)，提供随时调用的内核
对于常见操作，CUTLASS堆栈提供了可组合定义的工具
高性能内核。
CuTe DSL的核心抽象包括布局、张量、硬件原子和
平铺操作。布局描述了数据在内存中和跨内存的组织方式
线程。张量将数据指针或迭代器与布局元数据结合起来。原子
表示基本的硬件运算，例如矩阵乘法累加
(MMA) 或内存拷贝。平铺操作描述了原子如何应用于
[线程块](../device-software/thread-block.md) 和
[warps](../device-software/warp.md)。有关底层详细信息，请参阅
[CuTe](cute.md)。
当从Python启动CuTe DSL内核时，Python程序调用
`@cute.jit` 函数，该函数启动 `@cute.kernel` 函数。
`@cute.jit` 装饰器声明一个可以调用的 JIT 编译函数
来自 Python 或其他 CuTe DSL 函数。 `@cute.kernel` 装饰器
定义了可以从 `@cute.jit` 函数启动的 GPU 内核函数。
Python代码无法直接调用`@cute.kernel`函数。
例如，让我们看一下用于 elementwise 的朴素（未优化）CuTe DSL 内核
两个一维张量相加——GPU编程的“hello world”
这可以追溯到
[Ian Buck 的 Brook 框架](https://graphics.stanford.edu/papers/brookgpu/brookgpu.pdf)
之前和启发
[CUDA](../device-software/cuda-programming-model.md)。您可以编辑这个
内核并使用以下命令在 B200 GPU 上执行它
[这个Modal笔记本](https://modal.com/notebooks/modal-labs/examples/nb-Vnwf5bQck2WSSETJUPk2UD)。
```python
import cutlass.cute as cute
import torch

Tensor = cute.Tensor | torch.Tensor


@cute.kernel
def elem_add_kernel(a: cute.Tensor, b: cute.Tensor, out: cute.Tensor):
    block_x, _, _ = cute.arch.block_idx()
    block_dim_x, _, _ = cute.arch.block_dim()
    thread_x, _, _ = cute.arch.thread_idx()

    i = block_x * block_dim_x + thread_x

    if i < out.shape[0]:
        out[i] = a[i] + b[i]


@cute.jit
def elem_add(a: Tensor, b: Tensor, out: Tensor):
    n = out.shape[0]
    threads_per_block = 128
    blocks = (n + threads_per_block - 1) // threads_per_block

    elem_add_kernel(a, b, out).launch(
        grid=(blocks, 1, 1),
        block=(threads_per_block, 1, 1),
    )
```

`elem_add_kernel` 函数是
[内核](../device-software/kernel.md)。每个
[thread](../device-software/thread.md) 计算一个输出元素。的
全局元素索引`i`是根据
[线程块](../device-software/thread-block.md)索引，数量
块中的线程，以及块内的线程索引：
```python
i = block_x * block_dim_x + thread_x
```

`elem_add`函数计算覆盖所需的线程块数
输出张量并用一维启动内核
[线程块网格](../device-software/thread-block-grid.md)。
这个例子是教学用的，没有经过优化。即便如此，它也显示出良好的基础
访问模式：相邻线程读取`a`和`b`的相邻元素，然后
写入`out`的相邻元素。这就是合并所需的模式
访问[全局内存](../device-software/global-memory.md)；看到
[内存合并访问](../perf/memory-coalescing.md)。
布局问题是CuTe DSL对于高性能有用的原因之一
内核。 [性能](../perf.md) 的工程很困难，因为
内核必须紧密映射到硬件：哪些线程处理哪些数据，如何处理
内存被访问、工作如何平铺以及哪些硬件操作
生成的代码应该使用。 CuTe DSL允许程序员表达这些映射
显式地在各种形状中重用大部分相同的内核代码
和
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)。
这对于来自其他领域的注重性能的工程师来说可能会感到惊讶——
用Python这样的解释性语言编写的程序如何能够参与竞争
用编译语言编写的程序？
答案是CuTe DSL内核是即时编译的（JIT）。 Python
源代码被转换为抽象语法树（AST），并通过代理进行追踪
参数，然后编译。请注意，只有 Python 语义的子集是
JIT 编译的代码支持。
在撰写本文时，在 CUTLASS 4.x 中，编译堆栈通过
[多级中间表示（MLIR）](https://mlir.llvm.org/)到
[PTX](../device-software/parallel-thread-execution.md) 红外至
之前的设备特定 [SASS](../device-software/streaming-assembler.md)
正在被处决。
考虑 [FlashAttention-4](https://arxiv.org/abs/2603.05451) 内核。我们的
[写](https://modal.com/blog/reverse-engineer-flash-attention-4) 开放
源代码演示了它如何使用流水线 warp 专业化，
[Tensor Core](../device-hardware/tensor-core.md)操作，以及
[Tensor Memory](../device-hardware/tensor-memory.md) &
[Tensor Memory Accelerator](../device-hardware/tensor-memory-accelerator.md)
操作直接从CuTe DSL实现最先进的性能。
有关CuTe DSL的更多详细信息，请参阅NVIDIA 的
[CuTe DSL文档](https://docs.nvidia.com/cutlass/4.4.2/media/docs/pythonDSL/cute_dsl.html)
和
[CuTe DSL概述博客](https://developer.nvidia.com/blog/achieve-cutlass-c-performance-with-python-apis-using-cute-dsl/)。