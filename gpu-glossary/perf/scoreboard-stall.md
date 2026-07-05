---
title: "什么是 scoreboard stall？"
---


当由于以下原因而无法发出指令时，就会发生记分牌停顿：
依赖于先前指令的结果。
记分板是一种硬件结构，用于跟踪哪些
[寄存器](../device-software/registers.md) 正在等待写入
通过飞行中的指示。 A [warp](../device-software/warp.md)
当它处于
[停滞状态](warp-execution-state.md)。
记分牌档位可分为两种类型：短记分牌档位和
长记分牌摊位。
当指令正在等待结果时，会发生短暂的记分牌停顿
一个可变延迟指令，不会留下
[Streaming Multiprocessor (SM)](../device-hardware/streaming-multiprocessor.md)。
最突出的是，这包括
[共享内存](../device-software/shared-memory.md) 操作如
`LDS` 和 `STS`。它还包括某些
[Special Function Unit (SFU)](../device-hardware/special-function-unit.md)
操作的原因有些模糊，但是
[相关](https://stackoverflow.com/questions/66123750/what-are-the-long-and-short-scoreboards-w-r-t-mio-l1tex)
与相同的内存输入/输出硬件集成
[共享内存](../device-software/shared-memory.md)访问。
当指令等待结果时，会发生长时间记分板停顿。
内存操作可能会留下
[SM](../device-hardware/streaming-multiprocessor.md)，例如
[全局内存](../device-software/global-memory.md)加载(`LDG`)或
商店（`STG`）。长记分牌摊位占主导地位
[memory-bound](memory-bound.md)代码。
一些记分牌信息清晰可见
[Streaming Assembler (SASS)](../device-software/streaming-assembler.md)。
例如，您可以看到每个 [warp](../device-software/warp.md)
有六个不同的屏障标识符，编译器使用它们来跟踪数据
指令之间的依赖关系。
具体来说，下面是您可能从 `cuobjdump` 看到的内容
`--dump-sass`标志：
```nasm
[barrier:  :  :  :  ]  /*line*/  INSTRUCTION Ri, [Rj] ; # Format: scoreboard info, line number, instruction, operands
[B------:R-:W2:-:S04]  /*00f0*/  LDG.E.SYS R0, [R2] ;   # Sets scoreboard 2
[B------:R-:W2:-:S01]  /*0100*/  LDG.E.SYS R5, [R4] ;   # `ptxas` intelligently reuses scoreboard 2
...
[B--2---:R-:W-:Y:S08]  /*0150*/  IMAD R0, R0, c[0x0][0x160], R5 ;  # Waits on scoreboard 2
```

我们可以看到我们的`IMAD`指令在记分牌上有一个障碍（`B--2---`）
2，表示需要将该位标志清零才能发出。
两条`LDG`指令在发出时都会递增（`W2`写入）记分板2
这样我们的`IMAD`指令将在寄存器`R0`中具有正确的值
和执行前的`R5`。
可能有多个记分板要屏障，如`B01--4-`表示等待
直到计分板0、1、4全部清空。当数据依赖已经
满足后，相应的记分牌就会减少。
记分板重用意味着Nsight Compute的摊位分类是
不正确，因为如果他们使用长记分牌和短记分牌，他们可能会混淆
相同的记分牌。
[记分板](https://www.cs.umd.edu/~meesh/411/website/projects/dynamic/scoreboard.html)
动态指令调度中的依赖性跟踪可以追溯到
“第一台超级计算机”
[Control Data Corporation 6600](https://en.wikipedia.org/wiki/CDC_6600)，其中之一
其中
[反驳欧拉幂和猜想](https://www.ams.org/journals/bull/1966-72-06/S0002-9904-1966-11654-3/S0002-9904-1966-11654-3.pdf)
1966 年。与CPUs 不同，GPUs 中的记分板不用于乱序
在[线程](../device-software/thread.md)内执行
（指令级并行性），仅跨它们（线程级并行性）；
请参阅[此NVIDIA专利](https://patents.google.com/patent/US7676657)。
有关 GPUs 上记分板实现的更多详细信息，请参阅
[Matthew D. Sinclair 教授的幻灯片](https://pages.cs.wisc.edu/~sinclair/courses/cs758/fall2019/handouts/lecture/cs758-fall19-gpu_uarch2.pdf)。