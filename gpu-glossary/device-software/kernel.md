---
title: "什么是 CUDA kernel（核函数）？"
---


![单个内核启动对应[CUDA 编程模型](cuda-programming-model.md)中的一个[线程块网格](thread-block-grid.md)。修改自 NVIDIA 的 [CUDA 复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/) 和 NVIDIA [CUDA C++ 编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
内核是一个单位
[CUDA](cuda-programming-model.md) 代码
程序员通常会编写和组合，类似于中的过程或函数
面向 CPUs 的语言。
与过程不同，内核被调用（“启动”）一次并返回一次，但
执行多次，每次由多个执行一次
[线程](thread.md)。这些处决一般是
并发（它们的执行顺序是不确定的）和并行（它们发生
同时在不同的执行单元上）。
执行内核的所有线程的集合被组织为内核网格 -
又名 [线程块网格](thread-block-grid.md)，
的最高级别
[CUDA 编程模型](cuda-programming-model.md)的
[线程层次结构](thread-hierarchy.md)。一个内核
网格跨多个执行
[Streaming Multiprocessors (SMs)](../device-hardware/streaming-multiprocessor.md)
所以在整个GPU的规模上运作。的匹配级别
[内存层次结构](memory-hierarchy.md) 是
[全局内存](global-memory.md)。
在[CUDA C++](../host-software/cuda-c.md)中，内核传递指针
到设备上的[全局内存](global-memory.md)
当它们被主机调用并且不返回任何内容时——它们只是改变内存。
为了让您了解 CUDA 内核编程，让我们看一下两个
CUDA 内核的“hello world”的实现：矩阵乘法
两个方阵，`A`和`B`。这两种实现的方式有所不同
他们将教科书上的矩阵乘法算法映射到
[线程层次结构](thread-hierarchy.md) 和
[内存层次结构](memory-hierarchy.md)。
在最简单的实现中，受到第一个 matmul 内核的启发
[大规模并行处理器编程](https://www.amazon.com/dp/0323912311)
（第4版，图3.11），每个[线程](thread.md)
完成计算输出矩阵的一个元素的所有工作——加载
转动 `A` 的特定 `row` 和 `B` 的特定 `col`umn 的每个元素
进入[寄存器](registers.md)，乘以
配对元素，对结果求和，并将总和放回
[全局内存](global-memory.md)。
```cpp
__global__ void mm(float* A, float* B, float* C, int N) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    if (row < N && col < N) {
        float sum = 0.0f;
        for (int k = 0; k < N; k++) {
            sum += A[row * N + k] * B[k * N + col];
        }
        C[row * N + col] = sum;
    }
}
```

在这个内核中，每个[线程](thread.md)执行一个
每次读取的浮点运算 (FLOP)
[全局内存](global-memory.md)：乘法和
添加；来自`A`的负载和来自`B`的负载。你永远不会
[使用整个GPU](https://modal.com/blog/gpu-utilization-guide)这样，
由于 [算术带宽](../perf/arithmetic-bandwidth.md)
FLOPs/s 中的 [CUDA Cores](../device-hardware/cuda-core.md) 要高得多
比之间的[内存带宽](../perf/memory-bandwidth.md)
[GPU RAM](../device-hardware/gpu-ram.md) 和
[SMs](../device-hardware/streaming-multiprocessor.md)。
我们可以增加
[FLOPs 与内存操作的比率](../perf/arithmetic-intensity.md)
通过更仔细地将算法中的工作映射到
[线程层次结构](thread-hierarchy.md) 和
[内存层次结构](memory-hierarchy.md)。在
下面的“平铺”matmul 内核，受到第四版图 5.9 的启发
的
[大规模并行处理器编程](https://www.amazon.com/dp/0323912311),
我们映射 `A` 和 `B` 子矩阵的加载以及计算
`C` 的子矩阵
[共享内存](shared-memory.md) 和
[线程块](thread-block.md)分别。
```cpp
#define TILE_WIDTH 16

__global__ void mm(float* A, float* B, float* C, int N) {

    // declare variables in shared memory ("smem")
    __shared__ float As[TILE_WIDTH][TILE_WIDTH];
    __shared__ float Bs[TILE_WIDTH][TILE_WIDTH];

    int row = blockIdx.y * TILE_WIDTH + threadIdx.y;
    int col = blockIdx.x * TILE_WIDTH + threadIdx.x;

    float c_output = 0;
    for (int m = 0; m < N/TILE_WIDTH; ++m) {

        // each thread loads one element of A and one of B from global memory into smem
        As[threadIdx.y][threadIdx.x] = A[row * N + (m * TILE_WIDTH + threadIdx.x)];
        Bs[threadIdx.y][threadIdx.x] = B[(m * TILE_WIDTH + threadIdx.y) * N + col];

        // we wait until all threads in the 16x16 block are done loading into smem
        // so that it contains two 16x16 tiles
        __syncthreads();

        // then we loop over the inner dimension,
        // performing 16 multiplies and 16 adds per pair of loads from global memory
        for (int k = 0; k < TILE_WIDTH; ++k) {
            c_output += As[threadIdx.y][k] * Bs[k][threadIdx.x];
        }
        // wait for all threads to finish computing
        // before any start loading the next tile into smem
        __syncthreads();
    }
    C[row * N + col] = c_output;
}
```

对于加载两个元素的外循环的每次迭代，线程运行 16
内部循环的迭代，执行乘法和加法，每次 16 FLOP
全局内存读取。
这距离矩阵乘法完全优化的内核还很远。
[Anthropic 的 Si Boehm 的工作日志](https://siboehm.com/articles/22/CUDA-MMM)
演练进一步提高 FLOP 与内存读取比率的优化
并将算法更紧密地映射到硬件上。我们的内核类似于
他的内核1和内核3；工作日志涵盖十个内核。
该工作日志和本文仅考虑编写在
[CUDA Cores](../device-hardware/cuda-core.md)。绝对最快
矩阵乘法内核运行在
[Tensor Cores](../device-hardware/tensor-core.md)，其中有很多
更高的[算术带宽](../perf/arithmetic-bandwidth.md)。