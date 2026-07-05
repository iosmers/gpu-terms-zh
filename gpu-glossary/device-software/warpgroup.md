---
title: "什么是 warpgroup？"
---


warpgroup 是一组四个连续的
[warps](warp.md)使得第一个的warp-rank
warp是4的倍数。
第 128 章
[线程](thread.md) -- 4 个 warps 每 warpgroup × 32
每个warp的线程。以更大的粒度进行操作无需
显式的warp间同步并允许在更大的
每条指令的问题大小，尤其是较大的矩阵乘法。较大
矩阵乘法更容易使大量的
[算术带宽](../perf/arithmetic-bandwidth.md)
近期数据中心的[Tensor Cores](../device-hardware/tensor-core.md)
GPUs。
Warpgroups在NVIDIA 的Hopper中引入
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md),
它们用于支持 warpgroup 级矩阵乘法，例如
`wgmma.mma_async`。参见
[科尔法克斯的这篇博文](https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/)
进行深入研究。 Warpgroups在管道组织方面表现突出
高性能Hopper和Blackwell组件
[内核](kernel.md)，比如
[闪光注意4](https://modal.com/blog/reverse-engineer-flash-attention-4)。
在
[Parallel Thread Execution (PTX)](parallel-thread-execution.md)
IR，warp 的warp 秩为：
```cpp
int linearIdx = (%tid.x + %tid.y * %ntid.x  + %tid.z * %ntid.x * %ntid.y);
int warpRank = linearIdx / 32;
```

其中`tid`是线程索引，通过特殊的PTX访问
[寄存器](registers.md)。
因此，8-warp 调度的有效 warpgroups 为：
- **Warpgroup 0**：warp-排名 0、1、2 和 3
- **Warpgroup 1**：warp-排名 4、5、6 和 7。
据我们所知，warp-rank对齐限制的目的不是
记录在案。但是
[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md)
对于最近的数据中心GPUs似乎包含四个（未命名）子单元，每个子单元都有
他们自己的[Warp Scheduler](../device-hardware/warp-scheduler.md)和
Tensor Core。