---
title: "什么是 CUDA 软件平台？"
---


CUDA软件平台是用于开发CUDA的软件集合
程序。
CUDA 代表_Compute Unified Device Architecture_。根据上下文，
“CUDA”可以指代多个不同的事物：
[高层设备架构](../device-hardware/cuda-device-architecture.md),
一个
[采用该设计的架构的并行编程模型](../device-software/cuda-programming-model.md)，
或扩展高级语言（如 C）的软件平台以添加该功能
编程模型。
CUDA 的愿景阐述于
[Lindholm 等人，2008](https://www.cs.cmu.edu/afs/cs/academic/class/15869-f11/www/readings/lindholm08_tesla.pdf)
白皮书。我们强烈推荐这篇论文，它是
NVIDIA 中的许多主张、图表，甚至特定的措辞
文档。
在这里，我们重点关注CUDA_软件平台_。虽然CUDA软件平台
对于其他语言也存在，例如 FORTRAN、Python 和
[BASIC](cutile-basic.md)，我们将重点关注占主导地位的
[CUDA C++](cuda-c.md)版本。
该平台可以大致分为用于_构建_的组件
应用程序，例如
[NVIDIA CUDA Compiler Driver](nvcc.md) 工具链，以及
在_in_或_from_应用程序中使用的组件，例如
[CUDA Driver API](cuda-driver-api.md) 和
[CUDA Runtime API](cuda-runtime-api.md)，如图所示
下面。
![CUDA Toolkit。改编自*专业CUDA C 编程指南*。](../assets/images/light-cuda-toolkit.svg)
构建在这些 API 之上的是高性能库
[kernels](../device-software/kernel.md) 用于一般和特定
域，例如线性代数的 [cuBLAS](cublas.md)
和 [cuDNN](cudnn.md) 用于深度神经网络和
自己编写此类内核的工具，例如
[CUTLASS](cutlass.md) 和
[CuTe DSL](cute-dsl.md)。