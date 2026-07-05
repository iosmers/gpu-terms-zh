---
title: "什么是 Tensor Core？"
---


Tensor Cores 是 GPU [核心](core.md)，运行于
每条指令的整个矩阵。
![H100SM的内部架构。注意Tensor Cores的尺寸较大且数量较少。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
为单个指令获取操作更多数据可显着降低功耗
要求，从而解锁更高的性能（请参阅
[本演讲](https://youtu.be/kLiwvnr4L80?t=868)，首席科学家 Bill Dally
NVIDIA）。自从在 Volta 中引入以来
[Streaming Multiprocessor (SM) 架构](streaming-multiprocessor-architecture.md)
一代人，他们是实现最高目标的唯一途径
NVIDIA GPUs 上的[算术吞吐量](../perf/arithmetic-bandwidth.md)
-- 每秒提供的浮点运算量比
[CUDA Cores](cuda-core.md)。
举个例子，`HMMA16.16816.F32`
[SASS](../device-software/streaming-assembler.md)指令计算
对于矩阵 A、B、C 和 D，D = AB + C（其中 C 通常是相同的物理值）
矩阵为 D)。 `MMA` 代表“矩阵乘法和累加”。 `HMMA16`
表示输入是半精度（`16` 位），`F32` 表示
输出被累加到`32`位（又名单精度）浮点数中。
之间的`16816`不是大于16,000的单个数字。相反，
一串数字 `16`、`8` 和 `16` 表示矩阵的维数。
这些尺寸通常通过 NVIDIA 命名为 `m`、`n` 和 `k`，例如
[PTX](../device-software/parallel-thread-execution.md)说明。的
A 和 B 的外部尺寸，又名 `m` 和 `n`，首先出现，然后是共享的
累积的内部维度，`k`。将这些相乘，我们看到
`HMMA16.16816.32`指令执行 16 × 8 × 16 = 2,048
乘法累加 (MAC) 运算。
请注意，单个指令中的单个
[线程](../device-software/thread.md) 不会产生整个
矩阵乘法。相反，a 的 32 个线程
[warp](../device-software/warp.md) 协同产生结果
一起执行指令。大部分每条指令的功耗
正在解码，这是跨共享的
[warp](../device-software/warp.md) 感谢
[warp调度程序](warp-scheduler.md)。但甚至流传开来
在这 32 个线程中，每条指令 64 = 2,048 ÷ 32 个 MAC。
因此，考虑 Tensor Cores 和类似的硬件会很有帮助
就像 Google 张量处理单元 (TPU) 中的脉动数组一样，作为一种形式
[复杂指令集计算机（CISC）](https://www.omgwiki.org/ddsf/doku.php?id=ddsf:public:guidebook:06_append:glossary:c:cisc)
硬件。有关此观点应用于 TPU 的更多信息，请参阅
[计算机架构师 David Patterson 的演讲](https://youtu.be/fhHAArxwzvQ?t=2072),
谁还
[创造了术语 CISC 和 RISC](https://www.semanticscholar.org/paper/4d3a941a5749dbf0dd39554f12597c449c3c07ff)。
该汇编器级指令可能由编译器生成以实现
[PTX级](../device-software/parallel-thread-execution.md)
矩阵乘法累加指令，如 `wmma` （已记录
[此处](https://docs.nvidia.com/cuda/archive/12.8.0/parallel-thread-execution/index.html#warp-level-matrix-instructions))。
这些指令还计算矩阵 A、B、C 和 D 的 D = AB + C，但是
一般都会被编译成许多单独的
[SASS](../device-software/streaming-assembler.md) Tensor Core
对较小矩阵进行操作的指令。
这些指示来自
[PTX](../device-software/parallel-thread-execution.md)指令集
架构暴露在高层
[CUDA C++编程语言](../host-software/cuda-c.md) as
内在函数。
以相反的顺序，一行 [CUDA C++](../host-software/cuda-c.md)
编码两个 16 x 16 矩阵的矩阵乘法 `C = A @ B`，例如
```cpp
wmma::mma_sync(c, a, b, c);
```

其中`c`初始化为全零，第一次出现表明它是
还有输出，可能由 [`nvcc`](../host-software/nvcc.md) 编译
到 [PTX](../device-software/parallel-thread-execution.md)
中间表示为
```ptx
wmma.mma.sync.aligned.col.row.m16n16k16.f32.f32 {%f2, %f3, %f4, %f5, %f6, %f7, %f8, %f9}, {%r2, %r3, %r4, %r5, %r6, %r7, %r8, %r9}, {%r10, %r11, %r12, %r13, %r14, %r15, %r16, %r17}, {%f1, %f1, %f1, %f1, %f1, %f1, %f1, %f1};
```

最后通过`ptxas`编译为
[SASS](../device-software/streaming-assembler.md) 作为
```sass
HMMA.1688.F32 R20, R12, R11, RZ   // 1
HMMA.1688.F32 R24, R12, R17, RZ   // 2
HMMA.1688.F32 R20, R14, R16, R20  // 3
HMMA.1688.F32 R24, R14, R18, R24  // 4
```

每个`HMMA`指令的操作数可以按顺序读取，如下所示
`D = A @ B + C`。例如，指令 3 使用
[寄存器](register-file.md) 20 为其输出`D`，
寄存器 14 和 16 分别用于其输入 `A` 和 `B`，并重复使用
寄存器 20 用于其输入`C`，影响计算`C += A @ B`。
该程序将完整的 16 x 16 方阵乘法分为四部分
单独的指令，每个指令本身都是 16 x 8 矩阵的矩阵乘法
具有 8 x 8 矩阵。同样，运行大规模矩阵的程序
乘法必须将其工作分解为更小的矩阵乘法，
就像 `mma_sync` 调用执行的 16 x 16 方阵乘法一样
我们正在解剖。我们将在下面详细介绍这个程序。
![C = A @ B 的Tensor Core MMA 中的寄存器使用。R11、R17、R16 和 R18 寄存器分别用于指令 1、2、3 和 4。详情请参阅周围文字。](../assets/images/light-tensor-core-mma.svg)
前两条指令计算前八个的矩阵乘法
输入 `a` 的列，来自 `R12`，以及输入的前八行
`b`，由`R11`和`R17`生成一个16×16的矩阵，存储在`R20`中
和`R24`。这是一种“外积”：一个又高又瘦的矩阵
乘以一个短而宽的矩阵。 （`RZ`是一个特殊用途的“寄存器”
包含值`Z`ero）。
后两条指令为第二条指令计算类似的“外积”
`a` 的八列和`b` 的后八行，与输出一起累加
前两条指令的值在 `c` 中产生最终值。
换句话说：在 B 中八列八行的块内
在 A 的整列中，发生了多次乘法和加法
在Tensor Core内同时，相对于指令，
实现矩阵乘法。每条指令处理 A 的所有 `m` 行
对于 B 中给定的行和列块。它们一起处理完整的
矩阵乘法。
探索 [Godbolt 上的编译器输出](https://godbolt.org/z/e6cqn8491) if
你想深入了解。请注意，这远非
[利用率最大化](https://modal.com/blog/gpu-utilization-guide)矩阵
使用 Tensor Cores 进行乘法！为此，请参阅
[Pranjal Shandkar 的工作日志](https://cudaforfun.substack.com/p/outperforming-cublas-on-h100-a-worklog)。
无法通过编程 Hopper 和 Blackwell Tensor Cores 获得最大性能
以纯粹的 [CUDA C++](../host-software/cuda-c.md) 完成，需要改为
[PTX](../device-software/parallel-thread-execution.md) 内在函数
计算和内存。通常建议使用现有的
来自内核库的内核，例如
[cuBLAS (CUDA 基本线性代数子程序)](../host-software/cublas.md)
或更高级的内核编程接口，例如
[CUTLASS（CUDA线性代数子例程模板）](../host-software/cutlass.md)
在 C++ 或 Python 中的 [CuTe DSL](../host-software/cute-dsl.md)。
Tensor Cores 比 T7 更大且数量更少
[CUDA Cores](cuda-core.md)。 H100 SXM5 仅具有
每四个 Tensor Cores
[SM](streaming-multiprocessor.md)，即每一个
[Warp Scheduler](warp-scheduler.md)，但有数百个
[CUDA Cores](cuda-core.md)。 Tensor Cores 是
初级生产者和消费者
[Tensor Memory](tensor-memory.md)。
Tensor Cores在V100GPU中引入，它代表了一个主要的
提高NVIDIAGPUs对大型神经网络的适用性
工作负载。有关更多信息，请参阅
[介绍V100的NVIDIA白皮书](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)。
Tensor Cores 的内部结构未知，并且可能与
[SM架构](streaming-multiprocessor-architecture.md)
到
[SM架构](streaming-multiprocessor-architecture.md)。
它们通常被认为是脉动阵列，如 TPU，但没有
微基准测试文献中达成共识。