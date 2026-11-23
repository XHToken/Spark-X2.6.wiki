# Spark FAQ

Current guidance for **Spark-X2.6-4B and Spark-X2.6-1.7B**. [Spark-X2.5 historical FAQ](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5) · [Mobile apps](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps) · [Wiki home](https://github.com/XHToken/Spark-X2.6/wiki)

[English](#english) · [中文](#中文)

## English

- [Model capabilities](#model-capabilities)
- [Local runtimes](#local-runtimes)
- [DSpark](#dspark)
- [Task completion](#task-completion)
- [Fine-tuning](#fine-tuning)

### Model capabilities

Spark-X2.6-4B and 1.7B support text generation, coding, tool calling and agentic tasks, including on-device applications. For screenshots and image-based documents, connect an OCR or vision component and pass its text output to Spark.

See the [model introduction](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#introduction), [4B model card](https://huggingface.co/XHToken/Spark-X2.6-4B) and [1.7B model card](https://huggingface.co/XHToken/Spark-X2.6-1.7B).

### Local runtimes

Start with the [official downloads](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#model-downloads) and [quick start](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#quickstart). Select the model size, quantization and file format supported by the chosen runtime.

Apple Silicon users can start with [Spark-MLX-LLM](https://github.com/XHToken/Spark-MLX-LLM), which provides local generation, chat and an OpenAI-compatible server. [Mobile Apps](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps) collects phone-app examples. For troubleshooting, record available RAM/VRAM, model precision, runtime version, context length and concurrency; account for model weights, runtime and context memory.

### DSpark

The [Spark-X2.6-4B DSpark model](https://huggingface.co/XHToken/Spark-X2.6-4B-DSpark-GGUF) is a 624M-parameter BF16 draft model paired with a Spark-X2.6-4B target. It proposes tokens for the target model to verify. Use the target and draft together with the runtime branch and commands documented in the model card.

The published BF16 mean speedups are 2.14× on RTX 4090 / llama.cpp and 2.50× on M5 Pro / MLX. The 2.94× maximum was measured on MATH500 with BF16 on M5 Pro; the 532 tok/s peak used GSM8K with a Q4_K_M target on RTX 4090. Compare DSpark on and off using the same task, target quantization, context and device.

### Task completion

Check that the final answer was delivered, the tool result was used correctly, and the output satisfies the application's rules. Retain the final output and stop reason, choose an appropriate thinking budget, and validate important calculations or decisions in application code.

Spark-X2.5 community examples document [tool-use behavior](https://huggingface.co/XHToken/Spark-X2.5-4B/discussions/19) and [structured decisions](https://huggingface.co/XHToken/Spark-X2.5-1.7B/discussions/4). Their recorded model version identifies the scope of those experiments.

### Fine-tuning

The [Spark-X2.6 README](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#fine-tuning) recommends [XHToken/LlamaFactory](https://github.com/XHToken/LlamaFactory) for fine-tuning. To start with your own data:

1. Select the exact Spark-X2.6 checkpoint and record its revision.
2. Follow the framework's model-adapter and dataset-format instructions, and record the framework commit and training configuration.
3. Validate a small training run before increasing the dataset size. Keep the training logs and an evaluation set to compare the resulting model.

The [historical X2.5 fine-tuning answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#3-how-do-i-fine-tune-with-llama-factory) retains its original guide and discussion.

<details>
<summary>Historical Spark-X2.5 question links</summary>

### 1. vLLM fails to start — `Spark2_5ForCausalLM` not recognized

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#1-vllm-fails-to-start--spark2_5forcausallm-not-recognized).

### 2. llama.cpp reports `unknown model architecture: 'spark2_5'`

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#2-llamacpp-reports-unknown-model-architecture-spark2_5).

### 3. How do I fine-tune with LLaMA-Factory?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#3-how-do-i-fine-tune-with-llama-factory).

### 4. 1M-token requests succeed, but needle-in-a-haystack accuracy is low

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#4-1m-token-requests-succeed-but-needle-in-a-haystack-accuracy-is-low).

### 5. Can it run on RK3588, and is NPU support confirmed?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#5-can-it-run-on-rk3588-and-is-npu-support-confirmed).

### 6. What sampling parameters are recommended?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#6-what-sampling-parameters-are-recommended).

### 7. Where can I download the models from China?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#7-where-can-i-download-the-models-from-china).

### 8. What throughput and memory should I expect?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#8-what-throughput-and-memory-should-i-expect).

### 9. How do I run it directly with Ollama, LM Studio, Unsloth or a phone app?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#9-how-do-i-run-it-directly-with-ollama-lm-studio-unsloth-or-a-phone-app).

### 10. VRAM or RAM is limited. Which version should I use? Is the file size the memory I need?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#10-vram-or-ram-is-limited-which-version-should-i-use-is-the-file-size-the-memory-i-need).

### 11. How much context can I run with 16 GB of VRAM?

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#11-how-much-context-can-i-run-with-16-gb-of-vram).

### 12. A tool-calling agent such as OpenClaw says the model does not support tools

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#12-a-tool-calling-agent-such-as-openclaw-says-the-model-does-not-support-tools).

### 13. In everyday chat, thinking mode sometimes loops, questioning itself repeatedly

[Read the historical answer](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#13-in-everyday-chat-thinking-mode-sometimes-loops-questioning-itself-repeatedly).

</details>


---

## 中文

当前内容适用于 **Spark-X2.6-4B 与 Spark-X2.6-1.7B**。[Spark-X2.5 历史 FAQ](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5) · [手机应用案例](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps)

- [模型能力与输入](#模型能力与输入)
- [本地运行](#本地运行)
- [DSpark 配置与加速](#dspark-配置与加速)
- [任务完成检查](#任务完成检查)
- [自有数据微调](#自有数据微调)

### 模型能力与输入

Spark-X2.6-4B 和 1.7B 面向文本生成、代码、工具调用与 Agent 任务，支持端侧应用。处理截图或图像型文档时，在应用中接入 OCR 或视觉组件，再将提取的文本交给 Spark。

参见[模型介绍](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#introduction)、[4B 模型卡](https://huggingface.co/XHToken/Spark-X2.6-4B)和 [1.7B 模型卡](https://huggingface.co/XHToken/Spark-X2.6-1.7B)。

### 本地运行

从[官方下载](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#model-downloads)和[快速开始](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#quickstart)选择模型规模、量化方式与运行时支持的文件格式。

Apple Silicon 用户可从 [Spark-MLX-LLM](https://github.com/XHToken/Spark-MLX-LLM) 开始，它提供本地生成、交互聊天与 OpenAI 兼容服务；[手机应用案例](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps)集中介绍移动端入口。排查运行问题时，记录可用内存/显存、模型精度、运行时版本、上下文长度和并发数，并考虑模型权重、运行时及上下文的内存开销。

### DSpark 配置与加速

[Spark-X2.6-4B DSpark](https://huggingface.co/XHToken/Spark-X2.6-4B-DSpark-GGUF) 是与 Spark-X2.6-4B 目标模型配合的 624M 参数 BF16 草稿模型，负责提出 token，再由目标模型验证。请同时使用目标模型、草稿模型，以及模型卡规定的运行时分支和命令。

已公布的 BF16 平均加速为 RTX 4090 / llama.cpp 上的 2.14×、M5 Pro / MLX 上的 2.50×。最高 2.94× 来自 M5 Pro 上的 BF16 MATH500 测试，532 tok/s 峰值使用 RTX 4090 上的 Q4_K_M 目标模型和 GSM8K。对比启用前后效果时，固定任务、目标模型量化、上下文与设备。

### 任务完成检查

检查最终答案是否交付、工具结果是否正确使用，以及输出是否满足应用规则。保留最终输出与停止原因，选择合适的思考预算，并通过应用代码校验关键计算或决策。

Spark-X2.5 的社区案例记录了[工具调用行为](https://huggingface.co/XHToken/Spark-X2.5-4B/discussions/19)和[结构化决策](https://huggingface.co/XHToken/Spark-X2.5-1.7B/discussions/4)，其模型版本说明了对应实验的适用范围。

### 自有数据微调

[Spark-X2.6 README](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#fine-tuning) 推荐使用 [XHToken/LlamaFactory](https://github.com/XHToken/LlamaFactory) 进行微调。使用自有数据时：

1. 选定具体的 Spark-X2.6 模型，并记录 revision。
2. 按训练框架的模型适配与数据格式说明准备数据，记录框架提交和训练配置。
3. 先验证一轮小样本训练，再增加数据量；保留训练日志和评估集，比较微调后的模型表现。

[X2.5 历史微调问答](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#3-%E6%80%8E%E4%B9%88%E7%94%A8-llama-factory-%E5%BE%AE%E8%B0%83)保留了原有指南和讨论来源。

<details>
<summary>Spark-X2.5 历史问题入口</summary>

### 1. vLLM 启动失败，提示不认识 `Spark2_5ForCausalLM`

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#1-vllm-%E5%90%AF%E5%8A%A8%E5%A4%B1%E8%B4%A5%E6%8F%90%E7%A4%BA%E4%B8%8D%E8%AE%A4%E8%AF%86-spark2_5forcausallm)。

### 2. llama.cpp 报 `unknown model architecture: 'spark2_5'`

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#2-llamacpp-%E6%8A%A5-unknown-model-architecture-spark2_5)。

### 3. 怎么用 LLaMA-Factory 微调？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#3-%E6%80%8E%E4%B9%88%E7%94%A8-llama-factory-%E5%BE%AE%E8%B0%83)。

### 4. 1M 上下文能跑通，但"大海捞针"检索准确率很低？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#4-1m-%E4%B8%8A%E4%B8%8B%E6%96%87%E8%83%BD%E8%B7%91%E9%80%9A%E4%BD%86%E5%A4%A7%E6%B5%B7%E6%8D%9E%E9%92%88%E6%A3%80%E7%B4%A2%E5%87%86%E7%A1%AE%E7%8E%87%E5%BE%88%E4%BD%8E)。

### 5. 能在 RK3588 上运行吗？NPU 支持确认了吗？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#5-%E8%83%BD%E5%9C%A8-rk3588-%E4%B8%8A%E8%BF%90%E8%A1%8C%E5%90%97npu-%E6%94%AF%E6%8C%81%E7%A1%AE%E8%AE%A4%E4%BA%86%E5%90%97)。

### 6. 推荐的采样参数是什么？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#6-%E6%8E%A8%E8%8D%90%E7%9A%84%E9%87%87%E6%A0%B7%E5%8F%82%E6%95%B0%E6%98%AF%E4%BB%80%E4%B9%88)。

### 7. 国内网络怎么下载模型？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#7-%E5%9B%BD%E5%86%85%E7%BD%91%E7%BB%9C%E6%80%8E%E4%B9%88%E4%B8%8B%E8%BD%BD%E6%A8%A1%E5%9E%8B)。

### 8. 推理速度和显存大概什么水平？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#8-%E6%8E%A8%E7%90%86%E9%80%9F%E5%BA%A6%E5%92%8C%E6%98%BE%E5%AD%98%E5%A4%A7%E6%A6%82%E4%BB%80%E4%B9%88%E6%B0%B4%E5%B9%B3)。

### 9. 怎么用 Ollama、LM Studio、Unsloth 或手机 App 直接运行？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#9-%E6%80%8E%E4%B9%88%E7%94%A8-ollamalm-studiounsloth-%E6%88%96%E6%89%8B%E6%9C%BA-app-%E7%9B%B4%E6%8E%A5%E8%BF%90%E8%A1%8C)。

### 10. 显存 / 内存有限，该选哪个版本？模型文件大小就是需要的显存吗？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#10-%E6%98%BE%E5%AD%98--%E5%86%85%E5%AD%98%E6%9C%89%E9%99%90%E8%AF%A5%E9%80%89%E5%93%AA%E4%B8%AA%E7%89%88%E6%9C%AC%E6%A8%A1%E5%9E%8B%E6%96%87%E4%BB%B6%E5%A4%A7%E5%B0%8F%E5%B0%B1%E6%98%AF%E9%9C%80%E8%A6%81%E7%9A%84%E6%98%BE%E5%AD%98%E5%90%97)。

### 11. 16 GB 显存大约能跑多长的上下文？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#11-16-gb-%E6%98%BE%E5%AD%98%E5%A4%A7%E7%BA%A6%E8%83%BD%E8%B7%91%E5%A4%9A%E9%95%BF%E7%9A%84%E4%B8%8A%E4%B8%8B%E6%96%87)。

### 12. 接入 OpenClaw 等需要工具调用的 Agent 时，提示模型不支持 tools？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#12-%E6%8E%A5%E5%85%A5-openclaw-%E7%AD%89%E9%9C%80%E8%A6%81%E5%B7%A5%E5%85%B7%E8%B0%83%E7%94%A8%E7%9A%84-agent-%E6%97%B6%E6%8F%90%E7%A4%BA%E6%A8%A1%E5%9E%8B%E4%B8%8D%E6%94%AF%E6%8C%81-tools)。

### 13. 日常对话时 thinking 会反复自问、陷入循环？

[查看历史答案](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5#13-%E6%97%A5%E5%B8%B8%E5%AF%B9%E8%AF%9D%E6%97%B6-thinking-%E4%BC%9A%E5%8F%8D%E5%A4%8D%E8%87%AA%E9%97%AE%E9%99%B7%E5%85%A5%E5%BE%AA%E7%8E%AF)。

</details>
