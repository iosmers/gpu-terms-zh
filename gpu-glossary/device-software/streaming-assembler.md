---
title: "什么是 Streaming Assembler（SASS）？"
abbreviation: SASS
---


[流式汇编器](https://stackoverflow.com/questions/9798258/what-is-sass-short-for)
(SASS) 是在 NVIDIA GPUs 上运行的程序的汇编格式。这是
可以编写人类可读代码的最低级别格式。它是其中之一
`nvcc`输出的格式，
[NVIDIA CUDA Compiler Driver](../host-software/nvcc.md)，旁边
[PTX](parallel-thread-execution.md)。已转换
在执行期间转换为设备特定的二进制微代码。据推测，
“Streaming Assembler”中的“流媒体”指的是
[Streaming Multiprocessors](../device-hardware/streaming-multiprocessor.md)
其中汇编语言程序。
SASS 已版本化并绑定到特定的 NVIDIA GPU
[SM架构](../device-hardware/streaming-multiprocessor-architecture.md)。
另请参见[Compute Capability](compute-capability.md)。
SASS中针对HopperGPUs的SM90a架构的一些示例性指令：
- `FFMA R0, R7, R0, 1.5 ;` - 执行 `F`used `F`loating point `M`ultily `A`dd
  将`R`egister 7 和`R`egister 0 的内容相乘，加上`1.5`，并且
  将结果存储在`R`寄存器0中。
- `S2UR UR4, SR_CTAID.X ;` - 复制 `X` 值
  [Cooperative Thread Array](cooperative-thread-array.md)的
  `I`n`D`从其`S`特殊`R`寄存器到`U`niform `R`寄存器4。
比CPUs更重要的是，手工编写这个“GPU汇编器”非常有用
不常见。在分析和编辑高级时查看编译器生成的 SASS
[CUDA C/C++](../host-software/cuda-c.md) 代码或内联
[PTX](parallel-thread-execution.md) 是
[比较常见](https://docs.nvidia.com/gameworks/content/developertools/desktop/ptx_sass_assembly_debugging.htm),
尤其是在生产最高性能内核时。观看
[CUDA C/C++](../host-software/cuda-c.md)、SASS，以及
[PTX](parallel-thread-execution.md) 合起来就是
[Godbolt](https://godbolt.org/z/5r9ej3zjW) 支持。了解更多SASS详情
重点关注性能调试工作流程，请参阅
[本演讲](https://www.youtube.com/watch?v=we3i5VuoPWk) 来自 Arun Demeure。
SASS _非常_ 很少记录 — 说明列在
[NVIDIA 的CUDA二进制实用程序的文档](https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html#instruction-set-ref),
但它们的语义没有定义。 ASCII 汇编程序到二进制程序的映射
操作码和操作数完全没有记录，但它已经
在某些情况下进行逆向工程
([麦克斯韦](https://github.com/NervanaSystems/maxas),
[洛芙蕾丝](https://kuterdinel.com/nv_isa_sm89/))。