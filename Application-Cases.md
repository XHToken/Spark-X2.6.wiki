# Spark Application Cases

[中文](#中文) · [Third-party GitHub ecosystem](#third-party-github-ecosystem) · [Mobile Apps](Mobile-Apps) · [Community report](https://spark-x25-community-report.vercel.app/#enterprise-adoption)

Explore where Spark-X2.6 and Spark-X2.5 appear in released products, model distributions, community notebooks, and published technical evaluations. Each entry identifies the model and links to the evidence.

## Inference platforms and model distribution

| Product | Spark model | Integration and evidence |
|---|---|---|
| <!-- spark-case:searchblox --> **SearchBlox SearchAI Inference Server** | X2.6 and X2.5, 4B and 1.7B | The X2.6 catalog lists downloads, tool calling, and configurable thinking, with 8 GB and 4 GB RAM guidance for the respective sizes. The server exposes an OpenAI-compatible API for local or private-network inference. In an earlier X2.5 support-workflow example, Qwen classifies the request and Spark writes the reply. SearchBlox’s published CPU speed figures apply to X2.5 Q4_K_M. [Model catalog](https://inference-server.searchblox.com/models.html) · [Workflow example](https://inference-server.searchblox.com/blog/jev-score-then-generate.html) · [X2.5 CPU tests](https://inference-server.searchblox.com/blog/spark-x25-fast-cpu-inference.html) |
| <!-- spark-case:flashhub --> **FlashHub / FlashRT / FlashCLI** | X2.6-4B | FlashHub packages the model as `xym/spark_x26_4b` for local GPU inference and OpenAI-compatible serving via FlashCLI. In the vendor’s single-request test at 256k context, an RTX 3060 12 GB recorded 154.9 s to first token and 57.4 tokens/s during decoding. The Hugging Face BF16 baseline ran out of memory at that context length. [Package](https://flashhub.top/repositories/37) · [Vendor test and package metadata](https://flashhub-api.aodianyun.com/api/v1/repositories/37) |
| <!-- spark-case:xinference --> **Xinference / Xorbits** | X2.5, 1.7B and 4B | Xinference v3.5.0 added built-in support. Its model documentation gives the model IDs and launch configuration for both sizes. [Release notes](https://xinference.co/release_notes/v3.5.0.html) · [Deployment documentation](https://inference.readthedocs.io/en/latest/models/builtin/llm/spark-x2.5.html) |

## Desktop applications

| Product | Spark model | Integration and evidence |
|---|---|---|
| <!-- spark-case:osaurus --> **Osaurus** | X2.5-4B → Raptor 0.6<br>X2.6-4B → Raptor 0.7 | Osaurus is an open-source, local-first AI assistant and agent app that can work with local files and tools. Its Raptor 0.6 model is fine-tuned from Spark-X2.5-4B. The app supports the JANG_6M build on Apple Silicon from version 0.25.0, and the Windows model catalog offers GGUF builds. The macOS 1.0.6 full installer bundled Raptor 0.7, which is fine-tuned from Spark-X2.6-4B. [App source](https://github.com/osaurus-ai/osaurus) · [Raptor 0.6 release notes](https://osaurus.ai/models/raptor-06) · [Mac model card](https://huggingface.co/OsaurusAI/Raptor-0.6-4B-JANG_6M/blob/4a5ddfd67936c081eb4f4b819d29ad13a3eb203e/README.md) · [Windows GGUF model card](https://huggingface.co/OsaurusAI/Raptor-0.6-4B-GGUF/blob/49eb8c2868c8140a2768b9aff9bf20868ebd624d/README.md) · [Raptor 0.7 model card](https://huggingface.co/OsaurusAI/Raptor-0.7-4B-JANG_6M/blob/1890963641acf93918bfc68de428b3cba9b5949c/README.md) · [1.0.6 release](https://github.com/osaurus-ai/osaurus/releases/tag/1.0.6) |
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

- **donvito/notebooks** provides two Google Colab notebooks for Spark-X2.6, one for 4B and one for 1.7B. Both target a Colab T4 GPU and demonstrate chat with thinking enabled, a small coding task, and a loop that calls a tool and returns its result to the model. [4B notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb) · [1.7B notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-1.7B-on-device-agent.ipynb)

## Technical evaluations

| Team | Model and task | Published result and test conditions |
|---|---|---|
| <!-- spark-case:gezel --> **Gezel** | X2.6-4B Q4 for office, development, and multi-step agent tasks | The team’s Windows test build passed 97 of 129 runs, including 32/39 office runs and 17/27 complex workflow runs. Median generation speed was 86.45 tokens/s, with the model fully loaded on a 12 GB RTX 5070 Ti Laptop GPU. The test used Gezel native 0.1.63 and llama.cpp. [Scorecard](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) · [Pinned per-run records](https://github.com/bendyline/gezel/tree/816c6266565acae05ba59e4de7c646c2b8eeaf89/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63) |
| <!-- spark-case:autom8ly --> **Autom8ly** | Spark-X2.5-derived Rizzo Flow for local task routing and classification | The team published code and results for 866 synthetic records on an RTX 4060, covering 4B Q8/Q4 and 1.7B Q8. Its overall recommendation went to another model. [Pinned benchmark](https://github.com/Autom8ly/gutcheck-bench/tree/c5afb6c63814601cad54d923b1016ba60d3de991) · [Example 4B Q8 result](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json) |
| <!-- spark-case:hartsy --> **Hartsy / HartsyInference** | X2.6-4B compatibility in a C#/.NET inference engine | Hartsy loaded the official five-shard weights on CPU. The next-token check and a 12-token greedy decode matched its F32 PyTorch reference script. CUDA, Vulkan, quantized weights, and prompts longer than 8,192 tokens remained unverified in the cited snapshot. [Pinned model status](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/MODEL_STATUS_LLM.md) · [Pinned parity checks](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/PARITY_VERIFICATION.md) |

## Third-party GitHub ecosystem

Community applications, runtimes, and experiments with pinned source for Spark-X2.6 or Spark-X2.5. The snapshot covers 57 public GitHub repositories and two verified historical projects. [Community project report](https://spark-x25-community-report.vercel.app/#third-party-ecosystem)

### Local applications

| Repository | Spark version | What the source shows |
|---|---|---|
| [15055334413le-ops/helplight](https://github.com/15055334413le-ops/helplight) | X2.6 | A local prototype that extracts fields from help requests for batch review and produces bilingual summaries. [Pinned source](https://github.com/15055334413le-ops/helplight/blob/f4a465796f48d964a1eccebd02f0993775fb1c3f/models/download_gguf.sh#L5) |
| [andriydruk/LMPlayground](https://github.com/andriydruk/LMPlayground) | X2.5 | An Android offline chat app with a Spark 4B Q4_K_M download entry and llama.cpp inference. [Pinned source](https://github.com/andriydruk/LMPlayground/blob/168745734f2211a0c65662ced1d8db4b2fe3e56b/app/src/main/java/com/druk/lmplayground/models/ModelInfoProvider.kt#L393) |
| [derleiti/ailinux-pocket-ai](https://github.com/derleiti/ailinux-pocket-ai) | X2.6 | An Android GGUF manager and llama.cpp chat app with a Spark thinking-toggle path and native template tests. [Pinned source](https://github.com/derleiti/ailinux-pocket-ai/blob/6a23516a614b32d4e9bc9826ab33e5a8e15ecd99/inference/src/main/cpp/ai_chat.cpp#L497) |
| [foff4580-sys/rural-signal](https://github.com/foff4580-sys/rural-signal) | X2.6 | A prototype that turns synthetic rural safety notices into summaries, action lists, and SMS previews. [Pinned source](https://github.com/foff4580-sys/rural-signal/blob/d69e3be75f053abd8e4991495473eb1e32285240/engine.py#L20) |
| [huwangkeji/xfyun-workbench](https://github.com/huwangkeji/xfyun-workbench) | X2.6 | A browser workbench that sends Spark-X2.6 streaming chat requests to iFlytek MaaS and passes thinking settings. [Pinned source](https://github.com/huwangkeji/xfyun-workbench/blob/f48947d48e15db0c26363cbb6daced5099cbcde1/.env.example#L9) |
| [JRCage/readyfolder-spark](https://github.com/JRCage/readyfolder-spark) | X2.6 | A local prototype that selects up to three next actions from an allowed set for household preparedness. [Pinned source](https://github.com/JRCage/readyfolder-spark/blob/f4d4454b3b63c190d8be1ad5b39be84ca8f46db4/model_lock.json#L2) |
| [Karl-XZ/blackbox-diary](https://github.com/Karl-XZ/blackbox-diary) | X2.5 | An offline Android journal app with a Spark 4B GGUF/SME2 path for drafting and searching entries. [Pinned source](https://github.com/Karl-XZ/blackbox-diary/blob/0ca79d68259ffb287d2d33423b50c91ef638a9a0/android/app/src/main/java/com/blackbox/diary/inference/LocalModels.kt#L12) |
| [LucianoDPerez/spark-tramiteclaro](https://github.com/LucianoDPerez/spark-tramiteclaro) | X2.6 | A local, multilingual notice simplifier with OCR, read-aloud, and checks for changes to numbers or negation. [Pinned source](https://github.com/LucianoDPerez/spark-tramiteclaro/blob/f64eaf9f71c3dbd654066edc9b4fbf3880e4d472/src/config.py#L11) |
| [may3rr/pianke-spark-x2.5](https://github.com/may3rr/pianke-spark-x2.5) | X2.5 | A macOS media recommendation app that uses local Spark 4B or 1.7B GGUF through a chat-compatible API. [Pinned source](https://github.com/may3rr/pianke-spark-x2.5/blob/1716901abe712d25a07bdeb30a67e0be59772ecd/backend/pianke/config.py#L43) |
| [nithin-builds/civicclear-ai](https://github.com/nithin-builds/civicclear-ai) | X2.6 | A public-information simplification prototype with a notebook and a separate chat-compatible service that validates structured output. [Pinned source](https://github.com/nithin-builds/civicclear-ai/blob/d07eb52a05c915285c20a5fd480cf590274e34cf/civicclear_colab.py#L5) |
| [qweerdad/NoticeClear-Spark-X2.6](https://github.com/qweerdad/NoticeClear-Spark-X2.6) | X2.6 | An Ollama-based notice rewriting app with source comparison, format checks, and editable export. [Pinned source](https://github.com/qweerdad/NoticeClear-Spark-X2.6/blob/2c338fffdecb7dc87f30e74d8708b1805cc80be0/preflight/Modelfile#L1) |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | X2.6 | The local-inference guide lists Spark-X2.6-4B Q4_K_M with 64K shared context for 16 GB Macs. The published speed for this tier is an estimate. [Pinned source](https://github.com/simplexai-labs/linger/blob/bb9201f3faf374c25a9094d7aa98d666ef0f9d27/docs/local-inference.md#L126) |
| [soundcake/spark-notice-reader-bounty-20261023](https://github.com/soundcake/spark-notice-reader-bounty-20261023) | X2.6 | A local notice-reading demo with source comparison and author-run examples using three synthetic notices. [Pinned source](https://github.com/soundcake/spark-notice-reader-bounty-20261023/blob/08d28f58a10d60a69d2931f3324114305a7555fb/qualify_runtime.py#L15) |
| [yangmengze608-afk/recruitment-fairness-lens](https://github.com/yangmengze608-afk/recruitment-fairness-lens) | X2.6 | A hiring-text review aid with Spark through local Transformers or MaaS and source-linked review cards. [Pinned source](https://github.com/yangmengze608-afk/recruitment-fairness-lens/blob/8752e3389b2acdb94aaafeaa3acec2f8ee4ed9e8/rfl/providers.py#L21) |

### Agents and workflows

| Repository | Spark version | What the source shows |
|---|---|---|
| [47thtechcorner/RayCodes_Spark-X2.6-4B](https://github.com/47thtechcorner/RayCodes_Spark-X2.6-4B) | X2.6 | An Ollama coding demo that sends a structured task to Spark and saves the response and patch text. [Pinned source](https://github.com/47thtechcorner/RayCodes_Spark-X2.6-4B/blob/ba7074235b881e58bfe361b73831eff6e10b74ed/inputs/research_task.json#L4) |
| [li-ming1/moss-tts-nano-c](https://github.com/li-ming1/moss-tts-nano-c) | X2.6 | A Windows voice application streams Spark text from the MaaS Responses API to local MOSS speech synthesis. [Pinned source](https://github.com/li-ming1/moss-tts-nano-c/blob/33ac96a5ff61b4078a545a794b76122d121d45ca/moss_tts.c#L2876) |
| [lroolle/mingo](https://github.com/lroolle/mingo) | X2.5 | A Go coding agent with a llama-server launch target and evaluation scaffolding for Spark 4B. [Pinned source](https://github.com/lroolle/mingo/blob/138a3138b0e9ebab5ffccaf5de36cb92a250b9ba/Makefile#L27) |
| [morriszdweck/m1](https://github.com/morriszdweck/m1) | X2.6 | Earlier builds used Spark 4B for the local agent. Build 39 switched the default model to Nanbeige4.3 3B. [Pinned source](https://github.com/morriszdweck/m1/blob/c516312405a6b19fd288f28f6ede57574e20c490/server/core.js#L142) |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | X2.5 | Its iFlytek OpenAI-compatible preset routes memory observation extraction to Spark-X2.5 by default. [Pinned source](https://github.com/thedotmack/claude-mem/blob/c239a048a8a07607148f4c1f26b258ccfb28b80d/src/shared/openai-compat-presets.ts#L178) |

### Inference runtimes and model formats

| Repository | Spark version | What the source shows |
|---|---|---|
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | X2.5 | The upstream C/C++ runtime contains a Spark2_5 GGUF converter and model implementation. [Pinned source](https://github.com/ggml-org/llama.cpp/blob/785322d17f2d51e5185cf996a1f4e46d87640841/conversion/spark2_5.py#L13) |
| [handyfhj/run-spark-x2-5-on-omlx](https://github.com/handyfhj/run-spark-x2-5-on-omlx) | X2.5 | A Spark model implementation patch for the mlx-lm environment bundled with oMLX. [Pinned source](https://github.com/handyfhj/run-spark-x2-5-on-omlx/blob/ccef76f5a28d50b0c8eb288bde9c974dd3bda17c/apply.sh#L41) |
| [itgo067/magpie-plugin-xfyun](https://github.com/itgo067/magpie-plugin-xfyun) | X2.5 / X2.6 | A Magpie/OpenCode plugin for iFlytek MaaS that defines chat completions, Anthropic Messages, and Responses configurations. [Pinned source](https://github.com/itgo067/magpie-plugin-xfyun/blob/d9510cac2945e813dea7f647464753b38a8b4500/index.mjs#L55) |
| [JLFN/spark-x2.6-4b-q6k](https://github.com/JLFN/spark-x2.6-4b-q6k) | X2.6 | A Spark 4B Base Q6_K runtime recipe with llama-server launches and an optional DSpark draft model. [Pinned source](https://github.com/JLFN/spark-x2.6-4b-q6k/blob/4001b15fc2ce571911b7b1bc3e20a2c583cfeab3/models/run-spark26.sh#L16) |
| [john-rocky/hf-to-litertlm](https://github.com/john-rocky/hf-to-litertlm) | X2.5 / X2.6 | A Spark-to-LiteRT-LM converter with reproducible recipes for five X2.6 exports, including a 4B INT8 build with a 2,048-token KV cache. [Pinned source](https://github.com/john-rocky/hf-to-litertlm/blob/d6ff19973fa5ec0ad86858d1748e78fbd1dba73f/spark_work/x26_build.sh#L2) |
| [jramirez-uab/vllm-quantpack](https://github.com/jramirez-uab/vllm-quantpack) | X2.5 | A vLLM plugin that registers the Spark architecture and supports loading an EXL3 quantization. [Pinned source](https://github.com/jramirez-uab/vllm-quantpack/blob/c86b2afe165e6a32d860ebfdf8b3ca0899a38c7d/vllm_quantpack/__init__.py#L59) |
| [mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu](https://github.com/mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu) | X2.6 | An ONNX export and WebGPU browser chat example for the 1.7B model and its official INT4 weights. [Pinned source](https://github.com/mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu/blob/1a2cedace485d8bdae557729adaa8f34ea05eed1/convert/export_onnx.py#L48) |
| [mohdmahmodi/Spark-X2.6-4B-onnx-webgpu](https://github.com/mohdmahmodi/Spark-X2.6-4B-onnx-webgpu) | X2.6 | An ONNX/WebGPU browser chat implementation for 4B with multi-turn generation and tool-call handling. [Pinned source](https://github.com/mohdmahmodi/Spark-X2.6-4B-onnx-webgpu/blob/af3a1e803d454dcbda395571d327509b95090b93/convert/export_onnx.py#L44) |
| [OleksandrVietrov/lmstudio-reasoning-fields-fix](https://github.com/OleksandrVietrov/lmstudio-reasoning-fields-fix) | X2.6 | A manifest generator with a Spark 4B example that maps thinking and reasoning-effort controls to chat-template variables. [Pinned source](https://github.com/OleksandrVietrov/lmstudio-reasoning-fields-fix/blob/9cc8db8c8f7e50117a885ad53cbb3b3193f7d9ef/examples/spark-x2.6-4b/model.yaml#L10) |
| [tansongchen/spark-ascend](https://github.com/tansongchen/spark-ascend) | X2.6 | An Ascend/vLLM adapter for the mixed INT4/INT8 4B checkpoint, with weight conversion and validation scripts. [Pinned source](https://github.com/tansongchen/spark-ascend/blob/56cbbfeb7c5c412d8336591da357baf84f2fc3f5/utils/spark_int4.py#L1) |
| [tong-io/tongflow-modal-spark-x25](https://github.com/tong-io/tongflow-modal-spark-x25) | X2.5 | A TongFlow plugin for deploying Spark 4B text generation on a Modal A10G instance. [Pinned source](https://github.com/tong-io/tongflow-modal-spark-x25/blob/ad82cf42c7f313d53b206f484d2dd72357fd2528/deploy.py#L17) |
| [VDHewei/spark_candle](https://github.com/VDHewei/spark_candle) | X2.5 | A Rust/Candle inference implementation with a terminal interface and OpenAI-, Anthropic-, and Ollama-compatible HTTP front ends. [Pinned source](https://github.com/VDHewei/spark_candle/blob/48e6fe7c187702c7930a3787b0097c2b6cc06122/src/cli.rs#L39) |
| [whit3rabbit/turbospark](https://github.com/whit3rabbit/turbospark) | X2.5 | A Rust/Metal runtime for Apple Silicon with Spark 4B GGUF import and a dedicated decoding path. [Pinned source](https://github.com/whit3rabbit/turbospark/blob/89284376c98ab0faff302d5745cba92065a0aee1/crates/runtime/src/families/spark/mod.rs#L1) |

### Training, quantization, and research

| Repository | Spark version | What the source shows |
|---|---|---|
| [dfytensor/BuildAgent](https://github.com/dfytensor/BuildAgent) | X2.6 | A structured-task agent research project with SQL, DataFrame, and tool-routing experiments, including a synthetic outpatient dataset. [Pinned source](https://github.com/dfytensor/BuildAgent/blob/93349c886e12a12d6b375a398403e199e004ecbc/agent/common.py#L27) |
| [hermitdave/slq-mlx](https://github.com/hermitdave/slq-mlx) | X2.6 | An Apple Silicon quantization toolkit whose README links to the author’s 4.5-bit-per-weight SLQ publications for Spark 4B and 1.7B. [Pinned source](https://github.com/hermitdave/slq-mlx/blob/d95018ff127372a9e59e0972a3381cfd76aae565/README.md#L12) |
| [mindsRiverPonder/DeepLearning-for-NLP](https://github.com/mindsRiverPonder/DeepLearning-for-NLP) | X2.5 | A reproduction package with supervised fine-tuning, reinforcement fine-tuning, and math evaluation materials for an X2.5 derivative. [Pinned source](https://github.com/mindsRiverPonder/DeepLearning-for-NLP/blob/cd4496b46d4076e80f920a839c929b0c2c87a141/Spark-X2.5-Catgirl-Reasoning/training/configs/config.yaml#L3) |
| [modelscope/ms-swift](https://github.com/modelscope/ms-swift) | X2.5 | ModelScope’s framework registers Spark 1.7B and 4B, including base variants, with model loaders and chat templates. [Pinned source](https://github.com/modelscope/ms-swift/blob/680df5c670d7e8add906ac49381d603869410612/swift/model/models/spark.py#L81) |
| [RishiJain905/nfl-ask-trainer](https://github.com/RishiJain905/nfl-ask-trainer) | X2.6 | LoRA training, adapter selection, and evaluation scripts for SQL and Cypher agents built around Spark 4B. [Pinned source](https://github.com/RishiJain905/nfl-ask-trainer/blob/6088a60e71ae0492316adab9c22516d6d9c80749/configs/paths.yaml#L10) |
| [RishiJain905/SQL-CYPHER-RL-ENVIRONMENT](https://github.com/RishiJain905/SQL-CYPHER-RL-ENVIRONMENT) | X2.6 | A reinforcement-learning environment for a Spark-derived SQL/Cypher agent, with database execution feedback and reward code. [Pinned source](https://github.com/RishiJain905/SQL-CYPHER-RL-ENVIRONMENT/blob/f4bf872b3e929833f4b9ac2d5bd2e2b29c780ce0/configs/paths.example.toml#L8) |
| [TiaoFeng/spark-eagle3-forge](https://github.com/TiaoFeng/spark-eagle3-forge) | X2.6 | Tools for training an EAGLE-3 draft head for Spark 4B, diagnosing acceptance rates, and exporting GGUF. [Pinned source](https://github.com/TiaoFeng/spark-eagle3-forge/blob/6c53d2bb891bc73d657eb9085316361ec541fdf1/spark_eagle3/model.py#L133) |

### Technical experiments and evaluations

| Repository | Spark version | What the source shows |
|---|---|---|
| [1515orz/spark-x25-bilingual-math-study](https://github.com/1515orz/spark-x25-bilingual-math-study) | X2.5 | An English–Chinese paired math study with a fixed dataset, MLX runner, and outputs for Spark 1.7B. [Pinned source](https://github.com/1515orz/spark-x25-bilingual-math-study/blob/90c9c4cfbaadb08f2434d83baeaadfa787b489b2/run_eval.py#L46) |
| [Benzidrine/ResidualSpec](https://github.com/Benzidrine/ResidualSpec) | X2.6 | An author-run Spark 4B GGUF experiment comparing residual speculative decoding across CPU, Vulkan, and OpenVINO. [Pinned source](https://github.com/Benzidrine/ResidualSpec/blob/5cec55e53bb1d8ce72721e88e90037daf32de6ae/spec_smoke/run_spec_smoke.py#L33) |
| [cyberpz/palestr.ai](https://github.com/cyberpz/palestr.ai) | X2.5 / X2.6 | A local GGUF evaluation harness with saved MMLU, GSM8K, IFEval, and throughput records for both 4B versions. [Pinned source](https://github.com/cyberpz/palestr.ai/blob/1c2862ce0064cb9cc2732e531aa0c7a45af52abf/harness/runner.py#L104) |
| [jfang2048/llm_benchmark](https://github.com/jfang2048/llm_benchmark) | X2.5 | A local inference benchmark with a Spark 4B reference group on an RTX 3060 Laptop GPU with 6 GB of VRAM. [Pinned source](https://github.com/jfang2048/llm_benchmark/blob/8ed7d85dea3fad98d962cc85320f190b733f16a8/configs/models.json#L23) |
| [MittaPei/spark-x2-5-vllm-review-case](https://github.com/MittaPei/spark-x2-5-vllm-review-case) | X2.5 | A controlled code-review case with Spark 4B, a vLLM compatibility patch, and regression records. [Pinned source](https://github.com/MittaPei/spark-x2-5-vllm-review-case/blob/10257659a1ec56e03f7225715a32f47d37b19f06/README.md#L1) |
| [Orbiter/project-euler-llm-benchmark](https://github.com/Orbiter/project-euler-llm-benchmark) | X2.5 / X2.6 | A Project Euler benchmark with per-problem records for an X2.5 GGUF variant and an X2.6 4B Q4_K_M configuration entry. [Pinned source](https://github.com/Orbiter/project-euler-llm-benchmark/blob/c983fa887c5ac5af3e2fd44bdb2b50481f5a3b8d/benchmark.json#L6343) |
| [parthchilwerwar/spark-x25-rounding-eval](https://github.com/parthchilwerwar/spark-x25-rounding-eval) | X2.5 | A Spark 1.7B diagnostic for exact rounding and equivalent decimal and fraction representations. [Pinned source](https://github.com/parthchilwerwar/spark-x25-rounding-eval/blob/134872ddf41189fd1ed7a85b2e099050ca1088a3/run_eval.py#L25) |
| [riyavaid1109/Fatima_fellowship](https://github.com/riyavaid1109/Fatima_fellowship) | X2.6 | A notebook with a small, single-task evaluation of prompts for S3 security recommendations and saved author outputs. [Pinned source](https://github.com/riyavaid1109/Fatima_fellowship/blob/cbd92e877b6d4c1b42934bb3a03494bffa27b647/Fatima_fellowship.ipynb) |
| [ZRFsro/spark-x25-workorder](https://github.com/ZRFsro/spark-x25-workorder) | X2.5 | An experiment that converts Hungarian, Slovak, and English work orders to structured inventory records. [Pinned source](https://github.com/ZRFsro/spark-x25-workorder/blob/39d8082a9550dbc5c46d73f35861b3fee4fd4783/README.md#L44) |

### Cases documented above

- [a-ghorbani/pocketpal-device-rules](#mobile-applications) · [Pinned source](https://github.com/a-ghorbani/pocketpal-device-rules/blob/87da0ef2266a19b0e792f931c009ee60483ab29e/README.md#L139)
- [Autom8ly/gutcheck-bench](#technical-evaluations) · [Pinned source](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json#L624)
- [bendyline/gezel](#technical-evaluations) · [Pinned source](https://github.com/bendyline/gezel/blob/2d580484fd99b33a9c4da0ffd74897520ea62877/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63/README.md#L36)
- [donvito/notebooks](#community-notebooks) · [Pinned source](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb)
- [eaonlabs/eaon-desktop](#desktop-applications) · [Pinned source](https://github.com/eaonlabs/eaon-desktop/blob/0d866e2ec2817658d4ff0a8129afe36026a13db7/src/main/modelLibrary/catalog.ts#L32)
- [HartsyAI/HartsyInference](#technical-evaluations) · [Pinned source](https://github.com/HartsyAI/HartsyInference/blob/9bc74a3042716eea5cb497be3c6dbf2baaed6e6c/docs/Checklists/MODEL_STATUS_LLM.md#L55)
- [Rizzo-AI-Academy/rizzo-flow](#fine-tuning-and-structured-decisions) · [Pinned source](https://github.com/Rizzo-AI-Academy/rizzo-flow/blob/b9ba007ee4d2928bbab5b1d8bfe9009c3696b6de/src/rizzo_flow/config.py#L22)
- [WeAreFlowsta/Your-Own-AI](#desktop-applications) · [Pinned source](https://github.com/WeAreFlowsta/Your-Own-AI/blob/a4272bbd4c2a7eb8094397381943fcef744b1178/src/data/recommended-models.ts#L1359)
- [xorbitsai/inference](#inference-platforms-and-model-distribution) · [Pinned source](https://github.com/xorbitsai/inference/blob/f4f4bebf07b8ca798a3142e55d734448cc35bc43/xinference/model/llm/models/Spark-X2.5.json#L65)

### Verified historical projects

- **BobClawblaw/spark-x26-4b-bf16-m5-ultra**. Historical deployment of Spark-X2.6-4B BF16 on M5 Ultra using TensorFold Metal. A public mirror preserves the exact configuration file previously verified. The original repository returns 404. [Historical evidence](https://github.com/cantkow/spark-x26-4b-bf16-m5-ultra/blob/22119648ac0a251c1c0326b1d1c24c3189e4cbd9/recipe.toml#L7)
- **thomasfchrr/spark-npu**. Historical Spark-X2.5-1.7B INT8 QDQ prototype for Qualcomm Hexagon on Windows ARM64, with hybrid QNN/CPU execution. The original GitHub repository returns 404, and the model card requires access. A public archive preserves the model description. [Historical evidence](https://github.com/686f6c61/radar-huggingface-dataset/blob/853ca364850142b5e41f5964f2cef2db6c028825/data/thomasfchrr/spark-x2-5-1-7b-copilotplus-npu.md)

## 中文

本页收录 Spark-X2.6 和 Spark-X2.5 的产品接入、模型分发、社区 Notebook 和公开技术评测。各条目注明模型版本并附原始证据。[社区报告](https://spark-x25-community-report.vercel.app/#enterprise-adoption)

[第三方生态项目](#第三方生态项目)

### 推理平台与模型分发

- **SearchBlox SearchAI Inference Server** 提供 Spark-X2.6 4B／1.7B 下载和 OpenAI 兼容接口，支持在本地或私有网络使用工具调用与可控思考。早期 X2.5 客服示例由 Qwen 分类、Spark 生成回复，厂商公开的 CPU 性能也对应 X2.5 Q4_K_M。[模型目录](https://inference-server.searchblox.com/models.html) · [客服工作流](https://inference-server.searchblox.com/blog/jev-score-then-generate.html) · [X2.5 性能](https://inference-server.searchblox.com/blog/spark-x25-fast-cpu-inference.html) <!-- spark-case:searchblox -->
- **FlashHub／FlashRT／FlashCLI** 将 Spark-X2.6-4B 打包为 `xym/spark_x26_4b`，可通过 FlashCLI 运行及启动 OpenAI 兼容服务。厂商在 RTX 3060 12 GB 的 256k 单请求测试中测得首 token 154.9 秒、解码 57.4 token/s，同条件的 Hugging Face BF16 基线显存不足。[模型包](https://flashhub.top/repositories/37) · [厂商测试与元数据](https://flashhub-api.aodianyun.com/api/v1/repositories/37) <!-- spark-case:flashhub -->
- **Xinference／Xorbits** 在 v3.5.0 内置 Spark-X2.5 1.7B／4B，部署文档提供两款模型的 ID 和启动配置。[版本说明](https://xinference.co/release_notes/v3.5.0.html) · [部署文档](https://inference.readthedocs.io/en/latest/models/builtin/llm/spark-x2.5.html) <!-- spark-case:xinference -->

### 桌面应用

- **Osaurus** 是一款开源、本地优先的 AI 助手与智能体应用，可读取本地文件、调用工具。其 Raptor 0.6 以 Spark-X2.5-4B 为基座微调，Apple Silicon 版自 0.25.0 起支持 JANG_6M，Windows 模型目录提供 GGUF。后续 Raptor 0.7 改用 Spark-X2.6-4B 微调，并随 macOS 1.0.6 完整安装包发布。[应用源码](https://github.com/osaurus-ai/osaurus) · [Raptor 0.6 发布说明](https://osaurus.ai/models/raptor-06) · [Mac 模型卡](https://huggingface.co/OsaurusAI/Raptor-0.6-4B-JANG_6M/blob/4a5ddfd67936c081eb4f4b819d29ad13a3eb203e/README.md) · [Windows GGUF 模型卡](https://huggingface.co/OsaurusAI/Raptor-0.6-4B-GGUF/blob/49eb8c2868c8140a2768b9aff9bf20868ebd624d/README.md) · [Raptor 0.7 模型卡](https://huggingface.co/OsaurusAI/Raptor-0.7-4B-JANG_6M/blob/1890963641acf93918bfc68de428b3cba9b5949c/README.md) · [1.0.6 发布说明](https://github.com/osaurus-ai/osaurus/releases/tag/1.0.6) <!-- spark-case:osaurus -->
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

- **donvito/notebooks** 提供 Spark-X2.6 4B 和 1.7B 两份 Google Colab Notebook，均面向 Colab T4 GPU，演示开启思考的对话、小型代码生成任务，以及调用工具并将结果交回模型的完整流程。[4B Notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb) · [1.7B Notebook](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-1.7B-on-device-agent.ipynb)

### 技术评测

- **Gezel** 团队使用 Windows、RTX 5070 Ti Laptop GPU 12 GB、Gezel native 0.1.63 和 llama.cpp，测试 Spark-X2.6-4B Q4 的办公、开发及多步骤任务。总计通过 97/129 次，其中办公 32/39、复杂工作流 17/27，生成速度中位数为 86.45 token/s。[官方成绩](https://gezel.com/docs/model-scorecard/2026-11-27-windows-spark-bonsai-native-0-1-63/) · [固定版本逐次记录](https://github.com/bendyline/gezel/tree/816c6266565acae05ba59e4de7c646c2b8eeaf89/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63) <!-- spark-case:gezel -->
- **Autom8ly** 在 RTX 4060 上用 866 条合成记录评测基于 Spark-X2.5 的 Rizzo Flow，测试 4B Q8／Q4 和 1.7B Q8，用于本地任务分派和分类等场景。该评测综合推荐了另一款模型。[固定版本评测](https://github.com/Autom8ly/gutcheck-bench/tree/c5afb6c63814601cad54d923b1016ba60d3de991) · [4B Q8 结果示例](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json) <!-- spark-case:autom8ly -->
- **HartsyInference** 在 C#／.NET 引擎中用 CPU 加载 Spark-X2.6-4B 官方五分片权重，下一 token 与 12-token 贪心解码结果均与团队的 F32 PyTorch 参考脚本一致。该记录中 CUDA、Vulkan、量化权重和超过 8,192 token 的提示仍待验证。[固定版本模型状态](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/MODEL_STATUS_LLM.md) · [一致性记录](https://github.com/HartsyAI/HartsyInference/blob/8d2f9b9538f59fe53923f6024257f3ab6b34b8a4/docs/Checklists/PARITY_VERIFICATION.md) <!-- spark-case:hartsy -->

### 第三方生态项目

以下为 Spark-X2.6／X2.5 社区应用、推理适配和技术实验的固定源码索引。本期收录 57 个可公开读取的 GitHub 仓库及 2 个已核实的历史项目。[社区项目看板](https://spark-x25-community-report.vercel.app/#third-party-ecosystem)

#### 端侧与本地应用

| 仓库 | Spark 版本 | 源码所示用途 |
|---|---|---|
| [15055334413le-ops/helplight](https://github.com/15055334413le-ops/helplight) | X2.6 | 本地提取求助信息字段以供批量复核，并生成双语摘要。 [固定源码](https://github.com/15055334413le-ops/helplight/blob/f4a465796f48d964a1eccebd02f0993775fb1c3f/models/download_gguf.sh#L5) |
| [andriydruk/LMPlayground](https://github.com/andriydruk/LMPlayground) | X2.5 | Android 离线聊天应用，接入 4B Q4_K_M 模型下载和 llama.cpp 推理。 [固定源码](https://github.com/andriydruk/LMPlayground/blob/168745734f2211a0c65662ced1d8db4b2fe3e56b/app/src/main/java/com/druk/lmplayground/models/ModelInfoProvider.kt#L393) |
| [derleiti/ailinux-pocket-ai](https://github.com/derleiti/ailinux-pocket-ai) | X2.6 | Android GGUF 管理与 llama.cpp 聊天应用，包含 Spark 思考开关和原生聊天模板测试。 [固定源码](https://github.com/derleiti/ailinux-pocket-ai/blob/6a23516a614b32d4e9bc9826ab33e5a8e15ecd99/inference/src/main/cpp/ai_chat.cpp#L497) |
| [foff4580-sys/rural-signal](https://github.com/foff4580-sys/rural-signal) | X2.6 | 用合成乡村安全通知演示摘要、行动清单和短信预览的本地原型。 [固定源码](https://github.com/foff4580-sys/rural-signal/blob/d69e3be75f053abd8e4991495473eb1e32285240/engine.py#L20) |
| [huwangkeji/xfyun-workbench](https://github.com/huwangkeji/xfyun-workbench) | X2.6 | 通过浏览器工作台向讯飞星辰 MaaS 发送 Spark-X2.6 流式请求，并传递思考配置。 [固定源码](https://github.com/huwangkeji/xfyun-workbench/blob/f48947d48e15db0c26363cbb6daced5099cbcde1/.env.example#L9) |
| [JRCage/readyfolder-spark](https://github.com/JRCage/readyfolder-spark) | X2.6 | 家庭准备清单原型，让本地模型从允许任务中选择最多三项下一步行动。 [固定源码](https://github.com/JRCage/readyfolder-spark/blob/f4d4454b3b63c190d8be1ad5b39be84ca8f46db4/model_lock.json#L2) |
| [Karl-XZ/blackbox-diary](https://github.com/Karl-XZ/blackbox-diary) | X2.5 | Android 本地日记应用，通过 Spark 4B GGUF／SME2 路径辅助生成和检索日记。 [固定源码](https://github.com/Karl-XZ/blackbox-diary/blob/0ca79d68259ffb287d2d33423b50c91ef638a9a0/android/app/src/main/java/com/blackbox/diary/inference/LocalModels.kt#L12) |
| [LucianoDPerez/spark-tramiteclaro](https://github.com/LucianoDPerez/spark-tramiteclaro) | X2.6 | 本地多语种通知简化原型，提供 OCR、朗读及数字和否定词检查。 [固定源码](https://github.com/LucianoDPerez/spark-tramiteclaro/blob/f64eaf9f71c3dbd654066edc9b4fbf3880e4d472/src/config.py#L11) |
| [may3rr/pianke-spark-x2.5](https://github.com/may3rr/pianke-spark-x2.5) | X2.5 | macOS 影视、书籍和音乐推荐应用，通过兼容对话接口接入本地 Spark 4B 或 1.7B GGUF。 [固定源码](https://github.com/may3rr/pianke-spark-x2.5/blob/1716901abe712d25a07bdeb30a67e0be59772ecd/backend/pianke/config.py#L43) |
| [nithin-builds/civicclear-ai](https://github.com/nithin-builds/civicclear-ai) | X2.6 | 公共信息简化原型，包含 Notebook 和独立的兼容对话服务，服务会校验结构化输出。 [固定源码](https://github.com/nithin-builds/civicclear-ai/blob/d07eb52a05c915285c20a5fd480cf590274e34cf/civicclear_colab.py#L5) |
| [qweerdad/NoticeClear-Spark-X2.6](https://github.com/qweerdad/NoticeClear-Spark-X2.6) | X2.6 | 通过本地 Ollama 改写通知，提供原文对照、格式检查和可编辑导出。 [固定源码](https://github.com/qweerdad/NoticeClear-Spark-X2.6/blob/2c338fffdecb7dc87f30e74d8708b1805cc80be0/preflight/Modelfile#L1) |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | X2.6 | 本地推理指南将 Spark-X2.6-4B Q4_K_M 列入 16 GB Mac 档位，配置 64K 共享上下文。该档位的公开速度为估算。 [固定源码](https://github.com/simplexai-labs/linger/blob/bb9201f3faf374c25a9094d7aa98d666ef0f9d27/docs/local-inference.md#L126) |
| [soundcake/spark-notice-reader-bounty-20261023](https://github.com/soundcake/spark-notice-reader-bounty-20261023) | X2.6 | 本地公告阅读演示支持原文对照，附作者用三条合成公告运行的记录。 [固定源码](https://github.com/soundcake/spark-notice-reader-bounty-20261023/blob/08d28f58a10d60a69d2931f3324114305a7555fb/qualify_runtime.py#L15) |
| [yangmengze608-afk/recruitment-fairness-lens](https://github.com/yangmengze608-afk/recruitment-fairness-lens) | X2.6 | 招聘文本人工复核辅助应用，通过本地 Transformers 或 MaaS 调用 Spark，生成带原文依据的复核卡。 [固定源码](https://github.com/yangmengze608-afk/recruitment-fairness-lens/blob/8752e3389b2acdb94aaafeaa3acec2f8ee4ed9e8/rfl/providers.py#L21) |

#### 智能体与工作流

| 仓库 | Spark 版本 | 源码所示用途 |
|---|---|---|
| [47thtechcorner/RayCodes_Spark-X2.6-4B](https://github.com/47thtechcorner/RayCodes_Spark-X2.6-4B) | X2.6 | 通过 Ollama 向 Spark 提交结构化编程任务，保存回答和补丁文本。 [固定源码](https://github.com/47thtechcorner/RayCodes_Spark-X2.6-4B/blob/ba7074235b881e58bfe361b73831eff6e10b74ed/inputs/research_task.json#L4) |
| [li-ming1/moss-tts-nano-c](https://github.com/li-ming1/moss-tts-nano-c) | X2.6 | Windows 语音应用从 MaaS Responses API 接收 Spark 流式文本，再交给本地 MOSS 合成语音。 [固定源码](https://github.com/li-ming1/moss-tts-nano-c/blob/33ac96a5ff61b4078a545a794b76122d121d45ca/moss_tts.c#L2876) |
| [lroolle/mingo](https://github.com/lroolle/mingo) | X2.5 | Go 编程智能体，提供使用 Spark 4B 的 llama-server 启动和评测配置。 [固定源码](https://github.com/lroolle/mingo/blob/138a3138b0e9ebab5ffccaf5de36cb92a250b9ba/Makefile#L27) |
| [morriszdweck/m1](https://github.com/morriszdweck/m1) | X2.6 | 早期版本使用 Spark 4B 驱动本地智能体。Build 39 将默认模型切换为 Nanbeige4.3 3B。 [固定源码](https://github.com/morriszdweck/m1/blob/c516312405a6b19fd288f28f6ede57574e20c490/server/core.js#L142) |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | X2.5 | 讯飞 OpenAI 兼容预设默认用 Spark-X2.5 提取智能体记忆中的观察项。 [固定源码](https://github.com/thedotmack/claude-mem/blob/c239a048a8a07607148f4c1f26b258ccfb28b80d/src/shared/openai-compat-presets.ts#L178) |

#### 推理框架与模型格式

| 仓库 | Spark 版本 | 源码所示用途 |
|---|---|---|
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | X2.5 | 上游 C／C++ 推理框架包含 Spark2_5 的 GGUF 转换器和模型实现。 [固定源码](https://github.com/ggml-org/llama.cpp/blob/785322d17f2d51e5185cf996a1f4e46d87640841/conversion/spark2_5.py#L13) |
| [handyfhj/run-spark-x2-5-on-omlx](https://github.com/handyfhj/run-spark-x2-5-on-omlx) | X2.5 | 为 oMLX 所带的 mlx-lm 环境提供 Spark 模型实现补丁。 [固定源码](https://github.com/handyfhj/run-spark-x2-5-on-omlx/blob/ccef76f5a28d50b0c8eb288bde9c974dd3bda17c/apply.sh#L41) |
| [itgo067/magpie-plugin-xfyun](https://github.com/itgo067/magpie-plugin-xfyun) | X2.5 / X2.6 | 面向 Magpie／OpenCode 的讯飞星辰 MaaS 插件，提供 Chat Completions、Anthropic Messages 和 Responses 配置。 [固定源码](https://github.com/itgo067/magpie-plugin-xfyun/blob/d9510cac2945e813dea7f647464753b38a8b4500/index.mjs#L55) |
| [JLFN/spark-x2.6-4b-q6k](https://github.com/JLFN/spark-x2.6-4b-q6k) | X2.6 | Spark 4B Base Q6_K 本地运行配方，包含 llama-server 启动和可选 DSpark 草稿模型配置。 [固定源码](https://github.com/JLFN/spark-x2.6-4b-q6k/blob/4001b15fc2ce571911b7b1bc3e20a2c583cfeab3/models/run-spark26.sh#L16) |
| [john-rocky/hf-to-litertlm](https://github.com/john-rocky/hf-to-litertlm) | X2.5 / X2.6 | Spark 转 LiteRT-LM 工具提供五种 X2.6 产物的复现配方，其中包括 4B INT8、KV 缓存 2,048 个 token 的版本。 [固定源码](https://github.com/john-rocky/hf-to-litertlm/blob/d6ff19973fa5ec0ad86858d1748e78fbd1dba73f/spark_work/x26_build.sh#L2) |
| [jramirez-uab/vllm-quantpack](https://github.com/jramirez-uab/vllm-quantpack) | X2.5 | 在 vLLM 中注册 Spark 架构，并提供 EXL3 量化权重加载适配。 [固定源码](https://github.com/jramirez-uab/vllm-quantpack/blob/c86b2afe165e6a32d860ebfdf8b3ca0899a38c7d/vllm_quantpack/__init__.py#L59) |
| [mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu](https://github.com/mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu) | X2.6 | 为 1.7B 及官方 INT4 权重提供 ONNX 导出和 WebGPU 浏览器聊天示例。 [固定源码](https://github.com/mohdmahmodi/Spark-X2.6-1.7B-onnx-webgpu/blob/1a2cedace485d8bdae557729adaa8f34ea05eed1/convert/export_onnx.py#L48) |
| [mohdmahmodi/Spark-X2.6-4B-onnx-webgpu](https://github.com/mohdmahmodi/Spark-X2.6-4B-onnx-webgpu) | X2.6 | 4B 的 ONNX／WebGPU 浏览器聊天实现，含多轮生成和工具调用处理。 [固定源码](https://github.com/mohdmahmodi/Spark-X2.6-4B-onnx-webgpu/blob/af3a1e803d454dcbda395571d327509b95090b93/convert/export_onnx.py#L44) |
| [OleksandrVietrov/lmstudio-reasoning-fields-fix](https://github.com/OleksandrVietrov/lmstudio-reasoning-fields-fix) | X2.6 | 为 LM Studio 生成模型清单，Spark 4B 示例把思考开关和推理强度映射到聊天模板变量。 [固定源码](https://github.com/OleksandrVietrov/lmstudio-reasoning-fields-fix/blob/9cc8db8c8f7e50117a885ad53cbb3b3193f7d9ef/examples/spark-x2.6-4b/model.yaml#L10) |
| [tansongchen/spark-ascend](https://github.com/tansongchen/spark-ascend) | X2.6 | 为昇腾 vLLM 适配 4B 混合 INT4／INT8 权重，提供权重转换和验证脚本。 [固定源码](https://github.com/tansongchen/spark-ascend/blob/56cbbfeb7c5c412d8336591da357baf84f2fc3f5/utils/spark_int4.py#L1) |
| [tong-io/tongflow-modal-spark-x25](https://github.com/tong-io/tongflow-modal-spark-x25) | X2.5 | 通过 TongFlow 插件在 Modal A10G 上部署 Spark 4B 文本生成。 [固定源码](https://github.com/tong-io/tongflow-modal-spark-x25/blob/ad82cf42c7f313d53b206f484d2dd72357fd2528/deploy.py#L17) |
| [VDHewei/spark_candle](https://github.com/VDHewei/spark_candle) | X2.5 | 用 Rust／Candle 实现本地推理，提供终端界面及兼容 OpenAI、Anthropic、Ollama 的 HTTP 接口。 [固定源码](https://github.com/VDHewei/spark_candle/blob/48e6fe7c187702c7930a3787b0097c2b6cc06122/src/cli.rs#L39) |
| [whit3rabbit/turbospark](https://github.com/whit3rabbit/turbospark) | X2.5 | 面向 Apple Silicon 的 Rust／Metal 推理实现，包含 4B GGUF 导入和专用解码路径。 [固定源码](https://github.com/whit3rabbit/turbospark/blob/89284376c98ab0faff302d5745cba92065a0aee1/crates/runtime/src/families/spark/mod.rs#L1) |

#### 训练、量化与研究

| 仓库 | Spark 版本 | 源码所示用途 |
|---|---|---|
| [dfytensor/BuildAgent](https://github.com/dfytensor/BuildAgent) | X2.6 | 结构化任务智能体研究，包含 SQL、DataFrame、工具路由和合成门诊数据实验。 [固定源码](https://github.com/dfytensor/BuildAgent/blob/93349c886e12a12d6b375a398403e199e004ecbc/agent/common.py#L27) |
| [hermitdave/slq-mlx](https://github.com/hermitdave/slq-mlx) | X2.6 | 面向 Apple Silicon 的 MLX 量化工具。README 列出作者发布的 Spark 4B 与 1.7B 约 4.5 bpw SLQ 权重。 [固定源码](https://github.com/hermitdave/slq-mlx/blob/d95018ff127372a9e59e0972a3381cfd76aae565/README.md#L12) |
| [mindsRiverPonder/DeepLearning-for-NLP](https://github.com/mindsRiverPonder/DeepLearning-for-NLP) | X2.5 | 围绕 X2.5 衍生模型整理监督微调、强化微调和数学评测复现材料。 [固定源码](https://github.com/mindsRiverPonder/DeepLearning-for-NLP/blob/cd4496b46d4076e80f920a839c929b0c2c87a141/Spark-X2.5-Catgirl-Reasoning/training/configs/config.yaml#L3) |
| [modelscope/ms-swift](https://github.com/modelscope/ms-swift) | X2.5 | ModelScope 框架注册 Spark 1.7B、4B 及 Base 权重，提供加载适配和聊天模板。 [固定源码](https://github.com/modelscope/ms-swift/blob/680df5c670d7e8add906ac49381d603869410612/swift/model/models/spark.py#L81) |
| [RishiJain905/nfl-ask-trainer](https://github.com/RishiJain905/nfl-ask-trainer) | X2.6 | 围绕 Spark 4B 的 SQL／Cypher 智能体研究，提供 LoRA 训练、适配器选择和评测脚本。 [固定源码](https://github.com/RishiJain905/nfl-ask-trainer/blob/6088a60e71ae0492316adab9c22516d6d9c80749/configs/paths.yaml#L10) |
| [RishiJain905/SQL-CYPHER-RL-ENVIRONMENT](https://github.com/RishiJain905/SQL-CYPHER-RL-ENVIRONMENT) | X2.6 | 基于 Spark 衍生模型的 SQL／Cypher 智能体强化学习环境，提供数据库执行反馈和奖励代码。 [固定源码](https://github.com/RishiJain905/SQL-CYPHER-RL-ENVIRONMENT/blob/f4bf872b3e929833f4b9ac2d5bd2e2b29c780ce0/configs/paths.example.toml#L8) |
| [TiaoFeng/spark-eagle3-forge](https://github.com/TiaoFeng/spark-eagle3-forge) | X2.6 | 面向 Spark 4B 的 EAGLE-3 草稿头训练工具，支持接受率诊断和 GGUF 导出。 [固定源码](https://github.com/TiaoFeng/spark-eagle3-forge/blob/6c53d2bb891bc73d657eb9085316361ec541fdf1/spark_eagle3/model.py#L133) |

#### 技术实验与评测

| 仓库 | Spark 版本 | 源码所示用途 |
|---|---|---|
| [1515orz/spark-x25-bilingual-math-study](https://github.com/1515orz/spark-x25-bilingual-math-study) | X2.5 | 面向 Spark 1.7B 的中英配对数学实验，提供固定题集、MLX 运行器和输出。 [固定源码](https://github.com/1515orz/spark-x25-bilingual-math-study/blob/90c9c4cfbaadb08f2434d83baeaadfa787b489b2/run_eval.py#L46) |
| [Benzidrine/ResidualSpec](https://github.com/Benzidrine/ResidualSpec) | X2.6 | 基于 Spark 4B GGUF 的残差推测解码实验，作者记录 CPU、Vulkan 和 OpenVINO 对比。 [固定源码](https://github.com/Benzidrine/ResidualSpec/blob/5cec55e53bb1d8ce72721e88e90037daf32de6ae/spec_smoke/run_spec_smoke.py#L33) |
| [cyberpz/palestr.ai](https://github.com/cyberpz/palestr.ai) | X2.5 / X2.6 | 本地 GGUF 评测工具保存两代 4B 模型的 MMLU、GSM8K、IFEval 和吞吐记录。 [固定源码](https://github.com/cyberpz/palestr.ai/blob/1c2862ce0064cb9cc2732e531aa0c7a45af52abf/harness/runner.py#L104) |
| [jfang2048/llm_benchmark](https://github.com/jfang2048/llm_benchmark) | X2.5 | 将 Spark 4B 作为基准组，保存 RTX 3060 Laptop GPU（6 GB 显存）的本地推理配置和结果。 [固定源码](https://github.com/jfang2048/llm_benchmark/blob/8ed7d85dea3fad98d962cc85320f190b733f16a8/configs/models.json#L23) |
| [MittaPei/spark-x2-5-vllm-review-case](https://github.com/MittaPei/spark-x2-5-vllm-review-case) | X2.5 | 以 Spark 4B 作为代码审查模型，保存 vLLM 兼容补丁和回归记录。 [固定源码](https://github.com/MittaPei/spark-x2-5-vllm-review-case/blob/10257659a1ec56e03f7225715a32f47d37b19f06/README.md#L1) |
| [Orbiter/project-euler-llm-benchmark](https://github.com/Orbiter/project-euler-llm-benchmark) | X2.5 / X2.6 | Project Euler 编程评测，保存 X2.5 GGUF 衍生版的逐题记录，另登记 X2.6 4B Q4_K_M 配置。 [固定源码](https://github.com/Orbiter/project-euler-llm-benchmark/blob/c983fa887c5ac5af3e2fd44bdb2b50481f5a3b8d/benchmark.json#L6343) |
| [parthchilwerwar/spark-x25-rounding-eval](https://github.com/parthchilwerwar/spark-x25-rounding-eval) | X2.5 | 面向 Spark 1.7B 的精确舍入及小数、分数等价表示诊断。 [固定源码](https://github.com/parthchilwerwar/spark-x25-rounding-eval/blob/134872ddf41189fd1ed7a85b2e099050ca1088a3/run_eval.py#L25) |
| [riyavaid1109/Fatima_fellowship](https://github.com/riyavaid1109/Fatima_fellowship) | X2.6 | 记录 S3 安全建议提示词的小样本单任务评测，附作者保存的输出。 [固定源码](https://github.com/riyavaid1109/Fatima_fellowship/blob/cbd92e877b6d4c1b42934bb3a03494bffa27b647/Fatima_fellowship.ipynb) |
| [ZRFsro/spark-x25-workorder](https://github.com/ZRFsro/spark-x25-workorder) | X2.5 | 将匈牙利语、斯洛伐克语和英语工单转换为结构化库存记录的实验。 [固定源码](https://github.com/ZRFsro/spark-x25-workorder/blob/39d8082a9550dbc5c46d73f35861b3fee4fd4783/README.md#L44) |

#### 已在上方收录的案例

- [a-ghorbani/pocketpal-device-rules](#手机应用) · [固定源码](https://github.com/a-ghorbani/pocketpal-device-rules/blob/87da0ef2266a19b0e792f931c009ee60483ab29e/README.md#L139)
- [Autom8ly/gutcheck-bench](#技术评测) · [固定源码](https://github.com/Autom8ly/gutcheck-bench/blob/c5afb6c63814601cad54d923b1016ba60d3de991/results/runs/rizzo-4b-q8/jabr-v2/report.json#L624)
- [bendyline/gezel](#技术评测) · [固定源码](https://github.com/bendyline/gezel/blob/2d580484fd99b33a9c4da0ffd74897520ea62877/docs/handboek/assets/scorecards/2026-11-27-windows-spark-bonsai-native-0-1-63/README.md#L36)
- [donvito/notebooks](#社区-notebook) · [固定源码](https://github.com/donvito/notebooks/blob/f49a115c71658e1e71b4334523bf95e8ecf8e514/colab/Spark-X2.6-4B-on-device-agent.ipynb)
- [eaonlabs/eaon-desktop](#桌面应用) · [固定源码](https://github.com/eaonlabs/eaon-desktop/blob/0d866e2ec2817658d4ff0a8129afe36026a13db7/src/main/modelLibrary/catalog.ts#L32)
- [HartsyAI/HartsyInference](#技术评测) · [固定源码](https://github.com/HartsyAI/HartsyInference/blob/9bc74a3042716eea5cb497be3c6dbf2baaed6e6c/docs/Checklists/MODEL_STATUS_LLM.md#L55)
- [Rizzo-AI-Academy/rizzo-flow](#微调与结构化决策) · [固定源码](https://github.com/Rizzo-AI-Academy/rizzo-flow/blob/b9ba007ee4d2928bbab5b1d8bfe9009c3696b6de/src/rizzo_flow/config.py#L22)
- [WeAreFlowsta/Your-Own-AI](#桌面应用) · [固定源码](https://github.com/WeAreFlowsta/Your-Own-AI/blob/a4272bbd4c2a7eb8094397381943fcef744b1178/src/data/recommended-models.ts#L1359)
- [xorbitsai/inference](#推理平台与模型分发) · [固定源码](https://github.com/xorbitsai/inference/blob/f4f4bebf07b8ca798a3142e55d734448cc35bc43/xinference/model/llm/models/Spark-X2.5.json#L65)

#### 已核实的历史项目

- **BobClawblaw/spark-x26-4b-bf16-m5-ultra**. Spark-X2.6-4B BF16 在 M5 Ultra 上使用 TensorFold Metal 的历史部署配方。公开镜像保留了此前核验的同一 Git blob，原仓返回 404。 [历史证据](https://github.com/cantkow/spark-x26-4b-bf16-m5-ultra/blob/22119648ac0a251c1c0326b1d1c24c3189e4cbd9/recipe.toml#L7)
- **thomasfchrr/spark-npu**. 面向 Windows ARM64 高通 Hexagon 的 Spark-X2.5-1.7B INT8 QDQ 历史原型，采用 QNN／CPU 混合执行。原 GitHub 仓返回 404，模型卡需要访问权限，公开归档保留了模型说明。 [历史证据](https://github.com/686f6c61/radar-huggingface-dataset/blob/853ca364850142b5e41f5964f2cef2db6c028825/data/thomasfchrr/spark-x2-5-1-7b-copilotplus-npu.md)
