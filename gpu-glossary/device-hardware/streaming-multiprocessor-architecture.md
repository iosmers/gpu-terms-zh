---
title: "什么是 Streaming Multiprocessor 架构？"
---


[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)
使用定义其兼容性的特定“架构”进行版本控制
与
[Streaming Assembler (SASS)](../device-software/streaming-assembler.md)
代码。
![具有“Hopper”SM90 架构的Streaming Multiprocessor。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
![具有原始“Tesla”SM架构的Streaming Multiprocessor。改编自[Fabien Sanglard的博客](https://fabiensanglard.net/cuda)](../assets/images/light-tesla-sm.svg)
大多数[SM](streaming-multiprocessor.md)版本都有
两个组件：主要版本和次要版本。
主要版本_几乎_与GPU架构系列同义。对于
例如，所有SM版本`6.x`都属于Pascal架构。一些NVIDIA
文档甚至
[直接提出此主张](https://docs.nvidia.com/cuda/ptx-writers-guide-to-interoperability/index.html)。
但是，举个例子， Ada GPUs 有
[SM](streaming-multiprocessor.md)架构
版本`8.9`，与AmpereGPUs相同的主要版本。
目标 [SM](streaming-multiprocessor.md) 版本
[SASS](../device-software/streaming-assembler.md)编译即可
调用`nvcc`时指定，
[NVIDIA CUDA Compiler Driver](../host-software/nvcc.md)。兼容性
明确不保证跨主要版本。有关兼容性的更多信息
跨次要版本，请参阅
[文档](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#gpu-feature-list)
对于[nvcc](../host-software/nvcc.md)。