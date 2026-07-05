---
title: "什么是算术带宽？"
---


算术带宽是[峰值速率](peak-rate.md)
算术工作可以由系统执行。
它代表可实现的吞吐量的理论最大值
每秒算术运算。它决定了“计算屋顶”的高度
在硬件的[Roofline 模型](roofline-model.md)中。
一个完整的系统中有许多算术带宽——每个算术带宽一个
为执行算术提供带宽的硬件单元分组
操作。
在许多GPUs上，最重要的算术带宽是
[CUDA Cores](../device-hardware/cuda-core.md) 对于浮点
算术。 GPUs 通常为浮点运算提供更多带宽
比整数运算，以及关键
[Compute Unified Device Architecture(CUDA)](../device-hardware/cuda-device-architecture.md)
是 [CUDA Cores](../device-hardware/cuda-core.md) 和支持
系统为GPU应用程序提供统一的计算接口（与之前的不同）
GPU 架构）。
但在最近的GPUs，架构的统一性因
引入[Tensor Cores](../device-hardware/tensor-core.md)，其中
仅执行矩阵乘法运算，但执行速度要高得多
算术带宽比
[CUDA Cores](../device-hardware/cuda-core.md) -- 比例为 100:1
之间 [Tensor Core](../device-hardware/tensor-core.md) 和
[CUDA Core](../device-hardware/cuda-core.md) 带宽是一个很好的规则
拇指。这使得 [Tensor Core](../device-hardware/tensor-core.md)
算术带宽最重要
[kernels](../device-software/kernel.md) 希望最大化
性能。
当代GPUs有[Tensor Core](../device-hardware/tensor-core.md)
以 petaFLOPS 为单位测量的算术带宽 — 千万亿浮点
每秒操作数。例如，
[B200 GPUs](https://modal.com/blog/introducing-b200-h200) 的带宽为
运行 4 位浮点矩阵乘法时为 9 PFLOPS。
NVIDIA 数据中心GPUs Ampere 之间的代表性带宽数字
和Blackwell
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)
列于下表中。
| **系统（计算/内存）**                                                                                                                               | **算术带宽 (TFLOPs/s)** | **[内存带宽](memory-bandwidth.md) (TB/s)** | **[岭点](roofline-model.md)（FLOPs/字节）** |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------: | -----------------------------------------------------------------: | ----------------------------------------------------------------: |
| [A100 80GB SXM BF16 TC / HBM2e](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet-us-nvidia-1758950-r4-web.pdf) |                                 312 |                                                                  2 |                                                               156 |
| [H100 SXM BF16 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                            |                                 989 |                                                               3.35 |                                                               295 |
| [B200 BF16 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                   |                                2250 |                                                                  8 |                                                               281 |
| [H100 SXM FP8 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                             |                                1979 |                                                               3.35 |                                                               592 |
| [B200 FP8 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                4500 |                                                                  8 |                                                               562 |
| [B200 FP4 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                9000 |                                                                  8 |                                                              1125 |
