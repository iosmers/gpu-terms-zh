---
title: "什么是 GPU Core？"
---


核心是构成计算机的主要计算单元
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)。
![H100GPU的Streaming Multiprocessors的内部架构。 CUDA 和 Tensor Cores 显示为绿色。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
GPU 核心类型的示例包括
[CUDA Cores](cuda-core.md) 和
[Tensor Cores](tensor-core.md)。
尽管 GPU 核心与 CPU 核心相当，因为它们是
影响实际计算，这种类比可能会产生很大的误导。相反，它
采取以下观点也许更有帮助
[《计算机体系结构：量化研究方法》](https://archive.org/details/computerarchitectureaquantitativeapproach6thedition)
并将它们视为数据进出的“管道”
返回转换后的数据。这些管道依次与特定的
[说明](../device-software/streaming-assembler.md) 来自
硬件的角度和吞吐量的不同基本可供性
来自程序员的（例如浮点矩阵乘法算术
吞吐量情况下
[Tensor Cores](tensor-core.md))。
[SMs](streaming-multiprocessor.md) 更接近
相当于 CPU 核心，因为它们具有
[寄存器内存](register-file.md)来存储
信息、转换信息的核心以及
[指令调度器](warp-scheduler.md)指定
和命令转换。