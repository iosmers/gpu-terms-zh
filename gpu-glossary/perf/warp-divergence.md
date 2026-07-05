---
title: "什么是 warp divergence？"
---


Warp 当线程位于一个
[warp](../device-software/warp.md) 由于以下原因采用不同的执行路径
控制流语句。
例如，考虑这个[内核](../device-software/kernel.md)：
```cpp
__global__ void divergent_kernel(float* data, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        if (data[idx] > 0.5f) {
		    // A
            data[idx] = data[idx] * 4.0f;
        } else {
		    // B
            data[idx] = data[idx] + 2.0f;
        }
        data[idx] = data[idx] * data[idx];
    }
}
```

当 [线程](../device-software/thread.md) 内
[warp](../device-software/warp.md)遇到数据依赖
有条件的，某些[线程](../device-software/thread.md)必须执行
块 A，而其他人必须执行块 B，具体取决于处的值
`data[idx]`。由于这种数据依赖性和结构限制
的
[CUDA 编程模型](../device-software/cuda-programming-model.md)
及其实施
[PTX机器型号](../device-software/parallel-thread-execution.md),
程序员或编译器无法避免这种控制权分割
在[warp](../device-software/warp.md)内部流动。
相反，[warp调度程序](../device-hardware/warp-scheduler.md)必须
处理这些不同代码路径的并发执行，这是通过以下方式实现的
“屏蔽”一些[线程](../device-software/thread.md)，以便它们
不执行该指令。这是使用谓词实现的
[寄存器](../device-software/registers.md)。
让我们检查一下生成的
[SASS](../device-software/streaming-assembler.md)
([Godbolt link](https://godbolt.org/z/EGWKb5oWr)) 来理解执行过程
流量：
```nasm
LDG.E.SYS R4, [R2]                       // L1 load data[idx]
FSETP.GT.AND P0, PT, R4.reuse, 0.5, PT   // L2 set P0 to data[idx] > 0.5
FADD R0, R4, 2                           // L3 store 2 + data[idx] in R0
@P0 FMUL R0, R4, 4                       // L4 in some threads, store 4 * data[idx] in R0
FMUL R5, R0, R0                          // L5 store R0 * R0 in R5
STG.E.SYS [R2], R5                       // L6 store R5 in data[idx]
```

将数据加载到`R4`(`L1`)后，全部32
[线程](../device-software/thread.md) 在
[warp](../device-software/warp.md) 并发执行`FSETP.GT.AND`
(`L2`)，每个[线程](../device-software/thread.md)都有自己的
`P0` 值基于`R4` 中的`data` 值。然后，我们有一点
[编译器](../host-software/nvcc.md)聪明：在`L3`_all_
[线程](../device-software/thread.md)执行A中的代码，写
至`R0`。只有那些`P0`为真才执行B（`L4`）中的代码，
覆盖`L3`中写入`R0`的值。在此指令中，
[warp](../device-software/warp.md) 据说是“发散的”。在`L5`，
所有[线程](../device-software/thread.md)都返回执行
相同的代码。一旦
[warp调度程序](../device-hardware/warp-scheduler.md)将它们带回来
通过在同一时钟周期发出相同的指令来对齐，warp
已经“收敛”了。
这可能比将分支简单编码为更有效
[SASS](../device-software/streaming-assembler.md)，这将代替
谓词`L3`和`L4`——“大概”，因为我们可以相信
[编译器](../host-software/nvcc.md) 并且，启发式地，我们是
交易使用便宜、充足
[CUDA Core](../device-hardware/cuda-core.md) 计算更多
昂贵的流量控制。正如GPU编程中经常发生的那样，最好浪费
计算（每次执行 `L4` 时都需要不必要的 `FADD`）而不是添加
复杂性，即使只是一个简单的预测！
编译器可能积极避免分歧的原因之一是在早期
（前Volta）GPUs，发散的[warps](../device-software/warp.md)是
始终完全序列化。虽然 warp 发散仍然会降低效率，但现代
独立线程调度的GPUs不一定能体验到完整的
序列化惩罚。