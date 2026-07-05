---
title: "什么是 Parallel Thread Execution（PTX）？"
abbreviation: PTX
---


并行线程执行 (PTX) 是代码的中间表示 (IR)
将在并行处理器上运行（几乎总是NVIDIAGPU）。这是一个
`nvcc` 输出的格式中，
[NVIDIA CUDA Compiler Driver](../host-software/nvcc.md)。它是
许多 NVIDIA 工程师发音为“pee-tecks”，每个人都发音为“pee-tee-ecks”
否则。
NVIDIA 文档将 PTX 称为“虚拟机”和
“指令集架构”。
从程序员的角度来看，PTX是一个用于编程的指令集
针对虚拟机模型。生成PTX的程序员或编译器可以是
相信他们的程序将在许多不同的平台上以相同的语义运行
物理机器，包括尚不存在的机器。这样一来，就是
也类似于 CPU 指令集架构，例如
[x86_64](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html),
[aarch64](https://developer.arm.com/documentation/ddi0487/latest/)，或
[SPARC](https://www.gaisler.com/doc/sparcv8.pdf)。
与那些 ISA 不同，PTX 是一个
[中间表示](https://en.wikipedia.org/wiki/Intermediate_representation),
像 LLVM-IR。的 PTX 组件
[CUDA 二进制](../host-software/cuda-binary-utilities.md) 将是
由主机即时 (JIT) 编译
[CUDA 驱动程序](../host-software/nvidia-gpu-drivers.md) 进入
设备特定的 [SASS](streaming-assembler.md)
执行。
对于 NVIDIA GPUs，PTX 向前兼容：GPUs 具有匹配的或
更高的[Compute Capability](compute-capability.md)
版本就能运行程序了，得益于JIT的这种机制
编译。这样，PTX就是
[“细腰”](https://www.oilshell.org/blog/2022/02/diagrams.html)那个
将硬件和软件的世界分开。
一些示例性的PTX：
```ptx
.reg .f32 %f<7>;
```

- 编译器指令
  PTX-到-[SASS](streaming-assembler.md)编译器
  表明该内核消耗了 7 个 32 位浮点
  [寄存器](registers.md)。寄存器是
  动态分配给组
  [话题](thread.md)
  ([warps](warp.md)) 来自
  [SM](../device-hardware/streaming-multiprocessor.md)的
  [寄存器文件](../device-hardware/register-file.md)。
```ptx
fma.rn.f32 %f5, %f4, %f3, 0f3FC00000;
```

- 应用融合乘加 (`fma`) 运算来乘以内容
  寄存器`f3`和`f4`并添加常数`0f3FC00000`，存储结果
  在`f5`。所有数字均采用 32 位浮点表示。 `rn`
  FMA 运算的后缀将浮点舍入模式设置为
  [IEEE 754“四舍五入”](https://en.wikipedia.org/wiki/IEEE_754)（默认值）。
```ptx
mov.u32 %r1, %ctaid.x;
mov.u32 %r2, %ntid.x;
mov.u32 %r3, %tid.x;
```

- `mov`e `c`ooperative `t`hread `a`rray `i`n`d`ex 的`x`轴值，
  协作线程数组维度索引 (`ntid`) 和 `t`hread
  `i`n`d`ex 到三个`u32`寄存器`r1` - `r3`。
PTX 编程模型向
程序员。这些级别通过PTX机器直接映射到硬件上
模型，如下图所示。
![PTX机器型号。修改自[PTX文档](https://docs.nvidia.com/cuda/parallel-thread-execution/#ptx-machine-model).](../assets/images/light-ptx-machine-model.svg)
值得注意的是，在该机器模型中，有一个指令单元用于多个
处理器。虽然每个处理器运行一个
[线程](thread.md)，这些线程必须执行
相同的指令——因此是_并行_线程执行，或PTX。他们协调
与彼此通过
[共享内存](shared-memory.md)及效果
私人手段的不同结果
[寄存器](registers.md)。
最新版本 PTX 的文档可从 NVIDIA 获取
[这里](https://docs.nvidia.com/cuda/parallel-thread-execution/)。指令
PTX 的集合使用称为
“[Compute Capability](compute-capability.md)”，其中
与“最小支持”同义
[Streaming Multiprocessor 架构](../device-hardware/streaming-multiprocessor-architecture.md)
版本”。
在切削刃之外用手书写 PTX 并不常见
性能，类似于编写内联`x86_64`汇编，如中所做的那样
分析数据库中的高性能矢量化查询运算符
操作系统内核的性能敏感部分。在撰写本文时
到 2025 年 9 月，内联 PTX 是利用一些优势的唯一方法
Hopper特定的硬件功能，例如`wgmma`和`tma`指令，如
[闪光注意3](https://arxiv.org/abs/2407.08608)或在
[Machete w4a16 内核](https://youtu.be/-4ZkpQ7agXM)。观看
[CUDA C/C++](../host-software/cuda-c.md),
[SASS](streaming-assembler.md)，以及
[PTX](parallel-thread-execution.md) 合起来就是
[Godbolt](https://godbolt.org/z/5r9ej3zjW) 支持。请参阅
[NVIDIA“在CUDA中内联PTX组装”指南](https://docs.nvidia.com/cuda/inline-ptx-assembly/)
了解详情。