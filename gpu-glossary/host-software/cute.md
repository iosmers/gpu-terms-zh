---
title: "什么是 CuTe？"
---


CUDA 模板 (CuTe) 仅包含标题
[CUDA C++](cuda-c.md) 内的库
[CUTLASS](cutlass.md) 用于描述和操作
[data](../device-software/memory-hierarchy.md) 的张量和
[线程](../device-software/thread-hierarchy.md)。
顾名思义，CuTe使用CUDA C++
[模板](https://en.cppreference.com/cpp/language/templates)。模板是
C++ 实施
[参数多态性](https://bartoszmilewski.com/2014/09/22/parametricity-money-for-nothing-and-theorems-for-free/),
您可能遇到过以下形式的
[泛型](https://doc.rust-lang.org/rust-by-example/generics.html) 在其他
语言。多态函数编写一次，但可以对输入进行操作
不同类型。 CuTe 请勿与
[CuTe DSL](cute-dsl.md)，通过暴露CuTe/CUTLASS
Python 中的领域特定语言 (DSL)。
CuTe类型系统的核心是`Layouts`。 `Layouts` 描述正则
访问 CuTe `Tensors` 的模式。 `Tensors` 将 `Layout` 与
指向[内存](../device-software/memory-hierarchy.md)的指针。这些
`Layouts` 至关重要的是，它们是可组合的——它们形成
[类别](https://arxiv.org/abs/2601.05972) 具有
[丰富的代数](https://arxiv.org/abs/2603.02298) 因此将两者结合起来
表现力和结构。请注意，`Layout`本身由以下组成
`Shape`和`Stride`元组用于描述内存范围以及如何遍历
他们。
CuTe 使用类型系统对内存等关键程序元数据进行编码
组织、跨步访问和平铺，以便
[编译器](nvcc.md)可以检查很多方面
在应用优化时保持正确性并保留不变量。这允许
对于非常高级的元编程
[内核](../device-software/kernel.md) 不牺牲性能。
例如，相同的模板可以编译成高度优化的内核
跨越几个
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)。
由于布局是在编译时解析的，因此内存访问为零
额外的运行时开销，否则可能会杀死
[性能](../perf.md)对于
[memory-bound](../perf/memory-bound.md) 工作负载。
有关更多详细信息，请参阅 NVIDIA 的
[CuTe文档](https://docs.nvidia.com/cutlass/4.4.2/media/docs/cpp/cute/index.html)。
下面基于CuTe的矩阵转置内核，基于最初的“朴素”
实施自
[科尔法克斯国际这篇文章](https://research.colfax-intl.com/tutorial-matrix-transpose-in-cutlass/),
演示了CuTe的核心功能和类型——模板、形状、布局、
和张量。您可以通过以下方式在 H100 上运行它
[这个Modal笔记本](https://modal.com/notebooks/modal-labs/examples/nb-owEUD0kdSVeL4KeEX5sjh1)。
```cpp
// one CuTe trick: transpose a row-major matrix just using Layouts
template <typename T>
__global__ void transpose_kernel(const T* __restrict__ d_S,
                                 T* __restrict__ d_D,
                                 int M, int N)
{
    // define the Shape of tiles worked on by thread blocks
    using b = Int<32>;
    auto block_shape = make_shape(b{}, b{});

    // define the Shape of input/output Tensors
    auto tensor_shape = make_shape(M, N);

    // define the Layout of the input and output Tensors in global memory
    auto gmemLayoutS  = make_layout(tensor_shape, GenRowMajor{}); // input:  row-major
    auto gmemLayoutDT = make_layout(tensor_shape, GenColMajor{}); // output: col-major

    // construct the Tensors
    auto tensor_S  = make_tensor(make_gmem_ptr(d_S), gmemLayoutS);
    auto tensor_DT = make_tensor(make_gmem_ptr(d_D), gmemLayoutDT);

    // define a tile-ing of the Tensors (as a "Tensor of Tensors")
    auto tiled_tensor_S  = tiled_divide(tensor_S,  block_shape);
    auto tiled_tensor_DT = tiled_divide(tensor_DT, block_shape);

    // pull out the tiles this thread block will be working on
    auto tile_S  = tiled_tensor_S (make_coord(_, _), blockIdx.x, blockIdx.y);
    auto tile_DT = tiled_tensor_DT(make_coord(_, _), blockIdx.x, blockIdx.y);

    // create a Layout for threads in the thread block
    auto thr_layout = make_layout(
        make_shape(Int<8>{}, Int<32>{}),
        GenRowMajor{}
    );

    // pull out the tile this thread will work on
    auto thr_tile_S  = local_partition(tile_S,  thr_layout, threadIdx.x);
    auto thr_tile_DT = local_partition(tile_DT, thr_layout, threadIdx.x);

    // define a "Tensor" in register memory
    auto rmem = make_tensor_like<T>(thr_tile_S);

    // copy tile into registers
    copy(thr_tile_S, rmem);
    // copy tile out of registers as though it were column-major
    copy(rmem, thr_tile_DT);
}
```
