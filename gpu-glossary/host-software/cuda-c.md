---
title: "什么是 CUDA C++ 编程语言？"
---


CUDA C++是一个实现
[CUDA 编程模型](../device-software/cuda-programming-model.md)
作为 C++ 编程语言的扩展。
CUDA C++ 在 C++ 的基础上添加了一些功能来实现
[CUDA 编程模型](../device-software/cuda-programming-model.md),
包括：
- **[内核](../device-software/kernel.md) 定义**
  **`__global__`**。 CUDA [内核](../device-software/kernel.md) 是
  实现为接受指针并具有返回类型的C++函数
  `void`，用此关键字注释。
- **[内核](../device-software/kernel.md) 与 **`<<<>>>`** 一起启动**。
  [内核](../device-software/kernel.md) 从 CPU 主机执行
  使用三括号语法设置
  [线程块网格](../device-software/thread-block-grid.md)
  尺寸。
- **[共享内存](../device-software/shared-memory.md)分配**
  使用 `shared` 关键字，**屏障同步**
  `__syncthreads()` 内在函数，以及
  **[线程块](../device-software/thread-block.md)** 和
  **[线程](../device-software/thread.md) 索引**
  `blockDim` 和 `threadIdx` 内置变量。
CUDA C++ 程序由主机 C/C++ 编译器驱动程序组合编译
就像 `gcc` 和
[NVIDIA CUDA Compiler Driver](nvcc.md)，`nvcc`。
有关如何在 [Modal](https://modal.com) 上使用 CUDA C++ 的信息，请参阅
[本指南](https://modal.com/docs/guide/cuda)。