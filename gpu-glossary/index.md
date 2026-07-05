---
title: "GPU 术语表"
---


<pre class="text-xs md:text-base font-mono whitespace-pre">
 ██████╗ ██████╗ ██╗   ██╗
██╔════╝ ██╔══██╗██║   ██║
██║  ███╗██████╔╝██║   ██║
██║   ██║██╔═══╝ ██║   ██║
╚██████╔╝██║     ╚██████╔╝
 ╚═════╝ ╚═╝      ╚═════╝
 ██████╗ ██╗      ██████╗ ███████╗███████╗ █████╗ ██████╗ ██╗   ██╗
██╔════╝ ██║     ██╔═══██╗██╔════╝██╔════╝██╔══██╗██╔══██╗╚██╗ ██╔╝
██║  ███╗██║     ██║   ██║███████╗███████╗███████║██████╔╝ ╚████╔╝
██║   ██║██║     ██║   ██║╚════██║╚════██║██╔══██║██╔══██╗  ╚██╔╝
╚██████╔╝███████╗╚██████╔╝███████║███████║██║  ██║██║  ██║   ██║
 ╚═════╝ ╚══════╝ ╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝
 </pre>

我们编写这个术语表是为了解决我们在使用 GPUs 时遇到的问题：
[Modal](https://modal.com)：文档碎片化，难以衔接
堆栈不同级别的概念，例如
[Streaming Multiprocessor 架构](device-hardware/streaming-multiprocessor-architecture.md),
[Compute Capability](device-software/compute-capability.md)，以及
[nvcc 编译器标志](host-software.md)。
所以我们读过
[来自 NVIDIA 的PDF](https://docs.nvidia.com/cuda/pdf/PTX_Writers_Guide_To_Interoperability.pdf),
潜伏在[优秀的 Discord 社区](https://discord.gg/gpumode)，甚至还买了
[纸质教材](https://www.amazon.com/Professional-CUDA-Programming-John-Cheng/dp/1118739329)
将涵盖整个堆栈的术语表放在一个地方。
该术语表与 PDF、Discord 或书籍不同，是一个_超文本文档_——
所有页面都相互链接，因此您可以跳下去阅读有关内容
[Warp Scheduler](device-hardware/warp-scheduler.md) 这样你就可以
更好地理解您认为的[线程](device-software/thread.md)
在有关的文章中遇到
[CUDA 编程模型](host-software/cuda-c.md)。
您也可以线性读取它。要在页面之间导航，请使用箭头键，
每页底部的箭头或目录（在侧边栏中）
在桌面上或在移动设备上的汉堡菜单中）。
术语表的来源可用
[在 GitHub 上](https://github.com/modal-labs/gpu-glossary)。