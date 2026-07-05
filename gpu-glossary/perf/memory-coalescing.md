---
title: "什么是内存合并访问？"
---


内存合并访问是一种提高内存利用率的硬件技术
[内存带宽](memory-bandwidth.md) 通过服务多个
_逻辑_内存读取单个_物理_内存访问。
内存合并访问发生在访问期间
[全局内存](../device-software/global-memory.md)。为了高效
访问[共享内存](../device-software/shared-memory.md)，参见
关于[银行冲突](bank-conflict.md)的文章。
在[CUDA](../device-hardware/cuda-device-architecture.md)GPUs中，
[全局内存](../device-software/global-memory.md) 由
[GPU RAM](../device-hardware/gpu-ram.md)，使用动态随机构建
存取存储器 (DRAM) 技术，例如 GDDR 或 HBM。这些技术具有高
[内存带宽](memory-bandwidth.md)但访问延迟长
（甚至与 CPU RAM、DDR5 中使用的同类技术相比）。 DRAM接入
延迟受到小电容器充电速度的限制
他们的接入线路，从根本上受到热量、功率和尺寸的限制
限制。由于这种高延迟，如果所有逻辑内存访问都是
作为单独的物理访问，GPU
[内存带宽](memory-bandwidth.md)不会被充分利用
被利用。
内存合并访问利用DRAM技术的内部原理来实现
某些访问模式的全部带宽利用率。每次DRAM地址
被访问时，多个连续的地址被并行地一起取出
一个时钟。有关更多详细信息，请参阅第 6.1 节
[大规模并行处理器编程第4版](https://www.amazon.com/dp/0323912311);
有关全面的详细信息，请参阅 Ulrich Drepper 的优秀文章
[_每个程序员应该了解的内存知识_](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)。
这些连续内存位置的访问和传输称为
_DRAM 突发_。如果多个并发逻辑访问由单个服务提供
物理突发，访问被称为“合并”。请注意，物理
访问是内存事务的一部分，您可能会在其他地方看到术语
内存合并访问的描述。
在 CPUs 上，突发到缓存线的类似映射改善了访问
效率。正如GPU编程中常见的那样，自动缓存行为是什么
CPUs 在这里由程序员管理。
这并不难，因为 DRAM 爆发与
单指令、多线程（SIMT）执行模型
[CUDAPTX](../device-software/parallel-thread-execution.md)。也就是说，在
正常执行a中的所有[线程](../device-software/thread.md)
[warp](../device-software/warp.md) 在以下位置执行相同的指令
同一时间。这使得很容易
[CUDA](../device-software/cuda-programming-model.md)程序员写的
具有合并访问且易于内存管理硬件执行的程序
检测可以合并的访问。通常，单个突发可以服务 128
字节 – 并非巧合，足够 32 个字节中的每一个字节使用
[线程](../device-software/thread.md) 在
[warp](../device-software/warp.md) 加载一个 32 位浮点数。
为了演示内存合并访问对性能的影响，让我们考虑一下
跟随 [kernel](../device-software/kernel.md)，读取值
来自具有变量 `stride` 的数组，或访问元素之间的间距。
随着步幅的增加，为读取提供服务所需的DRAM突发数量
每个[warp](../device-software/warp.md)发行的都会增加，导致
每个逻辑访问有更多的物理访问，从而减少内存
吞吐量。
```cpp
__global__ void strided_read_kernel(const float* __restrict__ in,
                                    float* __restrict__ out,
                                    size_t N, int stride)
{
    const size_t t  = blockIdx.x * blockDim.x + threadIdx.x;
    const size_t T  = gridDim.x * (size_t)blockDim.x;

    float acc = 0.f;

    for (size_t j = (size_t)t * (size_t)stride; j < N; j += (size_t)T * (size_t)stride) {
        // across a warp, addresses differ by (stride * sizeof(float))
        float v = in[j]; // perfectly coalesced for stride == 1
        acc = acc * 1.000000119f + v;  // force compiler to keep the load
    }

    // do one write per thread (negligible vs reads)
    if (t < N) out[t] = acc;
}
```

当我们通过 Godbolt 上的微基准运行这个内核时（您可以
重现[此处](https://godbolt.org/z/KbWhEWjcb))，我们观察到预期的结果
步幅与吞吐量的关系：
```
# Device: Tesla T4 (SM 75)
# N = 67108864 floats (256.0 MB), iters = 10
stride        GB/s
    1       206.0
    2       130.5
    4        68.8
    8        33.8
   16        16.8
   32        15.2
   64        13.6
  128        11.2
```

也就是说，增加 2 的步幅会使吞吐量减半，因为
DRAM 服务每个所需的突发
[warp's](../device-software/warp.md) 请求加倍。加倍
步幅再次变为四，吞吐量再次减少一半。图案改变一次
我们的吞吐量减少了 16 倍，步幅为 16。性能下降
与那里不同，大概是由于其他内存可见性增加
子系统组件及其因局部性降低而导致的性能下降（例如
设备上 TLB 未命中）。
有关全局内存访问的更多最佳实践，请参阅帖子
[_如何在CUDA C/C++内核中高效访问全局内存_](https://developer.nvidia.com/blog/how-access-global-memory-efficiently-cuda-c-kernels/)
在 NVIDIA 开发者博客上。