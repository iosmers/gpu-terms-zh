---
title: "什么是 NVIDIA Nsight Systems？"
---


NVIDIA Nsight Systems是一款性能调试工具
[CUDA C++](cuda-c.md) 程序。它结合了分析、
GUI 中的跟踪和专家系统分析。
没有人醒来后会说“今天我想编写一个在难以运行的程序上运行的程序”。
使用专有软件堆栈使用昂贵的硬件”。相反，
当普通计算硬件性能不够好时，选择GPUs
解决一个计算问题。所以
[几乎所有GPU程序都是性能敏感的](../perf.md)，并且
Nsight Systems或其他构建的工具支持的性能调试工作流程
在上面
[CUDA 分析工具接口](cupti.md) 是
关键任务。
你可以找到它的文档
[这里](https://docs.nvidia.com/nsight-systems/index.html)，但是
[看着有人使用该工具](https://www.youtube.com/watch?v=dUDGO66IadU) 是
通常更有帮助。有关如何在 Modal 上分析 GPU 应用程序的详细信息，
请参阅[我们的文档](https://modal.com/docs/examples/torch_profiling)。