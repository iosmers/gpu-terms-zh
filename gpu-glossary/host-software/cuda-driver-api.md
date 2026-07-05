---
title: "什么是 CUDA Driver API？"
---


[CUDA Driver API](https://docs.nvidia.com/cuda/cuda-driver-api/index.html)
是 NVIDIA CUDA 驱动程序的用户空间组件。它提供实用程序
C 标准库用户熟悉的：`cuMalloc` 函数
在GPU设备上分配[内存](../device-software/global-memory.md)，
例如。
![CUDA Toolkit。 CUDA Driver API 位于应用程序或其他工具包组件与 GPU 之间。改编自*专业CUDA C 编程指南*。](../assets/images/light-cuda-toolkit.svg)
很少有CUDA程序是直接使用CUDA Driver API编写的。他们
而是使用
[CUDA Runtime API](cuda-runtime-api.md)。参见
[本节](https://docs.nvidia.com/cuda/cuda-driver-api/driver-vs-runtime-api.html#driver-vs-runtime-api)
CUDA Driver API 文档。
CUDA Driver API 通常不是静态链接的。相反，它是链接的
动态地，通常在名称下
[libcuda.so](libcuda.md) 在 Linux 系统上。
CUDA Driver API 是二进制兼容的：针对旧版本编译的应用程序
CUDA Driver API 的版本可以在具有较新版本的系统上运行
CUDA Driver API。也就是说，操作系统的二进制加载器可能会加载更新的
CUDA Driver API 的版本和程序的功能相同。
分发详情[CUDA C/C++](cuda-c.md)
应用程序，请参阅
[CUDA C/C++最佳实践指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide)
来自 NVIDIA。
CUDA Driver API 是闭源的。你可以找到它的文档
[这里](https://docs.nvidia.com/cuda/cuda-driver-api/index.html)。
尽管它们并不常用，但有些项目试图提供或
使用CUDA Driver API的开源替代方案，例如
[LibreCuda](https://github.com/mikex86/LibreCuda) 和
[小梯度](https://github.com/tinygrad)。参见
[他们的源代码](https://github.com/tinygrad/tinygrad/blob/77f7ddf62a78218bee7b4f7b9ff925a0e581fcad/tinygrad/runtime/ops_nv.py)
了解详情。