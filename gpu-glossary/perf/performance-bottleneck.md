---
title: "什么是性能瓶颈？"
---


瓶颈限制了液体的倒出速度；一个
系统中隐喻的性能瓶颈限制了任务执行的速度
可以完成。
像这样的 ![[Roofline 图](roofline-model.md) 用于快速识别面向吞吐量的系统中的性能瓶颈。改编自 [Williams、Waterman 和 Patterson (2008)](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf).](../assets/images/light-roofline-model.svg)
瓶颈是性能优化的目标。教科书的方法
优化是为了
- 确定瓶颈，
- 提升瓶颈直至不再如此，并且
- 重复新的瓶颈。
这种方法被正式化，例如
[Eliyahu Goldratt 的《约束理论》](https://en.wikipedia.org/wiki/Theory_of_constraints)
这有帮助
[向全球制造商传播丰田生产方式](https://www.leanproduction.com/theory-of-constraints/)，
[然后是软件工程和运营](https://youtu.be/1jU7iUr-0xE)。
在[Jane Street 的演讲](https://youtu.be/139UPjoq7Kw?t=1229) 中，Horace He
分解[内核](../device-software/kernel.md)所做的工作
在 GPUs 上运行的程序分为三类：
- 计算（运行浮点运算
  [CUDA Cores](../device-hardware/cuda-core.md) 或
  [Tensor Cores](../device-hardware/tensor-core.md))
- 内存（在系统中移动数据
  [内存层次结构](../device-software/memory-hierarchy.md))
- 开销（其他一切）
因此对于 GPU [内核](../device-software/kernel.md)，性能
瓶颈分为三大类：
- [compute-bound](compute-bound.md)
  [kernels](../device-software/kernel.md)，瓶颈
  计算的[算术带宽](arithmetic-bandwidth.md)
  单位，如大矩阵-矩阵乘法，
- [memory-bound](memory-bound.md)
  [内核](../device-software/kernel.md)，瓶颈
  [内存子系统的带宽](memory-bandwidth.md)，例如
  大向量-向量乘法，以及
- [架空](overhead.md)
  [内核](../device-software/kernel.md) 因延迟而成为瓶颈，例如
  小数组操作。
[Roofline模型](roofline-model.md)分析帮助快速
确定程序的性能是否存在瓶颈
计算/[算术带宽](arithmetic-bandwidth.md) 或
[内存带宽](memory-bandwidth.md)。
<small>当然，任何资源都可能成为瓶颈。例如，电源
入口和热量出口可能并且确实会造成瓶颈，使其低于理论值一些GPUs
最大性能。参见
[本文来自 NVIDIA](https://developer.nvidia.com/blog/nvidia-sets-new-generative-ai-performance-and-scale-records-in-mlperf-training-v4-0/)
解释了通过重新定向电源可实现 4% 的端到端性能提升
L2 缓存到
[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md)
或
[这篇文章来自Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)
表明矩阵乘法性能根据输入而变化
通过晶体管开关所需的电量来传输数据。但计算并
内存是最重要的资源，也是最常见的瓶颈。</small>