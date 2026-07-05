---
title: "什么是 NVIDIA GPU Driver？"
---


NVIDIA GPU 驱动程序协调主机程序或主机之间的交互
操作系统和GPU设备。 GPU 驱动程序的主要接口
对于应用程序，按顺序是
[CUDA Runtime API](cuda-runtime-api.md) 和
[CUDA Driver API](cuda-driver-api.md)。
![CUDA Toolkit。 NVIDIA GPU 驱动程序是唯一直接与 GPU 通信的组件。改编自*专业CUDA C 编程指南*。](../assets/images/light-cuda-toolkit.svg)
NVIDIA发布了
[来源](https://github.com/NVIDIA/open-gpu-kernel-modules) 为他们的 Linux Open
GPU [内核模块](nvidia-ko.md)。