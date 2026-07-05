---
title: "什么是 NVIDIA CUDA Compiler Driver（nvcc）？"
abbreviation: nvcc
---


NVIDIA CUDA Compiler Driver 是一个编译工具链
[CUDA C/C++](cuda-c.md) 程序。它输出二进制
符合主机 ABI 的可执行文件并包括
[PTX](../device-software/parallel-thread-execution.md) 和/或
[SASS](../device-software/streaming-assembler.md) 在
GPU — 所谓的“胖二进制文件”。这些二进制文件可以用相同的方法检查
用于其他二进制文件的工具，例如 Linux 上的 `readelf`，但也可以另外使用
用专门的手段操纵
[CUDA 二进制实用程序](cuda-binary-utilities.md)。
包含的[PTX](../device-software/parallel-thread-execution.md)代码
版本控制者
[Compute Capability](../device-software/compute-capability.md),
通过将 `compute_XYz` 值传递给 `--gpu-architecture` 或
`--gpu-code` 选项。
包含的[SASS](../device-software/streaming-assembler.md)代码是
版本控制者
[SM架构版本](../device-hardware/streaming-multiprocessor-architecture.md),
通过将 `sm_XYz` 值传递给 `--gpu-architecture` 或
`--gpu-code` 选项。将`compute_XYz`传递给`--gpu-code`也会触发
[SASS](../device-software/streaming-assembler.md)代码的生成
与相同的版本
[PTX](../device-software/parallel-thread-execution.md)。
主机/CPU代码的编译是使用主机系统的编译器驱动程序完成的，
例如`gcc` 编译器驱动程序。请注意，编译器驱动程序不应
与硬件驱动程序混淆，例如
[NVIDIA GPU 驱动程序](nvidia-gpu-drivers.md)。
可以找到`nvcc`的文档
[这里](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/)。