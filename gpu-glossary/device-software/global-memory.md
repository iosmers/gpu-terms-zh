---
title: "什么是全局内存？"
---


![全局内存是[CUDA 编程模型](cuda-programming-model.md)中[内存层次结构](memory-hierarchy.md)的最高级别。它存储在[GPURAM](../device-hardware/gpu-ram.md)中。修改自NVIDIA 的[CUDA复习：CUDA 编程模型](https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/)和NVIDIA[CUDA C++编程指南](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model).](../assets/images/light-cuda-programming-model.svg)
作为
[CUDA 编程模型](cuda-programming-model.md),
每个级别的
[线程层次结构](thread-hierarchy.md) 可以访问
匹配内存
[内存层次结构](memory-hierarchy.md)。这段内存
可用于协调和沟通，由程序员管理
（不是硬件或运行时）。
该内存层次结构的最高级别是全局内存。全局内存
其范围和生命周期都是全球性的。也就是说，每个人都可以访问它
[线程](thread.md) 在
[线程块网格](thread-block-grid.md)及其
生命周期与程序的执行时间一样长。
对全局内存中数据结构的访问可以在所有
使用原子指令的访问器，如CPU内存。在一个
[协作线程数组](cooperative-thread-array.md),
访问可以更紧密地同步，例如有障碍。
这个级别的
[内存层次结构](memory-hierarchy.md)通常是
在[GPU的RAM](../device-hardware/gpu-ram.md)中实现并且
使用由主机提供的内存分配器从主机分配
[CUDA Driver API](../host-software/cuda-driver-api.md) 或
[CUDA Runtime API](../host-software/cuda-runtime-api.md)。
不幸的是，术语“global”与 中的 `__global__` 关键字相冲突。
[CUDA C/C++](../host-software/cuda-c.md)，注释函数
在主机上启动但在设备上运行
([kernels](kernel.md))，而全局内存只是
在设备上。早期CUDA建筑师 Nicholas Wilt 苦涩地指出，这种选择
是为了“最大程度地让开发人员感到困惑”
[_CUDA 手册_](https://www.cudahandbook.com/)。