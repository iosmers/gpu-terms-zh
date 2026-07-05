---
title: "什么是算术强度？"
---


算术强度是算术运算与内存运算的比率
在[内核](../device-software/kernel.md)中。
![在[Roofline 模型](roofline-model.md)中，操作/算术强度绘制在水平轴上。图表改编自 [Williams、Waterman 和 Patterson (2008)](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf).](../assets/images/light-roofline-model.svg)
高算术强度表明
[kernel](../device-software/kernel.md) 执行许多算术
加载的每个字节的操作。由于两者之间的比率很高
[算术带宽](arithmetic-bandwidth.md) 和
[内存带宽](memory-bandwidth.md)在现代GPUs中，最
高效的内核具有较高的算术强度。这意味着当提升
内存[瓶颈](performance-bottleneck.md)，我们经常可以
将工作从内存子系统转移到计算子系统，从而节省
[内存带宽](memory-bandwidth.md) 但增加了负载
关于算术单位。
例如，将数据压缩为
[全局内存](../device-software/global-memory.md)减少内存
由于需要传输的字节较少，因此可以减少流量，但计算单元必须
执行额外的解压操作。如果我们以前
[瓶颈](performance-bottleneck.md) 内存，这可以
提高性能。它还增加了 FLOP 与移动字节的比率，
增加算术强度。
作为另一个例子，
[反向传播算法](https://www.nature.com/articles/323533a0)创建
长寿命中间体（激活值）通常必须存储在
[全局内存](../device-software/global-memory.md) 前进时
传球，然后在向后传球时收回。在某些情况下，更快
仅存储这些中间体的一小部分，然后重新计算剩余部分（a
称为[梯度检查点](https://arxiv.org/abs/1604.06174))的技术，
这增加了算术强度。
因为不同的算法本质上有不同的运算和内存
由于复杂性不同，它们在算术强度上本质上是不同的。安
运算复杂度为 O(1)、内存复杂度为 O(N) 的算法的复杂度为 O(1/N)
算术强度扩展规律，而运算复杂度为 O(N) 且
O(1) 内存复杂度具有 O(N) 算术强度扩展规律。
| **核心**                |    **失败次数** | **移动的字节** | **算术强度** | **算术强度扩展规律** |
| :------------------------ | -----------: | --------------: | -----------------------: | -------------------------------: |
| SAXPY y = ax + y          |           2N |             12N |                      1/6 |                             复杂度(1) |
| 单精度实数 FFT | 5/2 N log(N) |             16N |              5/32对数(N) |                        O(log(N)) |
| SGEMM C = A @ B + C       |         2N^3 |           16N^2 |                      N/8 |                             在） |

值得注意的是，矩阵乘法是线性缩放的，即在算术中是 O(N)
强度 — 操作复杂度为 O(N^3)，内存复杂度为 O(N^2)
复杂性。这种有利的缩放使得映射矩阵的应用变得容易
乘法到面向算术强度的硬件上（参见中的讨论
[关于Roofline 建模的文章](roofline-model.md))。它是一个
基于矩阵的机器学习算法成功的关键秘密
过去几十年里，乘法就像神经网络一样。
对于应用于 Bahdanau 注意力的算术强度的讨论，使用
在 Transformer 神经网络中，请参阅
[本文](https://arxiv.org/abs/2505.21487)，作者：Zadouri、Strauss 和 Dao。
工作所需的最低算术强度为
[compute-bound](compute-bound.md)（即越过脊点
[Roofline 模型](roofline-model.md)) 的点是固定的
系统的参数，因此只需要导出一次。脊点
近期NVIDIA数据中心GPUs的算术强度出现在表中
下面。请注意，最高脊点从 Ampere 开始增加
至 Hopper 至 Blackwell
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)。
| **系统（计算/内存）**                                                                                                                               | **[算术带宽](arithmetic-bandwidth.md) (TFLOPs/s)** | **[内存带宽](memory-bandwidth.md) (TB/s)** | **[岭点](roofline-model.md)（FLOPs/字节）** |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------- | -----------------------------------------------------------------------------: | -----------------------------------------------------------------: | ----------------------------------------------------------------: |
| [A100 80GB SXM BF16 TC / HBM2e](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet-us-nvidia-1758950-r4-web.pdf) |                                                                            312 |                                                                  2 |                                                               156 |
| [H100 SXM BF16 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                            |                                                                            989 |                                                               3.35 |                                                               295 |
| [B200 BF16 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                   |                                                                           2250 |                                                                  8 |                                                               281 |
| [H100 SXM FP8 TC / HBM3](https://resources.nvidia.com/en-us-gpu-resources/h100-datasheet-24306)                                                             |                                                                           1979 |                                                               3.35 |                                                               592 |
| [B200 FP8 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                                                           4500 |                                                                  8 |                                                               562 |
| [B200 FP4 TC / HBM3e](https://resources.nvidia.com/en-us-dgx-systems/dgx-b200-datasheet)                                                                    |                                                                           9000 |                                                                  8 |                                                              1125 |
