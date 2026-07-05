---
title: "什么是 SM 利用率？"
---


SM 利用率衡量的是时间百分比
[Streaming Multiprocessors (SMs)](../device-hardware/streaming-multiprocessor.md)
正在执行指令。
SM 利用率类似于更熟悉的
[内核利用率](https://modal.com/blog/gpu-utilization-guide) 报告者
[`nvidia-smi`](../host-software/nvidia-smi.md)，但更细粒度。
而不是报告某个时间的一小部分
[kernel](../device-software/kernel.md)正在GPU上的任何位置执行，
它报告了所有时间的分数
[SMs](../device-hardware/streaming-multiprocessor.md) 执行花费
[内核](../device-software/kernel.md)。如果一个
[内核](../device-software/kernel.md)仅使用一个
[SM](../device-hardware/streaming-multiprocessor.md)，例如因为它
只有一个[线程块](../device-software/thread-block.md)，那么它
当它处于活动状态时，GPU利用率将达到100％，但SM利用率
最多为 1 个以上
[SMs](../device-hardware/streaming-multiprocessor.md) — 低于 1%
H100GPU。
[与GPU利用率相同，但与CPU利用率不同](https://modal.com/blog/gpu-utilization-guide)，
SM利用率应该很高，甚至可以达到100%。
但即使SM利用率比GPU利用率更细粒度，它仍然
粒度不够细，无法捕捉 GPU 的计算资源状况
被使用。如果SM利用率很高，但性能仍然不够，
程序员应该检查
[管道利用率](pipe-utilization.md)，衡量如何
每个SM都有效地使用其内部功能单元。 SM 利用率高
[管道利用率](pipe-utilization.md)低表明您的
[kernel](../device-software/kernel.md) 在许多 SMs 上运行，但没有
充分利用每一个中的计算资源。