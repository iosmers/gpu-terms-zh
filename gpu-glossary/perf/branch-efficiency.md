---
title: "什么是分支效率？"
---


分支机构效率衡量所有分支机构的频率
[线程](../device-software/thread.md) 在
[warp](../device-software/warp.md) 采取相同的执行路径
遇到条件语句。
分支效率计算为统一控制流决策的比率
执行的分支指令总数。控制流量均匀度测量于
[warps](../device-software/warp.md) 的级别，依此类推
效率表明不存在
[warp散度](warp-divergence.md)。
并非所有条件都会降低分支效率。常见的“边界检查”
大多数[内核](https://godbolt.org/z/d1PsYYPnW)中出现的片段
```cpp
int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n)
```

通常会有非常高的分支效率，因为大多数
[warps](../device-software/warp.md) 将由以下组成
[线程](../device-software/thread.md) 都具有相同的值
条件，保存为单个 [warp](../device-software/warp.md)
其 [线程](../device-software/thread.md)' 索引高于和
低于`n`。
虽然 CPUs 也关心分支行为的一致性，但他们倾向于
主要关心分支行为随时间的一致性，作为
硬件控制的分支预测和推测执行。也就是说，如
CPU 中的电路在遇到分支时积累有关分支的数据
在程序执行过程中多次执行，性能应该会有所提高。
GPUs 相反关心空间的均匀性。即测量均匀度
在[warps](../device-software/warp.md)内，其
[线程](../device-software/thread.md) 及时并发执行，但是
映射到不同的数据，如果这些数据可以提高性能
[线程](../device-software/thread.md)统一分支。