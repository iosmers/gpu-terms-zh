---
title: "什么是 cuTile BASIC？"
---


cuTile BASIC是一个实现
[CUDA Tile编程模型](../device-software/cuda-tile-programming-model.md)
在[BASIC编程语言](https://modal-cdn.com/BASIC_Oct64.pdf)中。
BASIC 代表初学者通用符号指令代码。 BASIC 是
20 世纪 60 年代设计的编程语言，旨在实现易用性和交互性
编程。它在像威廉这样的早期微型计算机程序员中很流行
盖茨三世。
cuTile BASIC发布
[作为愚人节玩笑](https://developer.nvidia.com/blog/cuda-tile-programming-now-available-for-basic/)。
它是编程模型的一个真实的（即使是玩具）实现，也是一个
证明其通用性。您可以运行向量加法cuTile BASIC
下面在 B200 GPU 上使用
[这个Modal笔记本](https://modal.com/notebooks/modal-labs/examples/nb-151VgRNHYEDuKSfxJRjV5N)。
cuTile BASIC 部分是通过此类笔记本开发的。
```basic
10 REM Vector Add: C = A + B
20 INPUT N, A(), B()
30 DIM A(N), B(N), C(N)
40 TILE A(128), B(128), C(128)
50 LET C(BID) = A(BID) + B(BID)
60 OUTPUT C
70 END
```
