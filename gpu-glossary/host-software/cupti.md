---
title: "什么是 NVIDIA CUDA Profiling Tools Interface（CUPTI）？"
abbreviation: CUPTI
---


NVIDIA CUDA Profiling Tools Interface (CUPTI) 提供了一组 API
分析 [CUDA C++](cuda-c.md) 的执行，
[PTX](../device-software/parallel-thread-execution.md)，以及
[SASS](../device-software/streaming-assembler.md) GPUs 上的代码。
至关重要的是，它同步 CPU 主机和 GPU 设备之间的时间戳。
CUPTI 的接口被，例如，
[NSight 系统分析器](nsight-systems.md) 和
[PyTorch 分析器](https://modal.com/docs/examples/torch_profiling)。
您可以在[此处](https://docs.nvidia.com/cupti/)找到其文档。
有关对 Modal 上运行的 GPU 应用程序使用分析工具的详细信息，请参阅
[此示例来自我们的文档](https://modal.com/docs/examples/torch_profiling)。