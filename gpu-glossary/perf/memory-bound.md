---
title: "memory-bound 是什么意思？"
---


memory-bound的[内核](../device-software/kernel.md)是
受[内存带宽](memory-bandwidth.md)的限制
GPU。
![Roofline 图，如上面的图，有助于确定程序的性能是否受到Compute Capability、内存带宽或其他因素的瓶颈。图表改编自 [Williams, Waterman, and Patterson (2008)](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf).](../assets/images/light-roofline-model.svg)
具体来说，它们受到以下限制：
[带宽](memory-bandwidth.md)之间
[GPU RAM](../device-hardware/gpu-ram.md) 和
[本地缓存](../device-hardware/l1-data-cache.md)
[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md),
因为GPU性能感兴趣的问题通常有
[工作集大小](https://en.wikipedia.org/wiki/Working_set_size) 更大
比任何更高级别的
[内存层次结构](../device-software/memory-hierarchy.md)。
memory-bound的内核具有较低的
[算术强度](arithmetic-intensity.md)（较少
每个字节移动的操作），相对于其脊点
[Roofline 模型](roofline-model.md)。
从技术上讲，memory-bound仅针对单个
[内核](../device-software/kernel.md)，作为
[Roofline 模型](roofline-model.md)，但有点眯眼
它可以推广到覆盖多个
[内核](../device-software/kernel.md) 构成了典型的工作负载。
当代大型语言模型推理工作负载通常memory-bound
在解码/输出生成阶段，必须加载一次权重
在每次前传中。每个输出令牌都会发生一次，除非是多令牌
使用预测或推测解码，这使得计算变得容易
令牌之间的最小延迟（令牌间延迟或每个输出令牌的时间）
用于memory-bound的 Transformer 大语言模型推理。
假设模型有 500B 个参数，以 16 位精度存储，总共
1 TB。如果我们在单个 GPU 上运行推理
[内存带宽](memory-bandwidth.md)为10 TB/s，我们可以加载
每 100 毫秒权重一次，这为我们的 Intertoken 设定了下限
延迟。通过将多个输入一起批处理，我们可以线性增加
每个加载的参数完成的浮点运算数（
[算术强度](arithmetic-intensity.md))，原则上
直到[compute-bound](compute-bound.md)，
不会产生任何额外的延迟，这意味着吞吐量
批量大小线性提高。
有关 LLM 推理的更多信息，请参阅我们的
[LLM工程师年鉴](https://modal.com/llm-almanac/summary)。