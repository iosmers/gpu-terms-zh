---
title: "什么是 CUDA Graph？"
---


CUDA Graph 是 [kernel](../device-software/kernel.md) 的图
主机可以向设备提交的启动和其他工作全部在
一次。
CUDA 图的主要用例是减少
[开销](../perf/overhead.md) 来自主机识别、配置、
并提交大量的
[内核](../device-software/kernel.md) 在短时间内。每次发射
需要微秒的量级，所以如果数百个
[kernels](../device-software/kernel.md) 需要启动
毫秒，这种开销可能非常明显。这是常见的情况
为了
[低延迟LLM推理](https://modal.com/docs/guide/high-performance-llm-inference)。
CUDA 图最常通过流捕获 API 创建
[CUDA运行时](cuda-runtime-api.md)，它允许所有
要捕获的单个CUDA流上发生的操作，然后
后来重播，比如
```cpp
// capture
cudaStreamBeginCapture(stream);
kernelGemm<<<{32, 20},64,19200,stream>>>(a, b, c);
kernelEpilogue<<<{256,2},{8,32},0,stream>>>(c, c);
cudaStreamEndCapture(stream, &graph);

// launch
cudaGraphInstantiate(&graphExec, graph, flags);
cudaGraphLaunch(graphExec, stream);
```

[CUDA 运行时](cuda-runtime-api.md) 接口
CUDA 图表由 NVIDIA 记录
[这里](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cuda-graphs.html)。
该 API 由 PyTorch 封装，例如通过 `torch.cuda.graph` 上下文管理器，
这就是通常捕获 CUDA 图以进行神经网络训练和
推论。
下面是一个示例 CUDA Graph，从 B200 GPU 执行
`torch.Linear`层：
```
┌─────────────────────────────────────────────────────────────────────────┐
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                          NODE 0: KERNEL                           │  │
│  ├───────────────────────────────────────────────────────────────────┤  │
│  │  ID:         0 (topoId: 1)                                        │  │
│  │  Kernel:     cutlass3x_sm100_simt_sgemm_f32_f32_f32_f32_f32_      │  │
│  │              64x32x16_1x1x1_3_tnn_align1_bias_f32_relu            │  │
│  │              <<<{32,20},64,19200>>>                               │  │
│  │  Node handle: 0x0000564604539520                                  │  │
│  │  Func handle: 0x0000564603AFCC00                                  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│                              │                                          │
│                              ▼                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                          NODE 1: KERNEL                           │  │
│  ├───────────────────────────────────────────────────────────────────┤  │
│  │  ID:         1 (topoId: 0)                                        │  │
│  │  Kernel:     _ZN8cublasLt8epilogue4impl12globalKernelILi8E...     │  │
│  │              <<<{256,2},{8,32},0>>>                               │  │
│  │  Node handle: 0x0000564604539C88                                  │  │
│  │  Func handle: 0x00005646044770F0                                  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

请注意，[kernels](../device-software/kernel.md) 是由
指针，例如`0x564603AFCC00`。输入和输出也定义为
指针。这些和其他对设备资源的引用会阻止序列化
CUDA 图表并使它们不可移植，完全超出
[检查点然后恢复主机和设备内存](https://modal.com/docs/guide/memory-snapshots)。