---
title: "什么是延迟隐藏？"
---


延迟隐藏是一种通过以下方式掩盖长延迟操作的策略：
[同时运行其中许多](littles-law.md)。
高性能GPU程序通过交错执行多个程序来隐藏延迟
[线程](../device-software/thread.md)。这允许程序
尽管指令延迟较长，但仍保持高吞吐量。当一
[warp 停顿](warp-execution-state.md) 内存速度较慢
操作后，GPU立即切换到执行另一个指令
[符合资格warp](warp-execution-state.md)。
这使得所有执行单元同时忙碌。虽然一
[warp](../device-software/warp.md) 使用
[Tensor Cores](../device-hardware/tensor-core.md) 为矩阵
乘法，另一个可能执行算术
[CUDA Cores](../device-hardware/cuda-core.md)（比如说，
[量化或反量化矩阵被乘数](https://arxiv.org/abs/2408.11743))，
第三个可能是通过获取数据
[加载/存储单位](../device-hardware/load-store-unit.md)。
具体来说，考虑以下简单的指令序列
[Streaming Assembler](../device-software/streaming-assembler.md)。
```nasm
LDG.E.SYS R1, [R0]        // memory load, 400 cycles
IMUL R2, R1, 0xBEEF       // integer multiply, 6 cycles
IADD R4, R2, 0xAFFE       // integer add, 4 cycles
IMUL R6, R4, 0x1337       // integer multiply, 6 cycles
```

按顺序执行，这将需要 416 个周期才能完成。我们可以隐藏这个
并发操作带来的延迟。如果我们假设我们可以发出一条指令
每个周期，然后，通过 [Little's Law](littles-law.md)，如果我们运行
416个并发[线程](../device-software/thread.md)，我们仍然可以
每个周期完成一次序列（平均），隐藏内存延迟
来自`R6`中数据的消费者。
请注意，[线程](../device-software/thread.md) 不是单位
发出指令，[warps](../device-software/warp.md)是。每个
[warp](../device-software/warp.md) 包含 32
[线程](../device-software/thread.md)，所以我们的片段需要
416 ÷ 32 = 13 [warps](../device-software/warp.md)。成功时
隐藏延迟，GPU的调度系统维护了这么多
[warps](../device-software/warp.md) 飞行中，在它们之间切换
每当一个停止时，确保执行单元在等待时永远不会空闲
操作完成缓慢。
深入了解延迟隐藏
预[Tensor Core](../device-hardware/tensor-core.md) GPUs，参见
[瓦西里·沃尔科夫的博士论文](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-143.pdf)。