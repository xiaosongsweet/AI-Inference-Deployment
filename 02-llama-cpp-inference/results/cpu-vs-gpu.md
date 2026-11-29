
# CPU vs GPU 性能测试数据

## 1. 实验环境

- 推理引擎：llama.cpp
- 模型：Qwen2.5-0.5B-Instruct-GGUF
- 量化格式：Q4_K_M
- GPU：NVIDIA GeForce RTX 3050 Ti Laptop GPU
- GPU 后端：Vulkan
- CPU 测试：`-ngl 0`
- GPU 测试：`-ngl 99 --device Vulkan1`
- 最大生成 Token 数：128
- Context：2048
- Prompt：请用中文解释什么是大语言模型。

## 2. CPU 三次测试

| 测试次数 | Prompt (tokens/s) | Generation (tokens/s) |
|---|---:|---:|
| 第一次 | 376.1 | 110.0 |
| 第二次 | 333.0 | 107.2 |
| 第三次 | 322.0 | 105.6 |
| 平均值 | 343.7 | 107.6 |
| 中位数 | 333.0 | 107.2 |

## 3. GPU 三次测试

| 测试次数 | Prompt (tokens/s) | Generation (tokens/s) |
|---|---:|---:|
| 第一次 | 1502.8 | 184.4 |
| 第二次 | 1513.8 | 187.0 |
| 第三次 | 1408.5 | 183.0 |
| 平均值 | 1475.0 | 184.8 |
| 中位数 | 1502.8 | 184.4 |

## 4. CPU 与 GPU 平均性能对比

| 指标 | CPU | GPU | GPU 加速比 |
|---|---:|---:|---:|
| Prompt Processing | 343.7 | 1475.0 | 4.29x |
| Token Generation | 107.6 | 184.8 | 1.72x |

加速比计算：

- Prefill：1475.0 / 343.7 ≈ 4.29
- Decode：184.8 / 107.6 ≈ 1.72

## 5. 初步观察

1. GPU 在 Prefill 阶段的加速优势更加明显。
2. GPU 在 Decode 阶段也有性能提升，但幅度相对较小。
3. CPU Prefill 的三次测试波动相对明显。
4. GPU 三次测试的性能整体比较接近。

## 6. 实验局限

1. 每种设备只进行了三次正式测试，样本量较少。
2. 没有记录每次实际生成的 Token 数，`-n 128` 表示最大生成数量。
3. CPU 和 GPU 测试没有交错执行，可能受到运行顺序、系统负载和硬件状态影响。
4. 尚未系统测试不同 GPU Offloading 层数对性能的影响。
