---
title: "什么是 Texture Processing Cluster（TPC）？"
abbreviation: TPC
---


Texture Processing Cluster (TPC) 是一对相邻的
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)。
Blackwell之前
[SM架构](streaming-multiprocessor-architecture.md),
TPC 未映射到任何级别
[CUDA 编程模型](../device-software/cuda-programming-model.md)的
[内存层次结构](../device-software/memory-hierarchy.md) 或
[线程层次结构](../device-software/thread-hierarchy.md)。
第五代[Tensor Cores](tensor-core.md)
在Blackwell
[SM架构](streaming-multiprocessor-architecture.md)
添加了“CTA 对”级别
[并行线程执行(PTX)](../device-software/parallel-thread-execution.md)
[线程层次结构](../device-software/thread-hierarchy.md)，它映射
到 TPC 上。很多`tcgen05`
[PTX](../device-software/parallel-thread-execution.md) 使用说明
包含一个 `.cta_group` 字段，可以使用单个
[SM](streaming-multiprocessor.md) (`.cta_group::1`)
或一对 [SMs](streaming-multiprocessor.md)
TPC (`::2`)，映射到 `1SM` 和 `2SM` 变体
[Streaming Assembler (SASS)](../device-software/streaming-assembler.md)
类似`MMA`的指令。