---
title: "什么是活跃周期？"
---


一个活动周期是一个时钟周期，其中
[Streaming Multiprocessor](../device-hardware/streaming-multiprocessor.md)
至少有一个 [活跃 warp](warp-execution-state.md)
居民。 [warp](../device-software/warp.md) 可能是
[符合条件](warp-execution-state.md) 或
[停顿](warp-execution-state.md)。
![此图中描绘的所有周期都是活动周期。该图的灵感来自于 GTC 2025 上的 [*CUDA 最大化计算和指令吞吐量的技术*](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72685/) 演讲。](../assets/images/light-cycles.svg)