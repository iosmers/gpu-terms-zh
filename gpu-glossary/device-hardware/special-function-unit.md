---
title: "什么是 Special Function Unit（SFU）？"
abbreviation: SFU
---


Special Function Unit (SFU)
[Streaming Multiprocessors (SMs)](streaming-multiprocessor.md)
加速某些算术运算。
![H100SM的内部架构。Special Function Unit与[Load/Store Unit](load-store-unit.md)一起显示为栗色。改编自NVIDIA 的[H100白皮书](https://modal-cdn.com../gtc22-whitepaper-hopper.pdf.md).](../assets/images/light-gh100-sm.svg)
神经网络工作负载中值得注意的是超越数学运算，
如`exp`、`sin`和`cos`。
的
[Streaming Assembler (SASS)](../device-software/streaming-assembler.md)
与SFU相关的指令通常以`MUFU`开头：`MUFU.SQRT`，
`MUFU.EX2`。请参阅[此 Godbolt 链接](https://godbolt.org/z/WGh3rPe83) 示例
使用`MUFU.EX2`指令进行汇编以实现`expf`内在函数
[CUDA C++](../host-software/cuda-c.md)。