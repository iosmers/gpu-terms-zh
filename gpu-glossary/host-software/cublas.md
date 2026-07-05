---
title: "什么是 cuBLAS？"
---


cuBLAS（CUDA基本线性代数子例程）是NVIDIA 的高性能
的实施
[基础线性代数子程序(BLAS)](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms)
标准。它是一个专有的软件库，提供高度优化的
[kernels](../device-software/kernel.md) 用于常见线性代数
操作。
而不是编写和优化矩阵乘法等常见运算
从头开始，开发人员可以从其主机代码调用 cuBLAS 函数。的
库包含大量内核，每个内核都针对特定数据进行了微调
类型（例如 FP32、FP16）、矩阵大小和
[Streaming Multiprocessor (SM) 架构](../device-hardware/streaming-multiprocessor-architecture.md)。
在运行时，cuBLAS使用（未知）内部启发法来选择最
高性能内核及其最佳启动参数。因此，cuBLAS 是
大多数[高性能](../perf.md)数值计算的基础
在 NVIDIA GPUs 上，并被 PyTorch 等深度学习框架广泛使用
加速其核心业务以及更专业的业务
[内核](../device-software/kernel.md) 库，例如
[cuDNN](cudnn.md)。
使用 cuBLAS 时最常见的错误来源是矩阵数据
布局。由于历史原因，并保持与原版的兼容性
BLAS 标准（用 Fortran 编写），cuBLAS 期望矩阵位于
[列主顺序](https://en.wikipedia.org/wiki/Row-_and_column-major_order)。
这与 C、C++ 和 Python 中常用的行优先顺序相反。
此外，BLAS 函数不仅需要知道操作的大小
（例如，`M`、`N`、`K`），以及如何在内存中查找每列的开头。
这是由主尺寸指定的（例如`lda`）。领先维度
是连续列之间的步幅。当使用整个分配的
矩阵，主要维度只是行数。不过，如果工作
对于子矩阵，前导维度将是子矩阵中的行数
从中获取子矩阵的较大父矩阵。
幸运的是，对于像 GEMM 这样的计算密集型内核来说，它不是
将矩阵从行优先重新排序为列优先所必需的。相反，我们可以
使用数学恒等式：如果`C = A @ B`，则`C^T = B^T @ A^T`。的
关键的见解是，以行优先顺序存储的矩阵具有完全相同的内存
布局作为其转置以列优先顺序存储。因此，如果我们提供
我们的行主矩阵 `A` 和 `B` 到 cuBLAS 但交换它们在
函数调用（连同它们的维度），cuBLAS将计算`C^T`并且
按列优先顺序输出。由此产生的内存块，当
以行优先解释，正是我们想要的矩阵`C`。这种技术
在以下函数中演示：
```cpp
#include <cublas_v2.h>

// performs single-precision C = alpha * A @ B + beta * C
// on row-major matrices using cublasSgemm
void sgemm_row_major(cublasHandle_t handle, int M, int N, int K,
                     const float *alpha,
                     const float *A, const float *B,
                     const float *beta,
                     float *C) {

  // A is M x K (row-major), cuBLAS sees it as A^T (K x M, column-major),
  //   the leading dimension of A^T is K
  // B is K x N (row-major), cuBLAS sees it as B^T (N x K, column-major),
  //   the leading dimension of B^T is N
  // C is M x N (row-major), cuBLAS sees it as C^T (N x M, column-major),
  //   the leading dimension of C^T is N

  // note the swapped A and B, and the swapped M and N
  cublasSgemm(handle, CUBLAS_OP_N, CUBLAS_OP_N,
              N, M, K,
              alpha,
              B, N,  // leading dimension of B^T
              A, K,  // leading dimension of A^T
              beta,
              C, N); // leading dimension of C^T
}
```

此示例的完整、可运行版本可在
[神箭](https://godbolt.org/z/axzYb75ro)。
`CUBLAS_OP_N` 标志指示内核使用提供的矩阵
（从其角度来看没有额外的转置操作）。
要使用 cuBLAS 库，必须链接它（例如使用标志 `-lcublas`
使用 [nvcc](nvcc.md)) 编译时。其功能是
通过 `cublas_v2.h` 标头公开。
有关 cuBLAS 的更多信息，请参阅
[官方cuBLAS文档](https://docs.nvidia.com/cuda/cublas/)。