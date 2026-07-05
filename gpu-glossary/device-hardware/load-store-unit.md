---
title: "什么是 Load/Store Unit（LSU）？"
abbreviation: LSU
---


Load/Store Unit (LSU) 将请求加载或存储数据到
GPU 的内存子系统。
![H100SM的内部架构。Load/Store Unit以及[Special Function Unit](special-function-unit.md)以粉红色显示。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
最重要的是为了
[CUDA程序员](../host-software/cuda-software-platform.md)，他们
直接与
[Streaming Multiprocessor](streaming-multiprocessor.md)的
片上 SRAM [L1 数据缓存](l1-data-cache.md) 和
间接与片外、设备上
[global RAM](gpu-ram.md) 分别实现
的最低和最高水平
[内存层次结构](../device-software/memory-hierarchy.md)
[CUDA 编程模型](../device-software/cuda-programming-model.md)。