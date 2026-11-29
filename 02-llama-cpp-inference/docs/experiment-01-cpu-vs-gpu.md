

\# 实验 01：CPU 与 GPU 推理性能对比



\## 1. 实验目的



使用 llama.cpp 分别在 CPU 和 GPU 上运行同一个 GGUF 模型，对比两种计算设备的推理性能。



重点观察：



\- Prompt Processing（Prefill）速度

\- Token Generation（Decode）速度

\- GPU Offloading 对推理性能的影响



\## 2. 实验环境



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



\## 3. 实验模型



模型名称：



`Qwen2.5-0.5B-Instruct-GGUF`



量化类型：



`Q4\_K\_M`



模型参数规模：



约 0.5B。



\## 4. 实验方法



\### 4.1 CPU 推理



使用 llama.cpp 在 CPU 上运行模型，要求输入是“请解释什么是大语言模型”，同时要求最多生成 128 个 Token，	设置上下文长度为 2048，记录：



\- Prompt Processing 速度（tokens/s）

\- Token Generation 速度（tokens/s）



\### 4.2 GPU 推理



使用 Vulkan 后端，将模型层卸载到 NVIDIA GPU，记录：



\- GPU Offloading 层数

\- Prompt Processing 速度（tokens/s）

\- Token Generation 速度（tokens/s）



\## 5. 实验结果



| 计算设备 | Prompt Processing (tokens/s) | Token Generation (tokens/s) |

|---|---:|---:|

| CPU | 416.5 | 103.5 |

| GPU | 1370.3 | 182.7 |



\### 5.1 初步性能分析



与 CPU 推理相比：



\- GPU 的 Prefill 速度约为 CPU 的 3.29 倍。

\- GPU 的 Decode 速度约为 CPU 的 1.77 倍。



初步观察表明，GPU 对 Prefill 阶段的加速效果更加明显。



由于两次测试的参数一致性尚待核实，

以上结果暂时作为初步实验结果。



\## 6. 实验日志与证据



记录关键日志：



\- 模型加载信息

\- GPU Offloading 信息

\- GPU 显存使用情况

\- 推理速度信息



\### 7.1 CPU 与 GPU 推理性能对比



根据当前实验记录：



| 指标 | CPU | GPU |

|---|---:|---:|

| Prompt Processing (tokens/s) | 416.5 | 1370.3 |

| Token Generation (tokens/s) | 103.5 | 182.7 |



计算 GPU 相对于 CPU 的加速比：



Prefill 加速比：



1370.3 / 416.5 ≈ 3.29



Decode 加速比：



182.7 / 103.5 ≈ 1.77



可以观察到：



1\. GPU 在 Prefill 阶段的速度约为 CPU 的 3.29 倍。

2\. GPU 在 Decode 阶段的速度约为 CPU 的 1.77 倍。

3\. GPU 对 Prefill 阶段的加速效果更加明显。



\### 7.2 Prefill 与 Decode 性能差异



Prefill 阶段需要处理整个输入序列，涉及大量并行矩阵运算，因此 GPU 能够发挥较强的并行计算能力。



Decode 阶段采用逐 Token 生成的方式，每次生成都需要访问历史 KV Cache，并更新当前 Token 对应的 K、V。



因此，Decode 阶段除了计算能力，还会受到显存带宽、KV Cache 访问等因素影响。



\### 7.3 GPU Offloading 分析



本次 GPU 实验使用 Vulkan 后端。



运行日志显示：



\- 使用设备：NVIDIA GeForce RTX 3050 Ti Laptop GPU。

\- 成功卸载 25/25 个模型层到 GPU。

\- 模型层和 KV Cache 均分配到了 Vulkan1 设备。



这说明本次实验成功使用 GPU 执行模型推理。



\## 8. 实验结论与局限性



\### 8.1 实验结论



本次实验成功使用 llama.cpp 在本地运行 GGUF 量化模型，并完成 CPU 与 GPU 推理测试。



初步实验结果显示，GPU 在 Prefill 和 Decode 两个阶段均获得了更高的推理速度，其中 Prefill 阶段的加速效果更加明显。



通过本次实验，进一步理解了：



\- llama.cpp 的本地模型推理流程。

\- GGUF 模型格式与 Q4\_K\_M 量化。

\- GPU Offloading 的基本原理。

\- Prefill 和 Decode 两个阶段的性能特点。



\### 8.2 实验局限性



当前实验仍存在以下不足：



1\. 两次测试的 Prompt、生成长度和上下文参数尚未完全核实。

2\. 当前只有少量测试数据，缺少多次重复实验。

3\. 尚未分析不同 GPU Offloading 层数对推理性能的影响。

4\. 尚未对 GPU 显存占用和推理速度之间的关系进行系统分析。



因此，当前结果属于初步性能对比，后续需要通过控制变量实验进一步验证。
