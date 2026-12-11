# Thinking and output budgets

Start with **thinking Off** for short extraction or a fixed schema. Leave room for both reasoning and the visible answer when thinking is enabled, and record the final-answer field separately from reasoning. If a response stops at the output limit and has no final answer, retry with Off for simple extraction, or use Low and a separately supported reasoning budget for harder tasks.

| Runtime | How to select thinking | What to inspect |
| --- | --- | --- |
| llama-server with the publisher Jinja template | Send `chat_template_kwargs.enable_thinking: false` for Off. For Low or High, enable thinking and set `reasoning_effort` in `chat_template_kwargs`. | Check `finish_reason`, `message.content` and the runtime's own reasoning-budget support. `max_tokens` is the total generated-token ceiling. |
| LM Studio | Use the [SparkLLM model definition](https://lmstudio.ai/sparkllm/spark-x2.6-4b-reasoning); select Off or a supported effort in the client. For the native API, consult the request and answer fields in the [budget guide][guide]. | Record the client/runtime versions, selected mode and the visible message. |
| vLLM and Ollama | Use the deployed version's documented thinking controls and log the applied template or parser settings. | Capture reasoning and final text separately where the API exposes them. Include runtime, template, output cap and stop condition when reporting a failure. |

[Full runtime guide][guide] · [Known subagent issues](Subagent-Known-Issues) · [HF budget FAQ][faq]

## 中文

短文本提取和固定字段填写先用关闭思考。开启思考时给最终正文预留生成空间，并分别检查思考和可见回答。生成触顶且正文为空时，简单任务改为关闭思考再试；复杂任务可试低思考，并仅在运行时确实支持时设置独立思考上限。

llama-server 用官方 Jinja 模板时，关闭思考设置 `chat_template_kwargs.enable_thinking: false`。低／高思考模式在同一对象里设置 `reasoning_effort`，并检查 `finish_reason` 与 `message.content`。LM Studio 可用上面的 SparkLLM 定义选择档位。提交 vLLM 或 Ollama 失败样例时，请同时记录版本、模板、生成上限及停止原因。

[运行时配置与复现][guide] · [子任务已知问题](Subagent-Known-Issues)

[guide]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/blob/main/THINKING-BUDGET.md
[faq]: https://huggingface.co/XHToken/Spark-X2.6-4B-GGUF/discussions/15
