---
title: "什么是 cuDNN？"
---


NVIDIA 的 cuDNN（CUDA 深度神经网络）是一个原语库
构建GPU加速深度神经网络。
cuDNN提供高度优化的[内核](../device-software/kernel.md)
用于神经网络中频繁出现的操作。这些包括卷积、
自注意力（包括缩放点积注意力，又名“Flash Attention”），
矩阵乘法、各种归一化、池化等。
cuDNN是应用层的关键库
[CUDA软件平台](cuda-software-platform.md),
与其兄弟库 [cuBLAS](cublas.md) 一起。
像 PyTorch 这样的深度学习框架通常利用
[cuBLAS](cublas.md) 用于通用线性代数，
例如构成密集（全连接）核心的矩阵乘法
层。他们依赖 cuDNN 来实现更专业的原语，例如卷积
层、标准化例程和注意力机制。
在现代cuDNN代码中，计算被表达为操作图，它可以
使用开源构建
[Python 和 C++ 前端 API](https://docs.nvidia.com/deeplearning/cudnn/frontend/latest/developer/overview.html)
通过声明式
[图形API](https://docs.nvidia.com/deeplearning/cudnn/frontend/v1.14.0/developer/graph-api.html)
（不要与[CUDA图](cuda-graph.md)混淆）。
该 API 允许开发人员将一系列操作定义为图形，
然后cuDNN可以分析以执行优化，最重要的是
操作融合。在融合操作中，一系列操作如
卷积 + 偏置 + ReLU 合并（“融合”）为单个操作，作为
单个[内核](../device-software/kernel.md)。运营融合有帮助
减少对[内存带宽](../perf/memory-bandwidth.md)的需求
将程序中间体保留在
[共享内存](../device-software/shared-memory.md)
操作顺序。
前端与较低级别的闭源交互
[C后端](https://docs.nvidia.com/deeplearning/cudnn/backend/latest/api/overview.html),
它公开了用于遗留用例或直接 C FFI 的 API。
对于任何给定的操作，cuDNN维护多个底层实现并且
使用（未知）内部启发法来选择性能最高的一个
目标
[Streaming Multiprocessor(SM)架构](../device-hardware/streaming-multiprocessor-architecture.md),
数据类型和输入大小。
cuDNN 最初的成名之处在于加速了卷积神经网络
Ampere
[SM架构](../device-hardware/streaming-multiprocessor-architecture.md)
GPUs。对于Hopper，特别是Blackwell上的 Transformer 神经网络
[SM架构](../device-hardware/streaming-multiprocessor-architecture.md),
NVIDIA 倾向于更加强调
[CUTLASS](cutlass.md) 库。
有关 cuDNN 的更多信息，请参阅
[官方cuDNN文档](https://docs.nvidia.com/deeplearning/cudnn/)，以及
[开源前端 API](https://github.com/NVIDIA/cudnn-frontend)。