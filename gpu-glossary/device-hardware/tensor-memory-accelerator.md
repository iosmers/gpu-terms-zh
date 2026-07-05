---
title: "什么是 Tensor Memory Accelerator（TMA）？"
abbreviation: TMA
---


Tensor Memory 加速器是Hopper和Blackwell中的专用硬件
[建筑](streaming-multiprocessor-architecture.md)
GPUs 旨在加速对多维数组的访问
[GPURAM](gpu-ram.md)。
![H100[Streaming Multiprocessor(SM)](streaming-multiprocessor.md)的内部架构。请注意 [SM](streaming-multiprocessor.md) 底部的Tensor Memory Accelerator，由四个子单元共享。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
TMA从以下位置加载数据
[全局内存](../device-software/global-memory.md)/[GPURAM](gpu-ram.md)
到
[共享内存](../device-software/shared-memory.md)/[L1数据缓存](l1-data-cache.md),
绕过
[寄存器](../device-software/registers.md)/[寄存器文件](register-file.md)
完全。
TMA 的第一个优势来自于减少其他计算和资源的使用
内存资源。 TMA 硬件计算批量仿射内存的地址
访问，即对许多人来说，形式为 `addr = width * base + offset` 的访问
同时访问基数和偏移量，这是数组最常见的访问方式。
将这项工作卸载到 TMA 可以节省空间
[寄存器文件](register-file.md)，减少
“[套准压力](../perf/register-pressure.md)”，并减少需求
在提供的[算术带宽](../perf/arithmetic-bandwidth.md)上
由[CUDA Cores](cuda-core.md)。节省的费用是
对于具有两个或多个的数组的大型（KB 级）访问更为明显
尺寸。
第二个优势来自TMA副本的异步执行模型。
单个[CUDA线程](../device-software/thread.md)可以触发一个大的
复制然后重新加入它的[warp](../device-software/warp.md)来执行
其他工作。那些[线程](../device-software/thread.md)和其他
相同的[线程块](../device-software/thread-block.md)可以
异步检测TMA复制完成后的完成情况，
对结果进行操作（如生产者-消费者模型）。
详情请参阅TMA部分
[Luo等人的Hopper微基准测试论文](https://arxiv.org/abs/2501.12084v1)
和
[NVIDIAHopper调音指南](https://docs.nvidia.com/cuda/hopper-tuning-guide/index.html#tensor-memory-accelerator)。
请注意，尽管有这个名称，Tensor Memory Accelerator 并不加速
使用[Tensor Memory](tensor-memory.md)进行操作。