---
title: "什么是 CUDA Binary Utilities？"
---


CUDA 二进制实用程序是用于检查内容的工具集合
像`nvcc`输出的二进制文件一样，
[NVIDIA CUDA编译器驱动](nvcc.md)。
`cuobjdump` 是一种工具，可用于检查和操作
整个主机二进制文件或通常为 CUDA 特定的 `cubin` 文件
嵌入到这些二进制文件中。
另一个，`nvidisasm`，用于操作`cubin`文件。它可以提取
[SASS 汇编器](../device-software/streaming-assembler.md) 和
操纵它，例如构建控制流图和映射程序集
CUDA 程序文件中的行指令。
你可以找到他们的文档
[这里](https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html)。