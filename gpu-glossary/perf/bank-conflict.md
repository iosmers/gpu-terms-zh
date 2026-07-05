---
title: "什么是 bank conflict？"
---


当一个线程中有多个[线程](../device-software/thread.md)时
[warp](../device-software/warp.md)同时请求内存
[共享内存](../device-software/shared-memory.md)中的同一个 bank
但对于不同的地址，我们说存在银行冲突。
![当[线程](../device-software/thread.md)访问不同的[共享内存](../device-software/shared-memory.md)组时，访问是并行服务的（左）。当它们都访问同一个存储体但地址不同时，访问是序列化的（右）。](../assets/images/light-bank-conflict.svg)
当bank冲突发生时，不同的访问
[线程](../device-software/thread.md) 已序列化。这减少了
显着的内存吞吐量，即通过一个积分因子，防止
[内存带宽](memory-bandwidth.md)饱和。
与其他 SRAM 高速缓存存储器一样，
[共享内存](../device-software/shared-memory.md) 在
[Streaming Multiprocessor](../device-hardware/streaming-multiprocessor.md)
被组织成称为“银行”的组。这些银行都可以访问
同时，这增加了带宽。
在GPUs中，有32个Bank，每个Bank为4字节宽，连续的字
32 位（不是 64 位；GPUs 设计为 32 位浮点数和整数
注意）映射到连续的银行。
```
Address:  0x00  0x04  0x08  0x0C  0x10  0x14  0x18  0x1C  ...  0x7C
Bank:       0     1     2     3     4     5     6     7   ...    31

Address:  0x80  0x84  0x88  0x8C  0x90  0x94  0x98  0x9C  ...  0xFC

Bank:       0     1     2     3     4     5     6     7   ...    31
```

相差 32 × 4 = 128 字节的地址映射到同一存储体。
[共同回忆](../device-software/shared-memory.md)大致是
千字节规模，因此多个地址映射到同一存储体。
如果我们访问共享内存中数组的顺序元素，每个
[线程](../device-software/thread.md) 在我们的
[warp](../device-software/warp.md) 将到达不同的银行：
```cpp
__shared__ float data[1024];  // array in shared memory

// all 32 threads access consecutive elements of data
int tid = threadIdx.x;
float value = data[tid];  // address LSBs: 0x00, 0x04, 0x08, ...
```

所有 32 次访问都在一次内存事务中完成，因为每次访问
[线程](../device-software/thread.md) 到达不同的银行。这是
如上图左侧所示。
但是假设我们希望我们的[线程](../device-software/thread.md)访问
行优先中的一列
[共享内存](../device-software/shared-memory.md) 数组 32
每行元素，所以我们写道：
```cpp
float value = data[tid * 32];  // address LSBs: 0x000, 0x080, 0x100 ...
// recall: floats are 4 bytes wide
```

如上图右侧所示，所有访问都命中相同的
Bank、Bank 0 等必须序列化，导致延迟增加 32 倍，
从十个周期的数量级上升到数百个周期的数量级。我们可以
通过转置我们的
[共享内存](../device-software/shared-memory.md)数组。了解更多
解决银行冲突的技术，请参阅
[_CUDA编程和性能优化简介_GTC 2024 演讲](https://www.nvidia.com/en-us/on-demand/session/gtc24-s62191/)。
请注意，如果 [线程](../device-software/thread.md) 访问相同的
地址在同一个存储体中，即完全相同的数据，不会发生冲突，因为
数据可以是多播/广播的。