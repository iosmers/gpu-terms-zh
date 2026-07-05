---
title: "什么是 CUDA 设备架构？"
---


CUDA 代表_Compute Unified Device Architecture_。根据上下文，
“CUDA”可以指多个不同的事物：高级设备架构、
一个
[并行编程模型](../device-software/cuda-programming-model.md)
对于具有该设计的架构，或者
[软件平台](../host-software/cuda-software-platform.md)
扩展了 C 等高级语言以添加该编程模型。
CUDA 的愿景阐述于
[Lindholm 等人，2008](https://www.cs.cmu.edu/afs/cs/academic/class/15869-f11/www/readings/lindholm08_tesla.pdf)
白皮书。我们强烈推荐这篇论文，它是
NVIDIA 中的许多主张、图表，甚至特定的措辞
文档。
在这里，我们重点关注CUDA的_设备架构_部分。的核心特征是
“Compute Unified Device Architecture”相对于前面的GPU来说很简单
架构。
在 GeForce 8800 及其衍生的 Tesla 数据中心 GPUs 之前，NVIDIA GPUs
采用复杂的管线着色器架构设计，可映射软件
着色器阶段到异构的、专用的硬件单元上。这种架构
对于软件和硬件方面来说都是一个挑战：它需要软件
工程师将程序映射到固定的管道上，并迫使硬件工程师
猜测管道步骤之间的负载比。
![固定管道设备架构图 (G71)。请注意，存在一组单独的处理器来处理片段和顶点着色。改编自[Fabien Sanglard的博客](https://fabiensanglard.net/cuda/).](../assets/images/light-fixed-pipeline-g71.svg)
统一架构的GPU设备要简单得多：硬件单元是
完全统一，每个都能够进行广泛的计算。这些单位是
被称为
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)
它们的主要子组件是
[CUDA Cores](cuda-core.md) 和（最近的GPUs）
[Tensor Cores](tensor-core.md)。
![Compute Unified Device Architecture图 (G80)。请注意，没有不同的处理器类型 - 所有有意义的计算都发生在图中心相同的 [Streaming Multiprocessors](streaming-multiprocessor.md) 中，并提供顶点、几何和像素线程的指令。修改自[Peter Glazkowsky 2009年Fermi架构白皮书](https://www.nvidia.com/content/pdf/fermi_white_papers/p.glaskowsky_nvidia%27s_fermi-the_first_complete_gpu_architecture.pdf).](../assets/images/light-cuda-g80.svg)
轻松了解 CUDA 硬件的历史和设计
架构，请参阅 Fabien 的[这篇博文](https://fabiensanglard.net/cuda/)
桑格拉德。该博客文章引用了其（高质量）来源，例如 NVIDIA 的
[Fermi计算架构白皮书](https://www.nvidia.com/content/pdf/fermi_white_papers/nvidia_fermi_compute_architecture_whitepaper.pdf)。
白皮书由
[林德霍尔姆等人。 2008年](https://www.cs.cmu.edu/afs/cs/academic/class/15869-f11/www/readings/lindholm08_tesla.pdf)
介绍Tesla架构既写得好又透彻。的
[NVIDIA Tesla P100 白皮书](https://images.nvidia.com/content/pdf/tesla/whitepaper/pascal-architecture-whitepaper.pdf)
学术性较少，但记录了许多功能的介绍
对于当今的大规模神经网络工作负载至关重要，例如 NVLink 和
[封装高带宽内存](gpu-ram.md)。