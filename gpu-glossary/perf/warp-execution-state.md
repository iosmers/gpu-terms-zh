---
title: "什么是 warp 执行状态？"
---


[warps](../device-software/warp.md) 运行的状态
[kernel](../device-software/kernel.md) 用一些描述
非排他性形容词：活跃的、停滞的、合格的和选择的。
![Warp 执行状态用颜色表示。该图的灵感来自于 GTC 2025 上的 [*CUDA 最大化计算和指令吞吐量的技术*](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72685/) 演讲。](../assets/images/light-cycles.svg)
[warp](../device-software/warp.md) 被认为是_active_
其[线程](../device-software/thread.md)开始执行的时间
当所有[线程](../device-software/thread.md)在
[warp](../device-software/warp.md) 已退出
[内核](../device-software/kernel.md)。活跃
[warps](../device-software/warp.md) 形成池，其中
[warp调度程序](../device-hardware/warp-scheduler.md)选择
每个周期的指导问题候选者（即被放入其中一个问题中）
插槽）。
每个活动的最大数量[warps](../device-software/warp.md)
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)
变化因
[建筑](../device-hardware/streaming-multiprocessor-architecture.md)
并列于
[NVIDIA 的文档](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html?highlight=compute%2520capability#compute-capabilities)
对于[Compute Capability](../device-software/compute-capability.md)。对于
例如，在 H100 SXM GPU 上
[Compute Capability](../device-software/compute-capability.md) 9.0,
每个最多可有 64 个活动 [warps](../device-software/warp.md)
[SM](../device-hardware/streaming-multiprocessor.md)（2048 个线程）。
请注意，活跃的 [warps](../device-software/warp.md) 不一定
执行指令。有活跃的
[warps](../device-software/warp.md) 在除了一个时隙+周期之外的所有
上图——高[占用率](occupancy.md)。
_合格_ [warp](../device-software/warp.md) 是活跃的
[warp](../device-software/warp.md) 已准备好发布下一个
指示。要使 [warp](../device-software/warp.md) 符合资格，
以下必须正确：
- 已获取下一条指令，
- 所需的执行单元可用，
- 所有指令依赖性均已解决，并且
- 没有同步障碍阻止执行。
符合条件的[warps](../device-software/warp.md)代表立即
候选人由
[warp调度程序](../device-hardware/warp-scheduler.md)。符合资格
[warps](../device-software/warp.md) 出现在除循环 n + 2 之外的所有循环中
在上图中。没有资格
[warps](../device-software/warp.md) 在许多周期上可能对
性能，特别是如果您主要使用较低延迟的算法
单位如 [CUDA Cores](../device-hardware/cuda-core.md)。
_stalled_ [warp](../device-software/warp.md) 是一个活跃的
[warp](../device-software/warp.md) 无法发出下一个
由于未解决的依赖关系或资源冲突而导致的指令。
[Warps](../device-software/warp.md)因各种原因停滞
包括：
- 执行依赖性，即它们必须等待先前的结果
  算术指令，
- 内存依赖性，即它们必须等待先前内存的结果
  运营，
- 管道冲突，即当前执行资源被占用。
当warps在不离开的可变延迟指令上停滞时
[SM](../device-hardware/streaming-multiprocessor.md)，据说
被搁置在“短记分牌”上。当warps因可变延迟而停滞时
据说这样做的指令被搁置在“长记分牌”上。
这两种类型的摊位都被称为
[记分牌停止](scoreboard-stall.md)。
停顿 [warps](../device-software/warp.md) 出现在多个插槽中
上图中的每个周期。停滞
[warps](../device-software/warp.md) 本质上并不坏——一个大
同时停止的集合 [warps](../device-software/warp.md)
可能需要[隐藏延迟](latency-hiding.md)
长时间运行的指令，例如内存加载或
[Tensor Core](../device-hardware/tensor-core.md) 指令如
`HMMA`，[可以运行几十个周期](https://arxiv.org/abs/2206.02874)。
_selected_ [warp](../device-software/warp.md) 是符合条件的
[warp](../device-software/warp.md) 由
[warp调度程序](../device-hardware/warp-scheduler.md)接收
当前周期内的指令。每个周期，
[warp调度程序](../device-hardware/warp-scheduler.md)看看他们的
符合条件的 [warps](../device-software/warp.md) 池，如果符合条件，请选择一个
有的话，并向其发出指令。有一个选定的
[warp](../device-software/warp.md) 每个周期均符合资格
[warp](../device-software/warp.md)。的分数
[活动周期](active-cycle.md)
选择 [warp](../device-software/warp.md) 并发出指令
发行的就是[发射效率](issue-efficiency.md)。