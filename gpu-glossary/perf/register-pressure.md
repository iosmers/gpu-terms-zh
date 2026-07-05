---
title: "什么是寄存器压力？"
---


套准压力是一个色彩丰富的术语，当
[寄存器文件](../device-hardware/register-file.md) 是一个
[瓶颈](performance-bottleneck.md)。
[寄存器](../device-software/registers.md) 在
[并行线程执行(PTX)](../device-software/parallel-thread-execution.md)
语言是虚拟的、不受限制的，但
[寄存器文件](../device-hardware/register-file.md)
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)
是有形的，因此受到限制。
中的空间量
[寄存器文件](../device-hardware/register-file.md)被a消耗
[线程](../device-software/thread.md) 由
[流式汇编器 (SASS)](../device-software/streaming-assembler.md)
[内核](../device-software/kernel.md)的代码，并且因为所有
[线程](../device-software/thread.md) 在
[线程块](../device-software/thread-block.md) 被调度到
相同的[SM](../device-hardware/streaming-multiprocessor.md)，总计
[线程块](../device-software/thread-block.md)所需的空间
也由[内核](../device-software/kernel.md)启动决定
配置。由于每个分配的空间
[线程块](../device-software/thread-block.md)增加，减少
[线程块](../device-software/thread-block.md)可以调度
到相同的[SM](../device-hardware/streaming-multiprocessor.md)，
减少[占用](occupancy.md)并使其变得更加困难
[隐藏延迟](latency-hiding.md)。
参见
[SemiAnalysis 的这篇优秀文章](https://semianalysis.com/2025/06/23/nvidia-tensor-core-evolution-from-volta-to-blackwell/)
说明套准压力和关键特征之间的关系
最近添加的
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md),
就像异步副本（在Ampere中添加）一样，
[Tensor Memory Accelerator](../device-hardware/tensor-memory-accelerator.md)
（TMA，添加到Hopper），以及
[Tensor Memory](../device-hardware/tensor-memory.md)（添加于
Blackwell）。
套准压力也发生在CPUs，类似的套准压力
[瓶颈](performance-bottleneck.md)将程度限制为
哪些循环可以
[在自动矢量化期间进行剥离开采](https://hogback.atmos.colostate.edu/rr/old/tidbits/intel/macintel/doc_files/source/extfile/optaps_for/common/optaps_vec_mine.htm)。