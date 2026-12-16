# Spark FAQ

Current guidance for **Spark-X2.6-4B and Spark-X2.6-1.7B**. [Spark-X2.5 historical FAQ](https://github.com/XHToken/Spark-X2.6/wiki/FAQ-X2.5) · [Mobile apps](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps) · [Wiki home](https://github.com/XHToken/Spark-X2.6/wiki)

[English](#english) · [中文](#中文)

## English

- [Model capabilities](#model-capabilities)
- [Local runtimes](#local-runtimes)
- [DSpark](#dspark)
- [Task completion](#task-completion)
- [Structured extraction with Spark-X2.6-4B](#structured-extraction-with-spark-x26-4b)
- [Fine-tuning](#fine-tuning)

### Model capabilities

Spark-X2.6-4B and 1.7B support text generation, coding, tool calling and agentic tasks, including on-device applications. For screenshots and image-based documents, connect an OCR or vision component and pass its text output to Spark.

See the [model introduction](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#introduction), [4B model card](https://huggingface.co/XHToken/Spark-X2.6-4B) and [1.7B model card](https://huggingface.co/XHToken/Spark-X2.6-1.7B).

### Local runtimes

**How do I select Low or High in LM Studio?** Install the [SparkLLM model definition](https://lmstudio.ai/sparkllm/spark-x2.6-4b-reasoning) with `lms get sparkllm/spark-x2.6-4b-reasoning`. In a new chat select **Spark X2.6 4B Reasoning**. Switch **Think** off for a direct answer, or turn it on and click **High Reasoning** to choose **Low** or **High** (default). On Windows with LM Studio 0.4.29, Low stayed selected after visiting Library and reopening the same chat. The base GGUF entry exposed only Off/On. [Direct-import issue](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2693)

Start with the [official downloads](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#model-downloads) and [quick start](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#quickstart). Select the model size, quantization and file format supported by the chosen runtime.

Apple Silicon users can start with [Spark-MLX-LLM](https://github.com/XHToken/Spark-MLX-LLM), which provides local generation, chat and an OpenAI-compatible server. [Mobile Apps](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps) collects phone-app examples. For troubleshooting, record available RAM/VRAM, model precision, runtime version, context length and concurrency; account for model weights, runtime and context memory.

#### Why does WorkBuddy connect to Ollama but stall on a prompt?

1. Run `ollama --version`, then `ollama list` and `ollama run <model-id>`. Use the exact installed name. The [official Ollama model](https://ollama.com/SparkLLM/Spark-X2.6-4B) includes a `q4_k_m` tag.
2. Send a short, non-streaming text prompt to `http://127.0.0.1:11434/v1/chat/completions` and check HTTP status and `choices[0].message.content`. For a client on the same machine, use `http://127.0.0.1:11434/v1` as its OpenAI-compatible base URL. If the client demands a key for the local server, `ollama` is a placeholder. [Ollama's local API examples](https://docs.ollama.com/api/openai-compatibility#local-server-usage)
3. In WorkBuddy, start a fresh chat and test the same prompt with tool calling disabled. If it works, re-enable tools separately and test with one small tool definition. In a December community case with Spark-X2.6-4B Q4_K_M, the direct endpoint returned HTTP 200 and the user recovered basic WorkBuddy chat by disabling tool calling. Tool-enabled performance and compatibility can vary by client and runtime version.
4. If it still stalls, collect the Ollama and WorkBuddy versions, the quantization, the exact model name, `ollama ps`, and the matching server-log lines. On Windows, the log is typically `%LOCALAPPDATA%\Ollama\server.log`. [Ollama troubleshooting](https://docs.ollama.com/troubleshooting)

For two GPUs, compare `ollama ps` and GPU utilization during an actual request. Ollama ordinarily keeps a model on one GPU when it fits. Benchmark prompt and generation speeds before changing GPU placement. [Ollama GPU scheduling](https://docs.ollama.com/faq#how-does-ollama-load-models-on-multiple-gpus)

### DSpark

The [Spark-X2.6-4B DSpark model](https://huggingface.co/XHToken/Spark-X2.6-4B-DSpark-GGUF) is a 624M-parameter BF16 draft model paired with a Spark-X2.6-4B target. It proposes tokens for the target model to verify. Use the target and draft together with the runtime branch and commands documented in the model card.

The published BF16 mean speedups are 2.14× on RTX 4090 / llama.cpp and 2.50× on M5 Pro / MLX. The 2.94× maximum was measured on MATH500 with BF16 on M5 Pro; the 532 tok/s peak used GSM8K with a Q4_K_M target on RTX 4090. Compare DSpark on and off using the same task, target quantization, context and device.

### Task completion

Check that the final answer was delivered, the tool result was used correctly, and the output satisfies the application's rules. Retain the final output and stop reason, choose an appropriate thinking budget, and validate important calculations or decisions in application code.

Spark-X2.5 community examples document [tool-use behavior](https://huggingface.co/XHToken/Spark-X2.5-4B/discussions/19) and [structured decisions](https://huggingface.co/XHToken/Spark-X2.5-1.7B/discussions/4). Their recorded model version identifies the scope of those experiments.

### Structured extraction with Spark-X2.6-4B

#### Why did a successful request return an empty JSON response?

Check the stop reason alongside the final content and the reasoning field. One Ollama run returned `done_reason="length"`, an empty `message.content`, and generated text in `message.thinking`. The model spent its generation budget on reasoning before it could write the answer. With `think: false`, the author obtained valid JSON and reported 37.8 seconds for the run, down from 98 seconds. On an OpenAI-compatible endpoint, inspect `choices[0].finish_reason` and the fields in `choices[0].message`. [EvidenceFirst, entry #65](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/65)

Record empty content as a generation failure. A complete object such as `{"amount": null}` can be a successful extraction when the source omits the amount. For a partial object that stopped on length, check the output cap and number of fields. For an apparently complete object that fails to parse, check for Markdown fences or surrounding text.

#### Which setting should I use to extract fields from a document?

For a first pass that copies stated values, start with thinking disabled. Define the expected types and how to represent missing values. In Crossfoot, a 20-field extraction with thinking enabled used 5,120 tokens in 441.4 seconds and produced zero characters of final JSON. The author used thinking off for extraction and low-effort thinking for a separate check of three or four disputed roles. [Crossfoot, entry #57](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/57)

| Chat endpoint | JSON request settings |
| --- | --- |
| llama-server, OpenAI-compatible endpoint with a Spark template that supports the switch | Set `"chat_template_kwargs": {"enable_thinking": false}` at the top level. Set the output cap with `max_tokens`. |
| Ollama native chat | Set `"think": false` at the top level. Entry #65 also used `"format": "json"` and set the output cap in `options.num_predict`. |

In a Python dictionary, use `False`. When changing runtime or template, send the same input with each setting and compare the raw responses. [llama-server example #40](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/40) · [Ollama example #65](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/65)

#### Will lower reasoning effort or a larger cap fix truncation?

RumorAudit reported that the reasoning segment stayed open in four high-effort trials and two low-effort trials. A further low-effort run on case C10 also ended inside reasoning with a 2,048-token cap and temperature 0.6. For a mixed task, extract the source evidence first and send conflicting items for a separate review. To compare thinking modes, hold the input, template, sampling settings and output cap fixed. [RumorAudit, entry #50](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/50)

#### How do I check that valid JSON contains the right answer?

Track parsing, field correctness and the final decision separately. In RumorAudit’s final round, all ten responses parsed, the model reached the correct decision on nine, and a deterministic audit rule corrected the remaining decision. Another entry extracted the right date but omitted the responsible party and returned quotations with the wrong type. Check the actor, action, value, unit and cited source passage together. [RumorAudit #50](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/50) · [Library calendar #53](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/53)

#### A controlled test with two invoices

Four CPU runs used the official Q4_K_M GGUF (revision `9d716770ac7477776de5f891f70cdf98b003a5cd`), llama-server 0.7.0-dev, the GGUF chat template, temperature 0 and seed 42. Each prompt included invoice A for 18 USD and asked for invoice B’s numeric amount or `null` if missing. Each input was run twice with a deliberately short 16-token cap.

| Invoice B in the source | Thinking disabled | Thinking enabled |
| --- | --- | --- |
| 31 EUR | `{"amount": 31}` · 8 tokens · stop | Empty final content · 16 tokens · length |
| amount pending | `{"amount": null}` · 6 tokens · stop | Empty final content · 16 tokens · length |

Both capped responses contained reasoning text. Choose the application’s output cap according to the fields and quotation lengths it must deliver. An earlier 64-token trial with thinking enabled reached the 300-second client timeout and yielded no complete response.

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
- [Spark-X2.6-4B 结构化提取](#spark-x26-4b-结构化提取)
- [自有数据微调](#自有数据微调)

### 模型能力与输入

Spark-X2.6-4B 和 1.7B 面向文本生成、代码、工具调用与 Agent 任务，支持端侧应用。处理截图或图像型文档时，在应用中接入 OCR 或视觉组件，再将提取的文本交给 Spark。

参见[模型介绍](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#introduction)、[4B 模型卡](https://huggingface.co/XHToken/Spark-X2.6-4B)和 [1.7B 模型卡](https://huggingface.co/XHToken/Spark-X2.6-1.7B)。

### 本地运行

**LM Studio 里怎么选 Low 或 High？** 运行 `lms get sparkllm/spark-x2.6-4b-reasoning` 安装 [SparkLLM 模型配置](https://lmstudio.ai/sparkllm/spark-x2.6-4b-reasoning)，在新聊天中选择 **Spark X2.6 4B Reasoning**。关闭 **Think** 即为 Off；开启后，点击 **High Reasoning** 可选择 **Low** 或 **High**，默认 High。Windows 版 LM Studio 0.4.29 实测中，选 Low 后切到 Library，再回到同一聊天仍保留 Low。直接选择基础 GGUF 条目时只显示思考开关。[上游跟踪问题](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2693)

从[官方下载](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#model-downloads)和[快速开始](https://github.com/XHToken/Spark-X2.6/blob/X2.6/README.md#quickstart)选择模型规模、量化方式与运行时支持的文件格式。

Apple Silicon 用户可从 [Spark-MLX-LLM](https://github.com/XHToken/Spark-MLX-LLM) 开始，它提供本地生成、交互聊天与 OpenAI 兼容服务；[手机应用案例](https://github.com/XHToken/Spark-X2.6/wiki/Mobile-Apps)集中介绍移动端入口。排查运行问题时，记录可用内存/显存、模型精度、运行时版本、上下文长度和并发数，并考虑模型权重、运行时及上下文的内存开销。

#### WorkBuddy 能连接 Ollama，为什么发问一直等？

1. 先记录 `ollama --version`，通过 `ollama list` 找到完整模型名，再用 `ollama run <模型名>` 测试。需要核对手动导入时，可对照[官方 Ollama 模型](https://ollama.com/SparkLLM/Spark-X2.6-4B)的 `q4_k_m` 标签。
2. 向 `http://127.0.0.1:11434/v1/chat/completions` 发送一条短文本的非流式请求，查看 HTTP 状态和 `choices[0].message.content`。WorkBuddy 与 Ollama 在同一台机器时，OpenAI 兼容 Base URL 可填 `http://127.0.0.1:11434/v1`。客户端要求填写密钥时，可用 `ollama` 作本地占位值。[Ollama 本地接口示例](https://docs.ollama.com/api/openai-compatibility#local-server-usage)
3. 在 WorkBuddy 新建会话，关闭工具调用后发送同一条短提示。如果恢复，再只启用工具调用，用一个简单工具复测。12 月一例 Spark-X2.6-4B Q4_K_M 群内反馈中，直接请求已返回 HTTP 200，用户关闭工具调用后确认可正常对话。
4. 如仍然卡住，记录 Ollama 和 WorkBuddy 版本、量化规格、完整模型名、`ollama ps` 输出及本次请求对应的服务日志。Windows 日志通常在 `%LOCALAPPDATA%\Ollama\server.log`。[Ollama 排障文档](https://docs.ollama.com/troubleshooting)

双显卡环境可在实际请求期间查看 `ollama ps` 和显卡占用。模型能装入单张显卡时，Ollama 通常会优先放在单卡上。调整分卡前后，用相同输入比较提示处理与生成速度。[Ollama 多显卡调度](https://docs.ollama.com/faq#how-does-ollama-load-models-on-multiple-gpus)

### DSpark 配置与加速

[Spark-X2.6-4B DSpark](https://huggingface.co/XHToken/Spark-X2.6-4B-DSpark-GGUF) 是与 Spark-X2.6-4B 目标模型配合的 624M 参数 BF16 草稿模型，负责提出 token，再由目标模型验证。请同时使用目标模型、草稿模型，以及模型卡规定的运行时分支和命令。

已公布的 BF16 平均加速为 RTX 4090 / llama.cpp 上的 2.14×、M5 Pro / MLX 上的 2.50×。最高 2.94× 来自 M5 Pro 上的 BF16 MATH500 测试，532 tok/s 峰值使用 RTX 4090 上的 Q4_K_M 目标模型和 GSM8K。对比启用前后效果时，固定任务、目标模型量化、上下文与设备。

### 任务完成检查

检查最终答案是否交付、工具结果是否正确使用，以及输出是否满足应用规则。保留最终输出与停止原因，选择合适的思考预算，并通过应用代码校验关键计算或决策。

Spark-X2.5 的社区案例记录了[工具调用行为](https://huggingface.co/XHToken/Spark-X2.5-4B/discussions/19)和[结构化决策](https://huggingface.co/XHToken/Spark-X2.5-1.7B/discussions/4)，其模型版本说明了对应实验的适用范围。

### Spark-X2.6-4B 结构化提取

适用于从已有文本提取金额、日期、引文等字段，并把结果交给程序解析的任务。以下案例来自 [HER Hack-Astron #8](https://github.com/XHToken/Spark-X2.6/issues/32)。

#### 1. 请求成功，为什么 JSON 正文是空的？

先看停止原因，再看生成内容去了哪里。法律文书核验作品的一次 Ollama 运行返回 `done_reason="length"`，`message.content` 长度为 0，生成内容全部在 `message.thinking`。这组信号说明思考用尽了生成预算。作者改用 `think: false` 后收到合法 JSON，报告的单次耗时从 98 秒降到 37.8 秒。[法律文书核验原帖 #65](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/65)

排查时保存原始响应。OpenAI 兼容接口查看 `choices[0].finish_reason`、正文和推理字段，Ollama 查看 `done_reason`、`message.content` 和 `message.thinking`。正文已有半个 JSON 且因长度停止时，检查输出字段数量与生成上限。正文含完整对象却解析失败时，检查代码围栏或附加文字。把空正文记为生成失败，只有模型返回了约定结构且原文确实缺值时，才把相应字段记为 `null`。

#### 2. 哪些提取任务适合先关闭思考？参数写在哪里？

对照原文抄取确定字段时，可以先关闭思考，明确字段、类型和缺失值，再检查输出。Crossfoot 作者在一次 20 字段财报提取中开启思考，441.4 秒后触及 5,120 token 上限，最终 JSON 为 0 字符。作品随后把首轮提取设为关闭思考，只在复核 3–4 个可疑角色时启用低强度思考。[Crossfoot 原帖 #57](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/57)

| 参赛项目使用的接口 | 请求设置 |
| --- | --- |
| llama-server 的 OpenAI 兼容接口，加载支持该开关的 Spark 聊天模板 | 在请求体顶层传 `"chat_template_kwargs": {"enable_thinking": false}`。输出上限用 `max_tokens`。 |
| Ollama 原生聊天接口 | 在请求体顶层传 `"think": false`。#65 同时设置 `"format": "json"`，生成上限放在 `options.num_predict`。 |

上表中的 `false` 是 HTTP JSON 写法，Python 字典中写 `False`。换运行时或模板后，用同一条输入实际切换一次开关，查看原始响应和停止原因。[llama-server 案例 #40](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/40) · [Ollama 案例 #65](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/65)

#### 3. 调低思考强度或提高 token 上限就够了吗？

传闻核验作品报告，默认高强度的 4 个样例和显式低强度的 2 个样例均未闭合思考段。另一次 C10 恢复实验把生成上限调到 2,048、温度调到 0.6，仍在思考段截断。这些试验支持先按任务拆分预算。首轮只提取原文证据，再把有冲突的条目交给单独的复核请求。需要比较模式时，固定输入、模板、采样参数和生成上限，只切换思考开关。[传闻核验原帖 #50](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/50)

#### 4. 返回合法 JSON 后，怎样判断提取成功？

分别统计能解析的响应、字段与原文相符的响应，以及最终业务判定正确的响应。#50 最终轮的 10 个样例全部返回合法 JSON，模型自身判对 9 个，确定性审计器纠正了 1 个顶层结论，最终系统判对 10 个。公告期限案例还出现过日期正确、责任主体留空、引文类型错误的输出。实际验收应同时检查字段类型、主体与动作、值与单位，以及引文能否在指定原文位置找到。[传闻核验 #50](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/50) · [公告期限 #53](https://huggingface.co/XHToken/Spark-X2.6-4B/discussions/53)


#### 本机对照：相同预算下能否交付一个金额字段？

使用官方 Spark-X2.6-4B-Q4_K_M.gguf（模型修订 9d716770ac7477776de5f891f70cdf98b003a5cd），在 WSL CPU 上运行 llama-server 0.7.0-dev，启用 GGUF 聊天模板。两个合成输入都包含发票 A 的干扰金额，任务只取发票 B。每个输入各跑两次，温度 0、seed 42、生成上限 16，只切换 enable_thinking。

| 发票 B 原文 | 关闭思考时的正文 | 开启思考时的正文 |
| --- | --- | --- |
| 31 EUR | `{"amount": 31}`，正常停止 | 空，因长度停止 |
| amount pending | `{"amount": null}`，正常停止 | 空，因长度停止 |

开启思考的两次请求均产生推理文本，均用满 16 个生成 token。关闭思考时，两次请求都交付了与原文一致的字段。16 是为观察预算竞争而设的短上限，实际应用应按字段数和引文长度选择预算。此前另一次 64-token 试跑在开启思考时触发客户端 300 秒超时，未收到完整响应，未计入表中。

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
