---
title: "compute-bound 是什么意思？"
---


compute-bound的[内核](../device-software/kernel.md)是
受限于[算术带宽](arithmetic-bandwidth.md)
[CUDA Cores](../device-hardware/cuda-core.md) 或
[Tensor Cores](../device-hardware/tensor-core.md)。
![在上面的[Roofline 图](roofline-model.md)中，蓝线下方的[内核](../device-software/kernel.md)是compute-bound的。图表改编自 [Williams、Waterman 和 Patterson (2008)](https://people.eecs.berkeley.edu/~kubitron/cs252/handouts/papers/RooflineVyNoYellow.pdf).](../assets/images/light-roofline-model.svg)
计算密集型内核的特点是高
[算术强度](arithmetic-intensity.md)（很多算术
加载或存储的每个内存字节的操作）。
[算术管道的利用](pipe-utilization.md) 是
compute-bound的内核的限制因素。
从技术上讲，计算有限性仅针对单个
[内核](../device-software/kernel.md)，作为
[Roofline 模型](roofline-model.md)，但有点眯眼
它可以推广到覆盖多个
[内核](../device-software/kernel.md) 构成了典型的工作负载。
大型扩散模型推理工作负载通常compute-bound。
当代大型语言模型推理工作负载通常compute-bound
在批量预填充/提示处理期间，当每个重量可以加载到
[共享内存](../device-software/shared-memory.md)一次然后使用
跨越许多代币。
让我们做一个简单的估计，灵感来自
[kipperrii](https://twitter.com/kipperrii)的
[Transformer 推理算法](https://kipp.ly/transformer-inference-arithmetic)
框架，令牌之间的最小延迟（令牌间延迟或时间
每个输出令牌）用于计算绑定的 Transformer 语言模型推理。假设
该模型有 500B 个参数，以 16 位精度存储，总共 1 TB。
该模型将执行大约一万亿浮点运算（一
每个批处理元素乘以每个参数并进行一次累加。在 GPU 上运行
每秒 1 petaFLOP
[算术带宽](arithmetic-bandwidth.md) 16位
矩阵数学，令牌之间的最小延迟，假设计算有界，
是每个批次元素一毫秒。
请注意，要使此 GPU 在批量大小为 1 时compute-bound，需要一个
[内存带宽](memory-bandwidth.md) 为 1 PB/s（因此
可以在一毫秒内加载所有 1 TB 的权重）。当代
[内存带宽](memory-bandwidth.md) 在 TB/s 范围内，
因此需要成批数百个输入才能提供足够的
[算术强度](arithmetic-intensity.md)执行到
compute-bound。
有关 LLM 推理的更多信息，请参阅我们的
[LLM工程师年鉴](https://modal.com/llm-almanac/summary)。