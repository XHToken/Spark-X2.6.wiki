# Spark-X2.5 FAQ · 常见问题

[中文](#中文) · [English](#english) · [Wiki 首页 / Home](https://github.com/XHToken/Spark-X2.5/wiki)

本页整理常见问题、维护者答复和社区经验，迁自 [issue #10](https://github.com/XHToken/Spark-X2.5/issues/10)。各条目附有来源，具体环境与后续讨论请查看原链接。

This FAQ collects common questions, maintainer answers and community reports, migrated from [issue #10](https://github.com/XHToken/Spark-X2.5/issues/10). Follow each source link for the environment, limitations and ongoing discussion.

最后核对 / Last checked: 2026-09-10.

---

## 中文

### 1. vLLM 启动失败，提示不认识 `Spark2_5ForCausalLM`

通用 vLLM 镜像**不会自动注册** Spark2_5 架构，必须在**运行 vLLM 的同一个 Python 环境**里安装 Spark 插件：

```bash
uv pip install vllm-spark2_5-plugin
# 或从源码安装
git clone https://github.com/XHToken/Spark-plugin.git
cd ./Spark-plugin && pip install .
```

- 插件仓库：https://github.com/XHToken/Spark-plugin
- PyPI：https://pypi.org/project/vllm-spark2-5-plugin
- **昇腾（Ascend）环境**建议加 `--no-deps` 安装，避免覆盖镜像内已有的 vLLM-Ascend。

> 来源：[#6](https://github.com/XHToken/Spark-X2.5/issues/6)

### 2. llama.cpp 报 `unknown model architecture: 'spark2_5'`

上游 PR [ggml-org/llama.cpp#27868](https://github.com/ggml-org/llama.cpp/pull/27868) 已于 2026-09-06 合入，从 release [`b10828`](https://github.com/ggml-org/llama.cpp/releases/tag/b10828) 起原生支持 `Spark2_5ForCausalLM`。

**升级到 `b10828` 或更新版本并重新构建**，可获得上游的 Spark2_5 架构支持。具体后端、量化文件和运行结果仍需在目标环境验证。

> 来源：[#4](https://github.com/XHToken/Spark-X2.5/issues/4)

### 3. 怎么用 LLaMA-Factory 微调？

Spark-X2.5 的支持**尚未合入上游 LLaMA-Factory**，请使用官方 fork：

- 微调指南：[`examples/torch_spark2_5/Spark2_5_Finetune.md`](https://github.com/XHToken/LlamaFactory/blob/main/examples/torch_spark2_5/Spark2_5_Finetune.md)

> 来源：[#7](https://github.com/XHToken/Spark-X2.5/issues/7)

### 4. 1M 上下文能跑通，但"大海捞针"检索准确率很低？

维护者对 **Spark-X2.5-1.7B** 使用 200 条中英文 probe 复测时，关闭 thinking 明显改善了检索准确率：

| Prompt tokens | thinking=true, max_tokens=2048 | thinking=false, max_tokens=2048 |
|---:|---:|---:|
| 32,000 | 59.5% | **98.0%** |
| 320,000 | 68.0% | **96.5%** |
| 1,000,000 | 52.5% | **82.0%** |

对"大海捞针"这类**简单信息提取**任务：

- **建议关闭 thinking**——问题本身不需要长推理，开启后反而有相当比例的回答被 `max_tokens` 截断而失分；
- 如果确实需要 thinking，请把 `max_tokens` 调大，避免思考过程把答案挤掉。

在 1M 上下文下，`thinking=true`、`max_tokens=32768` 的复测准确率为 **60.5%**。这些结果对应上述测试配置，不代表所有长上下文任务；模型、注意力配置与推理环境也会影响结果。

> 来源：[#2 维护者复测](https://github.com/XHToken/Spark-X2.5/issues/2#issuecomment-5507918219)及[完整讨论](https://github.com/XHToken/Spark-X2.5/issues/2)。

### 5. 能在 RK3588 上运行吗？NPU 支持确认了吗？

已有社区开发者反馈在 RK3588 上成功运行：

- 硬件：RK3588（4×Cortex-A76 + 4×Cortex-A55，内置 6 TOPS NPU），8GB 内存
- 模型：Spark-X2.5-4B，Q8 量化
- 生成速度：约 **5.9 tokens/s**

这是维护者转述的社区运行反馈；具体推理框架、部署步骤和 NPU 适配细节仍待确认，尚不足以提供可复现的 NPU 部署方案。

> 来源：[#8](https://github.com/XHToken/Spark-X2.5/issues/8)

### 6. 推荐的采样参数是什么？

`temperature=1.0`、`top_p=0.95`、`top_k=-1`。README 中的评测结果均在 **thinking 模式**下取得。

> 来源：[README 评测说明](https://github.com/XHToken/Spark-X2.5#benchmarks)。

### 7. 国内网络怎么下载模型？

除 Hugging Face 外还有多个镜像渠道，按环境选择：

| 渠道 | 适用场景 |
| --- | --- |
| [ModelScope](https://www.modelscope.cn/collections/XHToken/Spark-X25) / [AtomGit](https://ai.atomgit.com/collections/2095030878254981121) | 国内网络 |
| [Modelers](https://modelers.cn/user/XHToken) | 昇腾芯片 |
| [SCNet](https://www.scnet.cn/ui/aihub/models/XHToken/Spark-X2.5-4B) | 海光芯片 |
| [Ollama](https://ollama.com/SparkLLM) / LM Studio | 本地快速运行 |

> 来源：[README 下载链接](https://github.com/XHToken/Spark-X2.5#model-downloads)。

### 8. 推理速度和显存大概什么水平？

社区对 **Spark-X2.5-1.7B BF16** 在 H200（batch=1，TP=1）上的测试结果供参考：

- 1M 上下文的端到端吞吐（含 prefill）：SGLang **30.20 tokens/s**，Transformers **11.84 tokens/s**。
- 对应显存读数：SGLang **63.34 GiB**，Transformers **124.51 GiB**。两者分别用 nvidia-smi 与 torch.cuda.max_memory_allocated 测量，且存在内存池预分配差异，不能直接视为严格同口径的显存节省比例。
- 同一次测试中，4B 模型在 1M 上下文下显存不足（OOM）。

> 社区实测数据，非官方性能指标。来源：[#5](https://github.com/XHToken/Spark-X2.5/issues/5)

---

## English

### 1. vLLM fails to start — `Spark2_5ForCausalLM` not recognized

A stock vLLM image **does not auto-register** the Spark2_5 architecture. Install the Spark plugin **into the same Python environment that runs vLLM**:

```bash
uv pip install vllm-spark2_5-plugin
# or from source
git clone https://github.com/XHToken/Spark-plugin.git
cd ./Spark-plugin && pip install .
```

- Plugin repo: https://github.com/XHToken/Spark-plugin
- PyPI: https://pypi.org/project/vllm-spark2-5-plugin
- On **Ascend**, install with `--no-deps` so the plugin does not overwrite the vLLM-Ascend build already in the image.

> Source: [#6](https://github.com/XHToken/Spark-X2.5/issues/6)

### 2. llama.cpp reports `unknown model architecture: 'spark2_5'`

Upstream PR [ggml-org/llama.cpp#27868](https://github.com/ggml-org/llama.cpp/pull/27868) was merged on 2026-09-06; `Spark2_5ForCausalLM` is natively supported from release [`b10828`](https://github.com/ggml-org/llama.cpp/releases/tag/b10828) onward.

**Upgrade to `b10828` or newer and rebuild** for upstream Spark2_5 architecture support. Backend compatibility, quantized files and runtime behavior still need validation in your environment.

> Source: [#4](https://github.com/XHToken/Spark-X2.5/issues/4)

### 3. How do I fine-tune with LLaMA-Factory?

Spark-X2.5 support is **not merged upstream yet**, so use the official fork:

- Guide: [`examples/torch_spark2_5/Spark2_5_Finetune.md`](https://github.com/XHToken/LlamaFactory/blob/main/examples/torch_spark2_5/Spark2_5_Finetune.md)

> Source: [#7](https://github.com/XHToken/Spark-X2.5/issues/7)

### 4. 1M-token requests succeed, but needle-in-a-haystack accuracy is low

In a maintainer retest of **Spark-X2.5-1.7B** with 200 EN/ZH probes, disabling thinking substantially improved retrieval accuracy:

| Prompt tokens | thinking=true, max_tokens=2048 | thinking=false, max_tokens=2048 |
|---:|---:|---:|
| 32,000 | 59.5% | **98.0%** |
| 320,000 | 68.0% | **96.5%** |
| 1,000,000 | 52.5% | **82.0%** |

For **simple retrieval/extraction** tasks like needle-in-a-haystack:

- **Turn thinking off** — the task needs no extended reasoning, and with thinking on a significant share of answers get truncated by `max_tokens` and score as misses;
- If you do need thinking, raise `max_tokens` so the reasoning does not crowd out the answer.

At 1M context, the retest with `thinking=true` and `max_tokens=32768` scored **60.5%**. These results apply to that test setup, not all long-context tasks; the model, attention configuration and inference environment also matter.

> Source: [maintainer retest in #2](https://github.com/XHToken/Spark-X2.5/issues/2#issuecomment-5507918219) and [full discussion](https://github.com/XHToken/Spark-X2.5/issues/2).

### 5. Can it run on RK3588, and is NPU support confirmed?

A community developer reported running it on RK3588:

- Hardware: RK3588 (4×Cortex-A76 + 4×Cortex-A55, 6 TOPS NPU), 8GB RAM
- Model: Spark-X2.5-4B, Q8 quantization
- Throughput: roughly **5.9 tokens/s**

This is a community report relayed by a maintainer. The inference framework, deployment steps and NPU adaptation details remain unconfirmed; a reproducible NPU deployment procedure is not yet available.

> Source: [#8](https://github.com/XHToken/Spark-X2.5/issues/8)

### 6. What sampling parameters are recommended?

`temperature=1.0`, `top_p=0.95`, `top_k=-1`. All benchmark numbers in the README were produced in **thinking mode**.

> Source: [README evaluation notes](https://github.com/XHToken/Spark-X2.5#benchmarks).

### 7. Where can I download the models from China?

Besides Hugging Face, pick the mirror that matches your environment:

| Channel | Best for |
| --- | --- |
| [ModelScope](https://www.modelscope.cn/collections/XHToken/Spark-X25) / [AtomGit](https://ai.atomgit.com/collections/2095030878254981121) | Users in China |
| [Modelers](https://modelers.cn/user/XHToken) | Ascend chips |
| [SCNet](https://www.scnet.cn/ui/aihub/models/XHToken/Spark-X2.5-4B) | Hygon chips |
| [Ollama](https://ollama.com/SparkLLM) / LM Studio | Running locally |

> Source: [README download links](https://github.com/XHToken/Spark-X2.5#model-downloads).

### 8. What throughput and memory should I expect?

Community results for **Spark-X2.5-1.7B BF16** on an H200 (batch=1, TP=1), for reference:

- At 1M context, end-to-end throughput (including prefill) was **30.20 tokens/s** for SGLang and **11.84 tokens/s** for Transformers.
- The corresponding memory readings were **63.34 GiB** and **124.51 GiB**. SGLang was measured with `nvidia-smi`, while Transformers used `torch.cuda.max_memory_allocated`; the metrics and memory-pool preallocation differ, so these are not strictly comparable memory-saving ratios.
- In the same test, the 4B model ran out of memory at 1M context.

> Community-measured, not an official performance claim. Source: [#5](https://github.com/XHToken/Spark-X2.5/issues/5)

---

如果问题尚未覆盖，请[提交新 issue](https://github.com/XHToken/Spark-X2.5/issues/new)，附上硬件、推理框架及版本、模型及量化方式、复现步骤和完整报错。

If your question is not covered, please [open a new issue](https://github.com/XHToken/Spark-X2.5/issues/new) with your hardware, inference framework and version, model variant and quantization, reproduction steps and full error output.
