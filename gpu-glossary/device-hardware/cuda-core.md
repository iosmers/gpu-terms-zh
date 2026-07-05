---
title: "什么是 CUDA Core？"
---


CUDA Cores 是执行的 GPU [核心](core.md)
标量算术指令。
![H100SM的内部架构。 CUDA Cores 和 Tensor Cores 以绿色表示。注意Tensor Cores的尺寸较大，数量较少。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
他们将与
[Tensor Cores](tensor-core.md)，执行矩阵
操作。
与CPU内核不同，发给CUDA Cores的指令通常不
独立安排。相反，核心组的发布是相同的
指令同时由
[Warp Scheduler](warp-scheduler.md) 但应用它
指令到不同的[寄存器](../device-software/registers.md)。
通常，这些组的大小为 32，即
[warp](../device-software/warp.md)，但对于当代GPUs群体可以
仅包含一个线程，但会降低性能。
术语“CUDA Core”有点滑：在不同的情况下
[Streaming Multiprocessor 架构](streaming-multiprocessor-architecture.md)
CUDA Cores 可以由不同的单元组成——32位的不同混合
整数以及 32 位和 64 位浮点单元。他们也许是最好的
与早期的GPUs形成鲜明对比，后者包含了更多内容
映射到着色器管道的专用计算单元（请参阅
[CUDA设备架构](cuda-device-architecture.md))。
因此，例如，
[H100白皮书](https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c)
表示 H100 GPU 的
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)
每个有128个“FP32CUDA Cores”，准确统计32位的个数
浮点单位，但是 32 位整数或 64 位整数的两倍
浮点单位（如上图所示）。用于估计
性能，最好直接查看硬件单元的数量
给定的操作。