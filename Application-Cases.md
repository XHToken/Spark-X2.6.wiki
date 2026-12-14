# Spark Application Cases

[中文](#中文) · [Mobile Apps](Mobile-Apps) · [Community report](https://spark-x25-community-report.vercel.app/#enterprise-adoption)

Explore where Spark-X2.6 and Spark-X2.5 appear in released products, model distributions, community notebooks, and published technical evaluations. This index includes all 17 entries from the community report’s enterprise and commercial product section, which lists evidence through December 13, 2026. Each entry identifies the model and the type of evidence available.

## Inference platforms and model distribution

| Product | Spark model | Integration and evidence |
|---|---|---|
| <!-- spark-case:searchblox --> **SearchBlox SearchAI Inference Server** | X2.6 and X2.5, 4B and 1.7B | The X2.6 catalog lists downloads, tool calling, and configurable thinking, with 8 GB and 4 GB RAM guidance for the respective sizes. The server exposes an OpenAI-compatible API for local or private-network inference. In an earlier X2.5 support-workflow example, Qwen classifies the request and Spark writes the reply. SearchBlox’s published CPU speed figures apply to X2.5 Q4_K_M. [Model catalog](https://inference-server.searchblox.com/models.html) · [Workflow example](https://inference-server.searchblox.com/blog/jev-score-then-generate.html) · [X2.5 CPU tests](https://inference-server.searchblox.com/blog/spark-x25-fast-cpu-inference.html) |
| <!-- spark-case:flashhub --> **FlashHub / FlashRT / FlashCLI** | X2.6-4B | FlashHub packages the model as `xym/spark_x26_4b` for local GPU inference and OpenAI-compatible serving via FlashCLI. In the vendor’s single-request test at 256k context, an RTX 3060 12 GB recorded 154.9 s to first token and 57.4 tokens/s during decoding. The Hugging Face BF16 baseline ran out of memory at that context length. [Package](https://flashhub.top/repositories/37) · [Vendor test and package metadata](https://flashhub-api.aodianyun.com/api/v1/repositories/37) |
| <!-- spark-case:xinference --> **Xinference / Xorbits** | X2.5, 1.7B and 4B | Xinference v3.5.0 added built-in support. Its model documentation gives the model IDs and launch configuration for both sizes. [Release notes](https://xinference.co/release_notes/v3.5.0.html) · [Deployment documentation](https://inference.readthedocs.io/en/latest/models/builtin/llm/spark-x2.5.html) |

## Desktop applications

| Product | Spark model | Integration and evidence |
|---|---|---|
| <!-- spark-case:hedy-ai-desktop --> **Hedy AI** | X2.6-4B | Hedy added Spark as a selectable local model for Mac and Windows in the 3.15 series. Local processing supports meeting summaries, detailed notes, chat replies, and in-session suggestions. [3.15 announcement](https://www.hedy.ai/post/hedy-3-15-whats-new/) · [Local AI processing guide](https://www.hedy.ai/help/local-ai-processing/) |
| <!-- spark-case:eaon-desktop --> **Eaon Desktop** | X2.6-4B GGUF | Eaon lists Spark first among its recommended local models. Its catalog recommends Q4_K_M from 8 GB RAM and Q8_0 from 16 GB, and the chat UI offers off, low, and high reasoning settings. The maintainer tested tool calling and the off and high settings on a Mac with Q4_K_M and the bundled `llama-server`. [Merged integration and Mac test](https://github.com/eaonlabs/eaon-desktop/pull/51) · [Pinned model catalog](https://github.com/eaonlabs/eaon-desktop/blob/a83d4fb98f9fb71cebc7562969b7ddc84ee35a13/src/main/modelLibrary/catalog.ts) |
| <!-- spark-case:your-own-ai-desktop --> **Your Own AI** | X2.6-4B | Flowsta added Spark to the local model catalog in v0.9.5. The download is about 3.5 GB and the catalog recommends 8 GB of system memory. In the offline demo, Your Own AI retrieved an earlier chat and Spark recalled two Porto travel preferences. On an RTX 4060 Ti with 8 GB of VRAM, the app displayed 69.5 generated tokens/s for that 29-token reply. [v0.9.5 release](https://github.com/WeAreFlowsta/Your-Own-AI/releases/tag/v0.9.5) · [Developer demo](https://x.com/YourOwnAI/status/2131131998412616167) · [GPU details](https://x.com/SparkLLM/status/2131233600750473677) |

## Mobile applications

[Mobile Apps](Mobile-Apps) has screenshots, store links, and device requirements. These seven entries also appear in the community report.

| App | Spark model | Public evidence |
|---|---|---|
| <!-- spark-case:pocketpal --> [PocketPal AI](Mobile-Apps#pocketpal-ai) | X2.6 4B and 1.7B. Earlier X2.5 4B and 1.7B Q4_K_M | XHToken announced X2.6 as the default on November 5, 2026. PocketPal lists both sizes for eligible Android and iOS device tiers. An earlier workstation web-search evaluation used the X2.5 mobile GGUF files. [XHToken announcement](https://huggingface.co/XHToken) · [Pinned X2.6 device rules](https://github.com/a-ghorbani/pocketpal-device-rules/blob/87da0ef2266a19b0e792f931c009ee60483ab29e/README.md#spark-x) · [X2.5 evaluation](https://pocketpal.dev/evals/web-search) |
| <!-- spark-case:local-llm-ios --> [Local LLM: On-Device](Mobile-Apps#local-llm-on-device-tony) | X2.6-4B | App Store v1.3 release notes and the developer’s iPhone Canvas demo, which generates an interactive page from a chat. [App Store](https://apps.apple.com/us/app/local-llm-on-device/id6804004948) · [Developer demo](https://x.com/TonyZ278264/status/2114415748257022091) |
| <!-- spark-case:ai-chat --> [AIでチャット](Mobile-Apps#aiでチャット) | X2.5 and X2.6, 4B and 1.7B | iPhone and iPad compatibility list. The v1.0.21 release added optional DSpark draft models for both X2.6 sizes through experimental DFlash support. [App Store](https://apps.apple.com/jp/app/id6756705802) |
| <!-- spark-case:llamapal --> [LlamaPal](Mobile-Apps#llamapal) | X2.5-4B | The developer showed the model running locally on Android. [Developer demo](https://x.com/vishistvv/status/2116094527522152863) · [Google Play](https://play.google.com/store/apps/details?id=com.vishistv.llamapal) |
| <!-- spark-case:localengine --> [LocalEngine: Think Tank](Mobile-Apps#localengine-think-tank) | X2.6-4B | Historical App Store v0.6.8 notes record the integration. The latest in-app catalog remains unverified. [App Store release history](https://apps.apple.com/be/app/localengine-think-tank/id6779024828) |
| <!-- spark-case:apex --> [LocalAI (Apex Creators)](Mobile-Apps#localai-apex-creators) | X2.6 4B Q4_K_M and 1.7B Q8_0 | The team publishes GGUF files for its Android app and describes in-app model distribution. On-device loading and execution remain unverified. [4B files](https://huggingface.co/weareapexcreators/Spark-X2.6-4B-LocalAI/tree/e6bf8e66e1d34c64a804da73b0dff3a345bde96f) · [1.7B files](https://huggingface.co/weareapexcreators/Spark-X2.6-1.7B-LocalAI/tree/0ff9900971772851e6c5c0d6b425664f4127692f) · [Google Play](https://play.google.com/store/apps/details?id=com.ApexCreator.localaiapp) |
| <!-- spark-case:illaira --> [IllAIra CLM](Mobile-Apps#illaira-clm) | X2.5-4B | The Android beta’s historical v0.1.136 notes record mobile support. The latest in-app catalog remains unverified. [Official download and release history](https://illaira.com/download) |

## Fine-tuning and structured decisions

**Inferentia SL / Rizzo AI Academy.** Rizzo Flow uses LoRA-tuned Spark-X2.5 4B and 1.7B models to turn text into boolean decisions, classifications, and scores. Inferentia publishes the code and model weights and teaches Rizzo Flow in a paid course. The public materials cover the tool and instructional use. [Pinned source](https://github.com/Rizzo-AI-Academy/rizzo-flow/tree/b9ba007ee4d2928bbab5b1d8bfe9009c3696b6de) · [Derived models](https://huggingface.co/rizzoaiacademy/rizzo-flow) · [Course](https://www.rizzoaiacademy.com/) <!-- spark-case:rizzo -->

## Community notebooks

- <!-- spark-case:donvito-notebooks --> **donvito/notebooks** provides two Google Colab notebooks for Spark-X2.6, one for 4B and one for 1.7B. Both target a Colab T4 GPU and demonstrate chat with thinking enabled, a small coding task, and a loop that calls a tool and returns its result to the model. [4B notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb) · [1.7B notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-1.7B-on-device-agent.ipynb)

## Technical evaluations

| Team | Model and task | Published result and test conditions |
|---|---|---|
| <!-- spark-case:gezel --> **Gezel** | X2.6-4B Q4 for office, development, and multi-step agent tasks | The team’s Windows test build passed 97 of 129 runs, including 32/39 office runs and 17/27 complex workflow runs. Median generation speed was 86.45 tokens/s, with the model fully loaded on a 12 GB RTX 5070 Ti Laptop GPU. The test used Gezel native 0.1.63 and llama.cpp. [Scorecard](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) · [Pinned per-run records](https://github.com/bendyline/gezel/tree/816c6266565acae05ba59e4de7c646c2b8eeaf89/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63) |
| <!-- spark-case:autom8ly --> **Autom8ly** | Spark-X2.5-derived Rizzo Flow for local task routing and classification | The team published code and results for 866 synthetic records on an RTX 4060, covering 4B Q8/Q4 and 1.7B Q8. Its overall recommendation went to another model. [Pinned benchmark](https://github.com/Autom8ly/gutcheck-bench/tree/c5afb6c63814601cad54d923b1016ba60d3de991) · [Example 4B Q8 result](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json) |
| <!-- spark-case:hartsy --> **Hartsy / HartsyInference** | X2.6-4B compatibility in a C#/.NET inference engine | Hartsy loaded the official five-shard weights on CPU. The next-token check and a 12-token greedy decode matched its F32 PyTorch reference script. CUDA, Vulkan, quantized weights, and prompts longer than 8,192 tokens remained unverified in the cited snapshot. [Pinned model status](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/MODEL_STATUS_LLM.md) · [Pinned parity checks](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/PARITY_VERIFICATION.md) |

## 中文

本页收录[社区报告企业与商业产品应用板块](https://spark-x25-community-report.vercel.app/#enterprise-adoption)的全部 17 项及社区 Notebook 案例，涵盖 Spark-X2.6 和 Spark-X2.5。企业与商业产品板块的报告证据截至 2026 年 12 月 13 日。

### 推理平台与模型分发

- **SearchBlox SearchAI Inference Server** 提供 Spark-X2.6 4B／1.7B 下载和 OpenAI 兼容接口，支持在本地或私有网络使用工具调用与可控思考。早期 X2.5 客服示例由 Qwen 分类、Spark 生成回复，厂商公开的 CPU 性能也对应 X2.5 Q4_K_M。[模型目录](https://inference-server.searchblox.com/models.html) · [客服工作流](https://inference-server.searchblox.com/blog/jev-score-then-generate.html) · [X2.5 性能](https://inference-server.searchblox.com/blog/spark-x25-fast-cpu-inference.html) <!-- spark-case:searchblox -->
- **FlashHub／FlashRT／FlashCLI** 将 Spark-X2.6-4B 打包为 `xym/spark_x26_4b`，可通过 FlashCLI 运行及启动 OpenAI 兼容服务。厂商在 RTX 3060 12 GB 的 256k 单请求测试中测得首 token 154.9 秒、解码 57.4 token/s，同条件的 Hugging Face BF16 基线显存不足。[模型包](https://flashhub.top/repositories/37) · [厂商测试与元数据](https://flashhub-api.aodianyun.com/api/v1/repositories/37) <!-- spark-case:flashhub -->
- **Xinference／Xorbits** 在 v3.5.0 内置 Spark-X2.5 1.7B／4B，部署文档提供两款模型的 ID 和启动配置。[版本说明](https://xinference.co/release_notes/v3.5.0.html) · [部署文档](https://inference.readthedocs.io/en/latest/models/builtin/llm/spark-x2.5.html) <!-- spark-case:xinference -->

### 桌面应用

- **Hedy AI** 在 3.15 系列的 Mac 和 Windows 版提供 Spark-X2.6-4B 本地模型选项，可处理会议纪要、详细笔记、聊天回复和会中建议。[发布公告](https://www.hedy.ai/post/hedy-3-15-whats-new/) · [本地处理说明](https://www.hedy.ai/help/local-ai-processing/) <!-- spark-case:hedy-ai-desktop -->
- **Eaon Desktop** 将 Spark-X2.6-4B GGUF 列为首选本地推荐模型，8 GB 内存起推荐 Q4_K_M，16 GB 起推荐 Q8_0。对话支持关闭、低、高三档推理强度。维护者在 Mac 上用内置 `llama-server` 和 Q4_K_M 验证了工具调用、关闭思考和高档思考。[合入记录及实测](https://github.com/eaonlabs/eaon-desktop/pull/51) · [固定版本模型目录](https://github.com/eaonlabs/eaon-desktop/blob/a83d4fb98f9fb71cebc7562969b7ddc84ee35a13/src/main/modelLibrary/catalog.ts) <!-- spark-case:eaon-desktop -->
- **Your Own AI** 在 Flowsta 发布的 v0.9.5 本地模型目录中加入 Spark-X2.6-4B，模型下载约 3.5 GB，产品方建议 8 GB 内存。离线演示中，应用检索早前对话，Spark 找回了波尔图旅行的两项偏好。此次演示使用 RTX 4060 Ti（8 GB 显存），界面显示该轮输出 29 token、生成速度 69.5 tok/s。[版本说明](https://github.com/WeAreFlowsta/Your-Own-AI/releases/tag/v0.9.5) · [产品方原始录屏](https://x.com/YourOwnAI/status/2131131998412616167) · [演示硬件](https://x.com/SparkLLM/status/2131233600750473677) <!-- spark-case:your-own-ai-desktop -->

### 手机应用

[手机应用详页](Mobile-Apps#中文参考)保留截图、商店链接和设备条件。社区报告收录以下七项。

- [PocketPal AI](Mobile-Apps#pocketpal-ai-1) 在 Android 和 iOS 的设备推荐中列出 Spark-X2.6 4B／1.7B，XHToken 于 2026 年 11 月 5 日宣布 X2.6 成为默认模型。早期 X2.5 两款 Q4_K_M 的联网搜索评测在工作站运行。[固定版本设备规则](https://github.com/a-ghorbani/pocketpal-device-rules/blob/87da0ef2266a19b0e792f931c009ee60483ab29e/README.md#spark-x) <!-- spark-case:pocketpal -->
- [Local LLM: On-Device](Mobile-Apps#local-llm-on-devicetony) 的 iOS v1.3 说明列出 Spark-X2.6-4B，开发者用 Canvas 演示从对话生成交互页面。 <!-- spark-case:local-llm-ios -->
- [AIでチャット](Mobile-Apps#aiでチャット-1) 的 iPhone 和 iPad 版支持 X2.5／X2.6 4B 和 1.7B。v1.0.21 新增两款 X2.6 的可选 DSpark 草稿模型。 <!-- spark-case:ai-chat -->
- [LlamaPal](Mobile-Apps#llamapal-1) 开发者展示了在 Android 手机上本地运行 Spark-X2.5-4B。 <!-- spark-case:llamapal -->
- [LocalEngine: Think Tank](Mobile-Apps#localengine-think-tank-1) 的 App Store 历史 v0.6.8 说明记录了 Spark-X2.6-4B，当前应用内目录待核。 <!-- spark-case:localengine -->
- [LocalAI（Apex Creators）](Mobile-Apps#localaiapex-creators) 团队发布了 Spark-X2.6 4B Q4_K_M 和 1.7B Q8_0 模型包，并公开说明应用内分发方式，手机端实际运行待核。 <!-- spark-case:apex -->
- [IllAIra CLM](Mobile-Apps#illaira-clm-1) 的 Android Beta 历史 v0.1.136 说明记录了 Spark-X2.5-4B，当前应用内目录待核。 <!-- spark-case:illaira -->

### 微调与结构化决策

- **Inferentia SL／Rizzo AI Academy** 发布基于 Spark-X2.5 4B／1.7B 的 LoRA 微调项目 Rizzo Flow，用于布尔判断、分类和评分，源码与模型可下载，收费课程包含该工具。[固定版本源码](https://github.com/Rizzo-AI-Academy/rizzo-flow/tree/b9ba007ee4d2928bbab5b1d8bfe9009c3696b6de) · [衍生模型](https://huggingface.co/rizzoaiacademy/rizzo-flow) · [课程](https://www.rizzoaiacademy.com/) <!-- spark-case:rizzo -->

### 社区 Notebook

- **donvito/notebooks** 提供 Spark-X2.6 4B 和 1.7B 两份 Google Colab Notebook，均面向 Colab T4 GPU，演示开启思考的对话、小型代码生成任务，以及调用工具并将结果交回模型的完整流程。[4B Notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb) · [1.7B Notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-1.7B-on-device-agent.ipynb) <!-- spark-case:donvito-notebooks -->

### 技术评测

- **Gezel** 团队使用 Windows、RTX 5070 Ti Laptop GPU 12 GB、Gezel native 0.1.63 和 llama.cpp，测试 Spark-X2.6-4B Q4 的办公、开发及多步骤任务。总计通过 97/129 次，其中办公 32/39、复杂工作流 17/27，生成速度中位数为 86.45 token/s。[官方成绩](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) · [固定版本逐次记录](https://github.com/bendyline/gezel/tree/816c6266565acae05ba59e4de7c646c2b8eeaf89/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63) <!-- spark-case:gezel -->
- **Autom8ly** 在 RTX 4060 上用 866 条合成记录评测基于 Spark-X2.5 的 Rizzo Flow，测试 4B Q8／Q4 和 1.7B Q8，用于本地任务分派和分类等场景。该评测综合推荐了另一款模型。[固定版本评测](https://github.com/Autom8ly/gutcheck-bench/tree/c5afb6c63814601cad54d923b1016ba60d3de991) · [4B Q8 结果示例](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json) <!-- spark-case:autom8ly -->
- **HartsyInference** 在 C#／.NET 引擎中用 CPU 加载 Spark-X2.6-4B 官方五分片权重，下一 token 与 12-token 贪心解码结果均与团队的 F32 PyTorch 参考脚本一致。该记录中 CUDA、Vulkan、量化权重和超过 8,192 token 的提示仍待验证。[固定版本模型状态](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/MODEL_STATUS_LLM.md) · [一致性记录](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/PARITY_VERIFICATION.md) <!-- spark-case:hartsy -->
