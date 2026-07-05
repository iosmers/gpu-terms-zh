---
title: "什么是 Little 法则？"
---


Little's Law 确定完全实现所需的并发量
[隐藏延迟](latency-hiding.md) 与吞吐量。
```
concurrency (ops) = latency (s) * throughput (ops/s)
```

Little's Law 被描述为“最重要的基本定律”
分析于
[Lazowska 等人的经典定量系统教科书](https://homes.cs.washington.edu/~lazowska/qsp/Images/Chap_03.pdf)。
Little's Law 确定 GPUs 必须“飞行中”的指令数量
[隐藏延迟](latency-hiding.md) 通过
[warp](../device-software/warp.md) 切换
[warp 调度程序](../device-hardware/warp-scheduler.md)（又名
细粒度的线程级并行性，例如
[同时多线程](https://en.wikipedia.org/wiki/Simultaneous_multithreading)
在CPUs）。
如果GPU的峰值吞吐量为每周期 1 条指令和一次内存访问
延迟为 400 个周期，则需要 400 个并发内存操作
程序中的所有[活动warps](warp-execution-state.md)。如果
吞吐量上升到每个周期 10 条指令，那么程序需要 4000
适当地利用并发内存操作的增加。对于
更详细的内容，请参阅文章
[延迟隐藏](latency-hiding.md)。
对于 Little's Law 的重要应用，请考虑以下内容
观察，来自第 4.3 节
[瓦西里·沃尔科夫的博士论文](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-143.pdf)
[延迟隐藏](latency-hiding.md)：warps的数量
隐藏纯内存访问延迟所需的时间并不比这高很多
需要隐藏纯算术延迟（在他的实验中为 30 比 24）。
直观上，内存访问的延迟越长，似乎需要更多的时间
并发。但并发性不仅取决于延迟，还取决于
吞吐量。又因为[内存带宽](memory-bandwidth.md)
远低于
[算术带宽](arithmetic-bandwidth.md)，所需
事实证明，并发性大致相同——这是一种有用的平衡形式
以[延迟隐藏](latency-hiding.md)为导向的系统
混合算术和内存操作。