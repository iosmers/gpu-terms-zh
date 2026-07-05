---
title: "什么是内存带宽？"
---


内存带宽是数据在内存之间传输的最大速率
不同级别的
[内存层次结构](../device-software/memory-hierarchy.md)。
它表示移动数据时理论上可实现的最大吞吐量
每秒字节数。它决定了“内存屋顶”的坡度
硬件的[车顶线模型](roofline-model.md)。
一个完整的系统中有许多内存带宽——每一级之间都有一个
[内存层次结构](../device-software/memory-hierarchy.md)。
最重要的带宽是之间的带宽
[GPU RAM](../device-hardware/gpu-ram.md) 和
[寄存器文件](../device-hardware/register-file.md)
[Streaming Multiprocessors (SMs)](../device-hardware/streaming-multiprocessor.md),
因为[工作集](https://en.wikipedia.org/wiki/Working_set_size)
大多数[内核](../device-software/kernel.md)只适合
[GPU RAM](../device-software/memory-hierarchy.md)，没有更高的地方
在[内存层次结构](../device-software/memory-hierarchy.md)中。它
正是由于这个原因，该带宽是主要使用的带宽
GPU的[Roofline 建模](roofline-model.md)
[内核](../device-software/kernel.md)性能。
现代 GPUs 的内存带宽以每秒 TB 为单位。对于
例如，[B200 GPUs](https://modal.com/blog/introducing-b200-h200) 有一个
HBM3e 内存的（双向）内存带宽为 8 TB/秒。这个就很多了
低于[算术带宽](arithmetic-bandwidth.md)
这些 GPUs 中的 [Tensor Cores](../device-hardware/tensor-core.md)，
导致[脊点](roofline-model.md)增加
[算术强度](arithmetic-intensity.md)。
NVIDIA 数据中心GPUs Ampere 之间的代表性带宽数字
和Blackwell
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)
列于下表中。
| **系统（计算/内存）**                                                                                                                               | **[算术带宽](arithmetic-bandwidth.md) (TFLOPs/s)** | **内存带宽（TB/秒）** | **[岭点](roofline-model.md)（FLOPs/字节）** |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------------------------------------------------------------------------: | --------------------------: | ----------------------------------------------------------------: |
| [A100 80GB SXM BF16 TC / HBM2e](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet-us-nvidia-1758950-r4-web.pdf) |                                                                            312 |                           2 |                                                               156 |
| [H100 SXM BF16 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                            |                                                                            989 |                        3.35 |                                                               295 |
| [B200 BF16 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                   |                                                                           2250 |                           8 |                                                               281 |
| [H100 SXM FP8 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                             |                                                                           1979 |                        3.35 |                                                               592 |
| [B200 FP8 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                                                           4500 |                           8 |                                                               562 |
| [B200 FP4 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                                                           9000 |                           8 |                                                              1125 |
