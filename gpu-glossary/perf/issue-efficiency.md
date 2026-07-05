---
title: "什么是发射效率？"
---


问题效率衡量问题的有效性
[warp调度程序](../device-hardware/warp-scheduler.md)继续执行
管道忙于发出指令
[符合资格warps](warp-execution-state.md)。
![在此图中的四个时钟周期中，指令在三个上发出，发出效率为 75%。该图的灵感来自于 GTC 2025 上的 [*CUDA 最大化计算和指令吞吐量的技术*](https://www.nvidia.com/en-us/on-demand/session/gtc25-s72685/) 演讲。](../assets/images/light-cycles.svg)
发射效率 100% 意味着每
[调度者](../device-hardware/warp-scheduler.md)发出指令
在每个周期，表明至少一个
每个周期[符合资格 warp](warp-execution-state.md)。价值观
低于 100% 表明，在某些周期中，所有
[活跃warps](warp-execution-state.md)是
[停滞](warp-execution-state.md) - 等待数据、资源、
或依赖项 - 所以
[调度程序](../device-hardware/warp-scheduler.md) 闲置且总体
指令吞吐量下降。