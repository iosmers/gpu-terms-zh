---
title: "什么是 NVIDIA Management Library（NVML）？"
abbreviation: NVML
---


NVIDIA Management Library（NVML）用于监控和管理
NVIDIAGPUs的状态。例如，它暴露了功耗和温度
GPU，分配的内存，以及设备的功率限制和功率限制
状态。有关这些指标的详细信息，包括如何解释功率和
热读数，参见
[Modal文档上的此页面](https://modal.com/docs/guide/gpu-metrics)。
NVML的功能经常通过
[nvidia-smi](nvidia-smi.md) 命令行实用程序，但是
也可以通过包装器访问程序，例如
[pynvml 在 Python](https://pypi.org/project/pynvml/) 和
[Rust中的 nvml_wrapper](https://docs.rs/nvml-wrapper/latest/nvml_wrapper/)。