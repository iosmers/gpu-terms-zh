---
title: "什么是 libcudart.so？"
---


实现以下功能的二进制共享对象文件的典型名称
[CUDA Runtime API](cuda-runtime-api.md) 于 Linux
系统。部署的 CUDA 二进制文件通常静态链接此文件，但库
基于 CUDA Toolkit 构建的框架（如 PyTorch）通常会加载它
动态地。