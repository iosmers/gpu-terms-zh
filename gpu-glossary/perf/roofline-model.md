---
title: "什么是 Roofline 模型？"
---


Roofline 模型是一个简化的、可视化的性能模型，用于快速
确定程序是否受约束
[内存带宽](memory-bandwidth.md) 或
[算术带宽](arithmetic-bandwidth.md)。
![脊点左侧的[内核](../device-software/kernel.md)[受内存子系统的带宽限制](memory-bound.md)，脊点右侧的[内核](../device-software/kernel.md)[受算术子系统的带宽限制](compute-bound.md)。图表改编自 [Williams, Waterman, and Patterson (2008)](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf)，其中介绍了Roofline 模型。](../assets/images/light-roofline-model.svg)
在 Roofline 模型中，两个由硬件决定的“屋顶”为
可能达到的性能设置了“天花板”：
- “计算屋顶”——目标硬件的[峰值速率](peak-rate.md)
  （[CUDA Cores](../device-hardware/cuda-core.md) 或
  [Tensor Cores](../device-hardware/tensor-core.md))，又名
  [算术带宽](arithmetic-bandwidth.md)
- “内存屋顶”——目标硬件的峰值内存吞吐量，又名
  [内存带宽](memory-bandwidth.md)。
这些在平面上可视化
[算术强度](arithmetic-intensity.md)（运算中
x 轴上的每字节）和 x 轴上的性能（以每秒操作数为单位）
y 轴。 “计算屋顶”是一条水平线，高度等于
[算术带宽](arithmetic-bandwidth.md)。“内存
屋顶”是一条斜线，其斜率等于
[内存带宽](memory-bandwidth.md)。坡度是“上升超过
run”，因此该行以每秒字节为单位（每秒操作数
除以每字节的操作数）。
特定的[内核](../device-software/kernel.md) x 坐标告诉
你立即判断是否是根本
[compute-bound](compute-bound.md)（平屋顶下方的点）
或 [memory-bound](memory-bound.md)（倾斜下方的点
屋顶）。 [内核](../device-software/kernel.md)很少遇到
由于[开销](overhead.md)的影响，任一屋顶。
边界上的点，即对角线和水平屋顶相交的地方，是
称为“脊点”。它的x坐标是最小值
[算术强度](arithmetic-intensity.md) 要求
能够摆脱内存
[瓶颈](performance-bottleneck.md)。计算机系统，其
脊点越靠左越容易实现最大性能，
但内存相对于计算的扩展性通常较差
随着时间的推移，将系统的脊点推向右侧。
每个子系统只需导出计算和内存屋顶一次（尽管
重要的是，它们随子系统而变化，而不仅仅是系统；
[Tensor Cores](../device-hardware/tensor-core.md) 的 FLOPS 比
[CUDA Cores](../device-hardware/cuda-core.md))。
NVIDIA 的 NSight Compute 工具会为被分析的[内核](../device-software/kernel.md)
自动执行 Roofline 分析。
Roofline 模型看似简单。请注意，例如，系统
延迟没有出现在图中的任何地方，只出现带宽和
吞吐量。它很简单，因为它非常固执己见，并且理解
这些观点及其推理是理解权力和权力的关键
Roofline 的正确应用。
Roofline 模型由 Samuel Williams、Andrew Waterman 和 David 提出
帕特森在
[这篇2008年论文](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf)。
他们在面对几种硬件扩展趋势时引入了它，这些趋势塑造了
之前和之后的系统架构。
首先，正如帕特森在 2004 年发表的一篇著名论文中分别指出的那样，
[“延迟滞后于带宽”](https://dl.acm.org/doi/pdf/10.1145/1022594.1022596)。
更具体地说，跨计算、内存和存储等子系统，线性
历史上，延迟的改善一直伴随着二次方
带宽的改善。这表明未来的系统将是这样的
GPUs，以吞吐量为导向。
其次，正如长期以来所观察到的，计算子系统（如处理器核心）
其性能扩展速度比内存子系统快得多
[缓存](../device-hardware/l1-data-cache.md) 和
[DRAM](../device-hardware/gpu-ram.md)。这被流行为
[“内存墙”](https://www.eecs.ucf.edu/~lboloni/Teaching/EEL5708_2006/slides/wulf94.pdf)
沃尔夫和麦基于 1994 年提出。
最终，2000 年代初结束了
[登纳德缩放](https://en.wikipedia.org/wiki/Dennard_scaling)，又名递增
相同功率下的时钟速度，主要是由于固定漏电流
晶体管，这带来了功耗和散热问题。增加
时钟速度之前曾推动过通用、面向延迟的系统，例如
CPUs，通过专用硬件。这种放缓并没有伴随着
[摩尔定律](https://en.wikipedia.org/wiki/Moore%27s_law) 中的减速，又名
增加每个芯片的晶体管数量。丰富的建筑解决方案
晶体管的数量，但电力的稀缺是硬件专业化：分解
将计算机分解成专门用于完成不同任务的组件。对于一个
有详细记录的示例，请参阅
[像素视觉核心](https://blog.google/products/pixel/pixel-visual-core-image-processing-and-machine-learning-pixel-2/)
图像协处理器，在第六版第7章中有详细解释
轩尼诗和帕特森
[_计算机体系结构_](https://archive.org/details/computerarchitectureaquantitativeapproach6thedition/page/n13/mode/2up)。
总而言之，这些趋势正确地向作者表明，未来
系统将以吞吐量为导向，并且在各种带宽之间
play，[内存子系统的带宽](memory-bandwidth.md)
将是主要的
[性能瓶颈](performance-bottleneck.md)。
那些想要实现峰值性能的系统的应用程序将
因此需要对该硬件具有高操作强度
专门化操作——在GPUs的情况下，
[算术强度](arithmetic-intensity.md) 为
[Tensor Cores](../device-hardware/tensor-core.md)，也就是说非常
大矩阵乘法。