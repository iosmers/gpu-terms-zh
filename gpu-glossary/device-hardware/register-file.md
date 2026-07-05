---
title: "什么是寄存器文件？"
---


的寄存器文件
[Streaming Multiprocessor](streaming-multiprocessor.md)
是其操作之间位的主要存储
[核心](core.md)。
![H100SM的内部架构。寄存器文件用蓝色表示。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
与CPUs中的寄存器一样，这些寄存器由非常快的内存组成
能够跟上计算步伐的技术
[cores](core.md)，大约快一个数量级
比[L1数据缓存](l1-data-cache.md)。
寄存器文件被分成32位寄存器，可以动态地
在不同数据类型之间重新分配，例如 32 位整数、64 位浮点
点数和（组）16 位或更小的浮点数。这些
物理寄存器返回
[虚拟寄存器](../device-software/registers.md) 在
[并行线程执行(PTX)](../device-software/parallel-thread-execution.md)
中间表示。
物理寄存器分配给
[线程](../device-software/thread.md) 在
[Streaming Assembler (SASS)](../device-software/streaming-assembler.md)
由像`ptxas`这样的编译器管理，它通过以下方式优化寄存器文件的使用
[线程块](../device-software/thread-block.md)。如果每个
[线程块](../device-software/thread-block.md)消耗太多
寄存器文件（通俗地说，高
“[寄存器压力](../perf/register-pressure.md)”)，则
并发可调度[线程](../device-software/thread.md)将是
减少，导致[入住率](../perf/occupancy.md)低，并且可能
通过减少机会影响绩效
[延迟隐藏](../perf/latency-hiding.md)。