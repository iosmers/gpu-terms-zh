---
title: "什么是 Tensor Memory？"
---


Tensor Memory是一个专门的存储器
[Streaming Multiprocessor (SM)](streaming-multiprocessor.md)
某些GPUs，例如 [B200](https://modal.com/blog/introducing-b200-h200)，
用于存储输入和输出
[Tensor Cores](tensor-core.md)。
Tensor Memory 访问受到严格限制。数据必须通过以下方式集体移动
四个 [warps](../device-software/warp.md) 在一个
[warpgroup](../device-software/warpgroup.md)，它们可以移动内存
仅在 Tensor Memory 和 之间的特定模式中
[寄存器](../device-software/registers.md)，写入
[共享内存](../device-software/shared-memory.md) 到 Tensor Memory,
或发出矩阵乘法累加 (MMA) 指令
使用 Tensor Memory 的 [Tensor Cores](tensor-core.md)
对于特定的操作数。就这么多了
[“计算统一”设备架构](cuda-device-architecture.md)！
具体来说，对于`tcgen05.mma`
[并行线程执行](../device-software/parallel-thread-execution.md)
使用“累加器”Tensor Memory进行指令计算`D += A @ B`
矩阵 `D` _必须_ 位于 Tensor Memory，左侧矩阵 `A` _可能_ 位于
Tensor Memory 或 [共享内存](../device-software/shared-memory.md),
并且右侧矩阵 B _必须_ 位于
[共享内存](../device-software/shared-memory.md)，而不是Tensor Memory。
这很复杂，但不是任意的——累加器的访问更频繁
在 matmuls 过程中，瓷砖比瓷砖更有用，因此它们从专门的
硬件，例如从更短，更简单的接线之间
[Tensor Cores](tensor-core.md) 和Tensor Memory。
请注意，没有一个矩阵位于
[寄存器](../device-software/registers.md)。
注意：Tensor Memory 与
[Tensor Memory Accelerator](tensor-memory-accelerator.md),
相反，它会加载到
[L1数据缓存](l1-data-cache.md)。粗略地说，
数据从该缓存移动到 Tensor Memory 仅作为以下结果：
[Tensor Core](tensor-core.md)运算则为
明确移出进行后处理，例如矩阵后的非线性
神经网络中的乘法。
有关张量内存及其在矩阵乘法中使用的模式的详细信息，
看到
[_用 CUTLASS_ 编程 Blackwell Tensor Cores GTC 2025 的演讲](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72720/)。