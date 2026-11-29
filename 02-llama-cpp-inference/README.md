

\# 02 - llama.cpp 大语言模型推理部署实验



\## 1. 项目介绍



本项目使用 llama.cpp 在本地运行大语言模型，探索 GGUF 模型格式、模型量化以及 CPU/GPU 推理部署。



通过实际运行模型和性能测试，理解大语言模型推理的基本流程，以及不同硬件对推理性能的影响。



\## 2. 项目目标



\- 掌握 llama.cpp 的基本使用方法。

\- 理解 GGUF 模型格式和量化技术。

\- 学习如何在本地加载和运行大语言模型。

\- 理解 GPU Offloading（GPU 层卸载）的工作方式。

\- 对比 CPU 和 GPU 的推理性能。

\- 理解 Prefill 和 Decode 两个推理阶段的性能差异。

\- 学习使用运行日志分析硬件资源分配。



\## 3. 实验环境



| 项目 | 配置 |

|---|---|

| 操作系统 | Windows |

| 推理引擎 | llama.cpp |

| 计算后端 | Vulkan |

| GPU | NVIDIA RTX 3050 Ti Laptop GPU |

| GPU 显存 | 4GB |

| 模型 | Qwen2.5-0.5B-Instruct |

| 模型格式 | GGUF |

| 量化类型 | Q4\_K\_M |



\## 4. 实验内容



| 实验编号 | 实验内容 | 状态 |

|---|---|---|

| Experiment 01 | CPU 与 GPU 推理性能对比 | 已完成 |

| Experiment 02 | 不同 GPU Layer 配置对比 | 计划中 |

| Experiment 03 | 不同 Prompt 长度对 Prefill 的影响 | 计划中 |

| Experiment 04 | 不同生成长度对 Decode 的影响 | 计划中 |



\## 5. 当前实验结果



\- 成功使用 llama.cpp 加载并运行 GGUF 格式模型。

\- 成功使用 Vulkan 后端调用 NVIDIA GPU。

\- 成功将 25/25 个可卸载模型层分配到 GPU。

\- 初步实验中，GPU 推理速度高于 CPU。

\- GPU 对 Prompt Processing 和 Token Generation 的加速效果存在差异。



具体测试数据和实验分析见：



`docs/experiment-01-cpu-vs-gpu.md`



\## 6. 项目目录



```text

02-llama-cpp-inference/

├── README.md

├── docs/

│   └── experiment-01-cpu-vs-gpu.md

└── results/

&#x20;   └── cpu-vs-gpu.md

```



\## 7. 后续计划



\- 比较不同 GPU Offloading 层数下的推理性能。

\- 分析 Prompt 长度对 Prefill 性能的影响。

\- 分析生成长度对 Decode 性能的影响。

\- 研究 KV Cache 的显存占用。

\- 进一步学习大语言模型推理优化技术。
