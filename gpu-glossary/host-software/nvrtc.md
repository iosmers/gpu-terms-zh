---
title: "什么是 NVIDIA Runtime Compiler（nvrtc）？"
abbreviation: nvrtc
---


NVIDIA Runtime Compiler (`nvrtc`) 是CUDA的运行时编译库
C. 将 [CUDA C++](cuda-c.md) 编译为
[PTX](../device-software/parallel-thread-execution.md) 无需
单独推出
[NVIDIA CUDA Compiler Driver](nvcc.md) (`nvcc`) 在
另一个过程。它被一些库或框架用来，例如，映射
生成的 C/C++ 代码
[PTX](../device-software/parallel-thread-execution.md) 可以运行的代码
在 GPU 上。
请注意，这个 [PTX](../device-software/parallel-thread-execution.md) 是
然后进一步进行 JIT 编译
[PTX](../device-software/parallel-thread-execution.md) 红外到
[SASS组装](../device-software/streaming-assembler.md)。这样就完成了
由 [NVIDIA GPU 司机](nvidia-gpu-drivers.md) 和
与NVRTC所做的编译不同。 CUDA 二进制文件包含
[PTX](../device-software/parallel-thread-execution.md)，根据需要
向前兼容，也经过这个编译步骤。
NVRTC 是闭源的。你可以找到它的文档
[这里](https://docs.nvidia.com/cuda/nvrtc/index.html)。