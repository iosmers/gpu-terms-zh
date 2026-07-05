---
title: "什么是开销？"
---


开销延迟是指没有完成任何有用工作所花费的时间。
与花费[瓶颈](performance-bottleneck.md)的时间不同
[计算](compute-bound.md) 或
[内存](memory-bound.md)，期间GPU工作为
尽可能快，开销造成的延迟表示 GPU 所在的时间
等待领取工作。
开销通常来自CPU侧瓶颈，阻止GPU
接收工作的速度足够快。例如，CUDA API 调用开销会增加
每次内核启动时间为 10 μs。此外，像 PyTorch 或
TensorFlow 花时间决定哪个
[kernel](../device-software/kernel.md) 启动，这可能需要很多时间
微秒。我们一般用这个词
[“主机开销”](https://modal.com/blog/host-overhead-inference-efficiency)
在这里，虽然它还没有完全标准化。
[CUDA图](../host-software/cuda-graph.md)，可以收集
设备端[内核](../device-software/kernel.md) 的数量
到单个主机端启动中，是解决这些开销的常见解决方案。对于
更多，请参阅
[_最大化并发性和系统利用率的 CUDA 技术_GTC 2025 上的演讲](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72686/)。
“内存开销”或“通信开销”是产生延迟的开销
将数据从 CPU 到 GPU 或从一个 GPU 到另一个GPU 来回移动。
但是，当通信带宽成为限制因素时，通常最好
将其视为[memory-bound](memory-bound.md)的一种形式
其中“内存”分布在机器上。