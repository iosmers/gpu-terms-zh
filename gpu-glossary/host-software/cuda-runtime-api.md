---
title: "什么是 CUDA Runtime API？"
---


CUDA Runtime API 包裹着
[CUDA Driver API](cuda-driver-api.md) 并提供
具有相同功能的更高级别的 API。
![CUDA Toolkit。 CUDA Runtime API 包装了 CUDA Driver API，使其更适合应用程序编程。改编自*专业CUDA C 编程指南*。](../assets/images/light-cuda-toolkit.svg)
它通常优于
[驱动程序API](cuda-driver-api.md)为了更好的人体工程学，
但围绕内核启动和上下文的控制有一些小警告
管理。参见
[本节](https://docs.nvidia.com/cuda/cuda-runtime-api/driver-vs-runtime-api.html#driver-vs-runtime-api)
CUDA Runtime API 文档了解更多信息。
虽然运行时 API 可能是静态链接的，但每个
[NVIDIA CUDA Toolkit EULA 附件 A](https://docs.nvidia.com/cuda/eula/index.html#attachment-a)，
事实并非如此。动态链接的共享目标文件通常是
在 Linux 系统上命名为 [libcudart.so](libcudart.md)。
CUDA Runtime API 是闭源的。你可以找到它的文档
[这里](https://docs.nvidia.com/cuda/cuda-runtime-api/index.html)。