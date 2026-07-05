---
title: "什么是峰值速率？"
---


峰值速率是硬件系统可以达到的理论最大速率
完成工作。
峰值速率代表GPU性能的绝对上限，当每个
执行单元以最大能力以完美的效率运行。它假设
理想的操作，没有资源限制
([寄存器](../device-software/registers.md),
[内存带宽](memory-bandwidth.md)、同步
障碍等）造成[瓶颈](performance-bottleneck.md)。
峰值速率是衡量所有已实现绩效的标准。
它将[compute-bound](compute-bound.md)“屋顶”设置为
[Roofline 分析](roofline-model.md)。它的分母是
报告中的利用率
[管道利用率](pipe-utilization.md) 指标和
[GPU利用率的最终仲裁者](https://modal.com/blog/gpu-utilization-guide)。
富有诗意的是，NVIDIA工程师经常称其为“光速”——光速的极限
由物理学决定的程序速度。
Peak rate is computed directly from the fixed hardware specifications of each
GPU架构。
例如，
[NVIDIAH100GPU](https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c)
具有132个SMs，每个包含128个FP32核心，可以发出1个单精度Fused
乘加 (`FMA`) 运算，每个运算包含 2 个浮点运算
核心。那是 33,792
[每个时钟的指令](https://en.wikipedia.org/wiki/Instructions_per_cycle)。
H100 可以以 1980 MHz 的最大速率运行其计算子系统时钟
（每秒百万个时钟）当使用 FP32 内核时，因此峰值速率为
669,080 亿次浮点运算，即 66.9 万亿次浮点运算。
这与 FP32 TFLOPS（非张量）峰值速率精确匹配
[NVIDIA 的H100白皮书](https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c)。