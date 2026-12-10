# Spark Mobile Apps

English is the primary version. [中文参考](#中文参考) follows the English content. See [Application Cases](https://github.com/XHToken/Spark-X2.6/wiki/Application-Cases) for other Spark integrations and evaluations.

Evidence checked as of **2026-11-03 18:39 Beijing time (UTC+8)**. This language update does not constitute a new verification of the apps.

This page covers 10 publicly documented mobile apps, distinguishing official downloads, model configurations, store descriptions, and developer demonstrations. The apps have not been independently installed or tested. Search-engine indexing, platform access, and pagination limit coverage; this is not an exhaustive list.

Model downloads usually require internet access. Local chat with downloaded models and online search are separate capabilities. App-wide vision or voice features should not automatically be attributed to Spark text models.

| App | Platform | Spark version | Evidence |
|---|---|---|---|
| TokenSpark official Android demo | Android 8.0+ | Spark-X2.5 · 1.7B / 4B | Official demo download |
| PocketPal AI | Android / iOS | Spark-X2.6 default · Spark-X2.5 4B / 1.7B GGUF | XHToken announcement, app configurations and evaluation |
| LlamaPal | Android 9+ · arm64 | Spark-X2.5 4B | Developer announcement and demonstration |
| Local LLM: On-Device (Tony) | iPhone · iOS 17+ | Spark-X2.6 4B | Store release notes and developer demo |
| AIでチャット | iPhone / iPad | Spark-X2.5 / X2.6 · 4B / 1.7B | Official store model list |
| LocalEngine: Think Tank | iPhone / iPad · iOS 17+ | Spark-X2.6 4B | Historical store release notes |
| Local-LLM (Leo00703) | Android 11+ · arm64 | Spark-X2.5 / X2.6 · 1.7B / 4B | Open-source supported-model list |
| Weixuan / 微玄 | Android 14+ · arm64 | Spark-X2.5 4B · Q4_K_M | Open-source model marketplace |
| LocalAI (Apex Creators) | Android | Spark-X2.6 · 4B / 1.7B | Documented app distribution evidence |
| IllAIra CLM | Android 7.0+ · beta | Spark-X2.5 4B | Official historical release notes |

## Enterprise and commercial product examples

Seven entries also appear in the enterprise and commercial product sections of the two companion sites. These categories reflect public integration evidence, not enterprise deployment scale, user counts, or revenue.

| Product | Category |
|---|---|
| PocketPal AI | Mobile app integration |
| LlamaPal | Mobile app integration |
| Local LLM: On-Device (Tony) | Mobile app integration |
| AIでチャット | Mobile app integration |
| LocalEngine: Think Tank | Product integration (historical release) |
| LocalAI (Apex Creators) | Commercial app distribution evidence |
| IllAIra CLM | Beta product integration |

TokenSpark is an official demo. Local-LLM (Leo00703) and Weixuan remain categorized as open-source apps and community ecosystem projects, rather than commercial product examples.

## TokenSpark official Android demo

**Android 8.0+ · Spark-X2.5 · 1.7B / 4B**

Download the APK, then download a model within the app for local chat, writing, and problem solving. The official Android section identifies the existing X2.5 demo and provides an APK and phone screenshots.

**Scope and limitations:** The website's main banner features X2.6, but this Android download is still labeled X2.5. It was not installed in this review; the website headline is not evidence of the APK's model version.

[Official demo](https://tokenspark.xunfei.cn/#android)

![TokenSpark official Android section: the existing Spark X2.5 demo.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/tokenspark.png)

TokenSpark official Android section: the existing Spark X2.5 demo.

## PocketPal AI

**Android / iOS · Spark-X2.6 default model**

On November 5, 2026, XHToken announced that PocketPal AI had made Spark-X2.6 its default model. Download PocketPal AI for iOS or Android. [XHToken announcement](https://huggingface.co/XHToken) · [App Store](https://apps.apple.com/us/app/pocketpal-ai/id6502579498) · [Google Play](https://play.google.com/store/apps/details?id=com.pocketpalai)

**Earlier Spark-X2.5 integration and evaluation.** PocketPal included the official 4B and 1.7B Q4_K_M files in its device recommendations. Web search and webpage reading are separate online features.

The pinned Android and iOS rules list both models. In a web-search evaluation covering 80 recent facts with 399 question variants, the 4B model scored 0.89 and the 1.7B model 0.87; their GGUF files are approximately 2.6 GB and 1.1 GB. Both lie on the accuracy–file-size Pareto frontier.

**Scope and limitations:** Evaluation used the same GGUF files as the mobile app on a workstation, with reasoning disabled, Brave Search, and a five-round limit. The 90% confidence intervals overlap. This is not an offline capability ranking or a measurement of phone latency, battery use, or heat. File size is not runtime memory usage.

[Pinned Android configuration](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.android.json) · [Pinned iOS configuration](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.ios.json) · [Official evaluation and methodology](https://pocketpal.dev/evals/web-search) · [App and downloads](https://github.com/a-ghorbani/pocketpal-ai)

![PocketPal web-search accuracy: 80 recent facts and 90% confidence intervals.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-accuracy.png)

PocketPal web-search accuracy: 80 recent facts and 90% confidence intervals.

![Official PocketPal results for both Spark-X2.5 Q4_K_M models, evaluated with tool use on a workstation.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-table.png)

Official PocketPal results for both Spark-X2.5 Q4_K_M models, evaluated with tool use on a workstation.

![PocketPal accuracy versus GGUF file size; not a measurement of phone memory or battery consumption.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-size.png)

PocketPal accuracy versus GGUF file size; not a measurement of phone memory or battery consumption.

## LlamaPal

**Android 9+ · arm64 · Spark-X2.5 4B**

The developer demonstrated Spark-X2.5 4B running offline on an Android phone and directed users to LlamaPal on Google Play. The post by @vishistvv and its image identify the model and show an in-app model card. The post was published at **2026-10-30 17:07:05 Beijing time** (09:07:05 UTC).

**Scope and limitations:** The poster's 2.4 GB, 4 GB RAM, and approximately 18 words/s figures are developer claims without complete device and test details. They are not independent measurements, and words/s must not be relabeled tokens/s. Google Play lists package `com.vishistv.llamapal` and recommends 6 GB+ RAM for most models. Free chat, optional Pro features, and advertising should be distinguished.

[Developer post](https://x.com/vishistvv/status/2116094527522152863) · [Original image](https://pbs.twimg.com/media/HV3gwOPaYAAjYhU?format=jpg&name=large) · [Google Play](https://play.google.com/store/apps/details?id=com.vishistv.llamapal)

![Original LlamaPal developer poster; speed and resource figures are self-reported and have not been independently reproduced.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/llamapal.jpg)

Original LlamaPal developer poster; speed and resource figures are self-reported and have not been independently reproduced.

## Local LLM: On-Device (Tony)

**iPhone · iOS 17+ · Spark-X2.6 4B**

Runs models locally on iPhone; the Canvas demo generates an interactive page from a chat. Historical App Store v1.3 notes explicitly add Spark X2.6. The Spark-X2.6-4B Canvas post by @TonyZ278264 was published at **2026-10-26 01:56:12 Beijing time** (2026-10-25 17:56:12 UTC).

**Scope and limitations:** The post's “4×” claim lacks a reproducible comparison configuration and is not adopted here. Optional features such as Web Search and model downloads require internet access. Other models' vision and voice capabilities should not be attributed to Spark.

[App Store](https://apps.apple.com/us/app/local-llm-on-device/id6804004948) · [iPhone Canvas demonstration](https://x.com/TonyZ278264/status/2114415748257022091)

![Cover image from the developer’s original iPhone Canvas video; open the source post for the full demonstration.](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/local-llm-canvas.jpg)

Cover image from the developer’s original iPhone Canvas video; open the source post for the full demonstration.

## AIでチャット

**iPhone / iPad · Spark-X2.5 / X2.6 · 4B / 1.7B**

A Japanese offline chat app whose official compatibility list includes both sizes of Spark-X2.5 and X2.6, with optional DFlash support.

At the evidence cutoff, Apple's official lookup response listed v1.0.21, published at **2026-11-03 07:11:53 Beijing time** (2026-11-02 23:11:53 UTC). Its release notes add DSpark draft models for Spark-X2.6 4B and 1.7B.

**Scope and limitations:** DFlash is experimental and disabled by default. It requires a separate draft-model download matched to the target model; the official notes warn that some combinations may be slower. Phone speedups and device compatibility have not been independently tested.

[App Store](https://apps.apple.com/jp/app/id6756705802) · [Official Apple metadata](https://itunes.apple.com/lookup?id=6756705802&country=jp)

## LocalEngine: Think Tank

**iPhone / iPad · iOS 17+ · Spark-X2.6 4B**

A local chat app using Metal-accelerated llama.cpp for on-device inference after model download. Historical App Store v0.6.8 notes explicitly add Spark X2.6 4B, describing an approximately 3.8 GB download and recommending newer devices.

**Scope and limitations:** Spark support is documented in historical release notes. At the evidence cutoff, the lookup response listed v0.7.0, whose latest notes did not repeat the Spark entry. The current in-app catalog has not been checked through installation. The app's stated 3.8 GB download is not directly comparable with PocketPal's X2.5 files.

[App Store release history](https://apps.apple.com/be/app/localengine-think-tank/id6779024828) · [Apple metadata](https://itunes.apple.com/lookup?id=6779024828&country=us)

## Local-LLM (Leo00703)

**Android 11+ · arm64 · Spark-X2.5 / X2.6 · 1.7B / 4B**

An Android app for local GGUF chat, also offering remote connections to LM Studio, Ollama, and llama-server. The pinned README's Supported Models section lists both sizes of both Spark versions and links to release APKs.

**Scope and limitations:** This is a separate project from Tony's iOS Local LLM app. The support list was checked, but the APK was not installed or tested. Remote connection mode is not on-device phone inference.

[Pinned supported-model list](https://github.com/Leo00703/Local-LLM/blob/a19cbf2584f8e4a7879e68b5e5602614f045a8ba/README.md) · [Releases](https://github.com/Leo00703/Local-LLM/releases)

## Weixuan / 微玄

**Android 14+ · arm64 · Spark-X2.5 4B · Q4_K_M**

An Android local AI assistant that downloads GGUF models through its model marketplace and integrates phone tool calls. The pinned README's Model Market lists Spark-X2.5-4B Q4_K_M and explains model download and loading.

**Scope and limitations:** The documented approximately 18 tok/s is the author's report for a specific device and on-demand tool-loading configuration, not an independently reproduced result. Development builds and official store releases are distinct; a self-built debug APK is not an official release.

[Pinned project documentation](https://github.com/YangRQ-2006/Weixuan/blob/142e55dcb683915a54cb9765818395f2924763c1/README_EN.md) · [Project](https://github.com/YangRQ-2006/Weixuan)

## LocalAI (Apex Creators)

**Android · Spark-X2.6 · 4B / 1.7B**

The team distributes Spark GGUF files for LocalAI and states that supported models can be discovered and downloaded within its Android app. The review checked the team's Hugging Face page and the 4B model API; the existing evidence ledger retains pinned model-file evidence for 4B and 1.7B.

**Scope and limitations:** Model-file distribution and the store app's existence are confirmed. The current in-app catalog and on-device execution still need verification. Total app downloads do not measure Spark users.

[Team distribution page](https://huggingface.co/weareapexcreators) · [4B model](https://huggingface.co/weareapexcreators/Spark-X2.6-4B-LocalAI) · [Google Play](https://play.google.com/store/apps/details?id=com.ApexCreator.localaiapp&hl=en_US)

## IllAIra CLM

**Android 7.0+ · beta · Spark-X2.5 4B**

A local chat and personal knowledge/memory tool with an Android APK on its website. The wider product also supports other platforms and online models.

The download page checked on 2026-11-03 explicitly states in its historical notes that v0.1.136 added Spark-X2.5 4B for mobile. The page listed Android beta v0.1.157 at that check.

**Scope and limitations:** Spark support is evidenced by official historical release notes. The current catalog and runtime performance have not been verified by installation. Web, cloud-model, and product-wide features should not be treated as Spark's local capabilities. The historical release's exact publication time was not disclosed and remains unknown.

[Official downloads and release history](https://illaira.com/download) · [Chinese download page](https://illaira.com/zh/download)

## Discovery and updates

The existing GitHub Actions search runs daily at 10:17 Beijing time, combining Spark-X2.5 / X2.6 with Android, iPhone, App Store, Google Play, DSpark, and related terms. Reviews revisit official pages, public model configurations, and original developer posts. The two companion sites maintain discovery records in their enterprise and commercial product daily-search sections. This Wiki has its own evidence-check timestamp; new discoveries require review before inclusion.

The recorded review covers public evidence for 10 apps and preserves six original images: one TokenSpark screenshot, three PocketPal images, one LlamaPal poster, and one cover from the Local LLM video. Search results are not a complete inventory of the web.

Three evidence gaps remain: LocalEngine's current in-app Spark catalog; independent installation and device testing of these apps; and precise publication times for historical pages or releases including PocketPal, Local LLM, LocalEngine, and IllAIra. Both X posts have verified timestamps to the second, and AIでチャット v1.0.21 uses Apple's official second-level timestamp. Missing times are not filled with defaults.

PocketPal's source page does not disclose the exact time of the evaluation rows added on 2026-10-05. Its current description identifies workstation evaluation conditions; the original images are retained here. Generic GGUF clients, unnamed LiteRT tests, and desktop apps are not counted as verified mobile app examples.

Images are original user-provided screenshots and developer media, not redrawn graphics. The LlamaPal poster's speed is a developer claim; the Local LLM cover identifies the original demonstration.

---

## 中文参考

[应用案例总览](https://github.com/XHToken/Spark-X2.6/wiki/Application-Cases#中文)还收录了 Spark 的推理平台、桌面产品、微调工作流和技术评测。

以下保留中文参考内容；英文版为本页主要内容。此次调整语言与顺序，不代表重新核验应用现状。

### Spark 手机 App 应用案例 / Mobile apps

核验截至 **2026-11-03 18:39 北京时间**。

10 个公开手机应用案例；按官方入口、模型配置、商店说明与开发者展示区分，未独立安装实测。检索受搜索引擎索引、平台与分页限制，非全网穷尽。

模型下载通常需要联网；已下载模型的本地聊天与联网搜索分别说明。应用整体的视觉、语音功能不自动属于 Spark 文本模型。

| 应用 | 平台 | Spark 版本 | 证据类型 |
|---|---|---|---|
| TokenSpark 官方 Android 体验版 | Android 8.0+ | Spark-X2.5 · 1.7B / 4B | 官方体验入口 |
| PocketPal AI | Android / iOS | 默认 Spark-X2.6 · Spark-X2.5 4B / 1.7B GGUF | XHToken 公告、应用配置与评测 |
| LlamaPal | Android 9+ · arm64 | Spark-X2.5 4B | 开发者发布与应用展示 |
| Local LLM: On-Device（Tony） | iPhone · iOS 17+ | Spark-X2.6 4B | 商店版本说明与开发者演示 |
| AIでチャット | iPhone / iPad | Spark-X2.5 / X2.6 · 4B / 1.7B | 商店官方模型清单 |
| LocalEngine: Think Tank | iPhone / iPad · iOS 17+ | Spark-X2.6 4B | 商店历史版本说明 |
| Local-LLM（Leo00703） | Android 11+ · arm64 | Spark-X2.5 / X2.6 · 1.7B / 4B | 开源项目明确支持清单 |
| Weixuan / 微玄 | Android 14+ · arm64 | Spark-X2.5 4B · Q4_K_M | 开源项目模型市场 |
| LocalAI（Apex Creators） | Android | Spark-X2.6 · 4B / 1.7B | 已登记应用分发线索 |
| IllAIra CLM | Android 7.0+ · beta | Spark-X2.5 4B | 官方历史版本说明 |

#### 企业与商业产品应用案例

以下 7 项同时收录于两站的企业与商业产品应用案例栏目。分类依据产品接入公开证据，不据此推导企业客户部署规模、用户数量或商业收益。

| 产品 | 栏目分类 |
|---|---|
| PocketPal AI | 手机应用产品接入 |
| LlamaPal | 手机应用产品接入 |
| Local LLM: On-Device（Tony） | 手机应用产品接入 |
| AIでチャット | 手机应用产品接入 |
| LocalEngine: Think Tank | 产品接入（历史版本） |
| LocalAI（Apex Creators） | 商业应用分发线索 |
| IllAIra CLM | Beta 产品接入 |

TokenSpark 属于官方应用体验；Local-LLM（Leo00703）和微玄保留在开源应用与社区生态，暂不归为商业产品案例。


#### TokenSpark 官方 Android 体验版

**Android 8.0+ · Spark-X2.5 · 1.7B / 4B**

下载 APK 后在应用内另行下载模型，用于本地聊天、写作和解题。

官网 Android 区明确标注原有 X2.5 体验版，提供 APK 下载和手机界面截图。

**适用条件：** 官网主视觉为 X2.6，但此 Android 入口仍为 X2.5；未在本轮安装实测，不将网页主标题当作 APK 模型版本。

[官方体验入口](https://tokenspark.xunfei.cn/#android)

![TokenSpark 官网 Android 区：原有 Spark X2.5 体验版。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/tokenspark.png)

TokenSpark 官网 Android 区：原有 Spark X2.5 体验版。

#### PocketPal AI

**Android / iOS · 默认模型 Spark-X2.6**

2026 年 11 月 5 日，XHToken 宣布 PocketPal AI 已将 Spark-X2.6 设为默认模型。iOS 用户可从 App Store 下载，Android 用户可从 Google Play 下载。[XHToken 公告](https://huggingface.co/XHToken) · [App Store](https://apps.apple.com/us/app/pocketpal-ai/id6502579498) · [Google Play](https://play.google.com/store/apps/details?id=com.pocketpalai)

**Spark-X2.5 历史接入与评测。** 两款官方 Q4_K_M 文件（4B、1.7B）进入设备推荐配置。联网搜索与网页阅读是独立联网功能。

固定提交的 Android/iOS 设备规则列出 Spark 两款模型。80 个新近事实（399 种问法）联网搜索评测：4B 0.89、1.7B 0.87，GGUF 文件约 2.6 / 1.1 GB；两款均处于准确率与文件大小的 Pareto 前沿。

**适用条件：** 评测为工作站运行手机同款 GGUF，推理模式关闭，使用 Brave 搜索、5 轮上限；90% 置信区间重叠。不是离线能力排名，未测手机延迟、耗电或发热。文件大小不等于运行内存。

[Android 固定配置](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.android.json) · [iOS 固定配置](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.ios.json) · [官方评测与方法](https://pocketpal.dev/evals/web-search) · [应用与下载](https://github.com/a-ghorbani/pocketpal-ai)

![PocketPal 联网搜索准确率：80 个新近事实，90% 置信区间。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-accuracy.png)

PocketPal 联网搜索准确率：80 个新近事实，90% 置信区间。

![PocketPal 官方评测表：Spark-X2.5 两档 Q4_K_M；属于工作站工具调用评测。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-table.png)

PocketPal 官方评测表：Spark-X2.5 两档 Q4_K_M；属于工作站工具调用评测。

![PocketPal 准确率与 GGUF 文件大小前沿；不是手机运行内存或耗电测量。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-size.png)

PocketPal 准确率与 GGUF 文件大小前沿；不是手机运行内存或耗电测量。

#### LlamaPal

**Android 9+ · arm64 · Spark-X2.5 4B**

开发者展示在安卓手机离线运行 Spark-X2.5 4B，并指引到 Google Play 搜索 LlamaPal。

开发者 @vishistvv 原帖与配图明确写出模型名称及应用内模型卡。原帖北京时间 2026-10-30 17:07:05（原始 UTC 09:07:05）。

**适用条件：** 配图中的 2.4 GB、4 GB RAM、约 18 words/s 为开发者宣传，缺设备与完整测试条件；不转述为独立实测，不把 words/s 当作 tokens/s。Google Play 列出包名 com.vishistv.llamapal，建议多数模型使用 6GB+ RAM；免费聊天与可选 Pro/广告区分。

[开发者原帖](https://x.com/vishistvv/status/2116094527522152863) · [原始配图](https://pbs.twimg.com/media/HV3gwOPaYAAjYhU?format=jpg&name=large) · [Google Play 正式入口](https://play.google.com/store/apps/details?id=com.vishistv.llamapal)

![LlamaPal 开发者原始海报：其中速度与资源数字为作者自述，未独立复测。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/llamapal.jpg)

LlamaPal 开发者原始海报：其中速度与资源数字为作者自述，未独立复测。

#### Local LLM: On-Device（Tony）

**iPhone · iOS 17+ · Spark-X2.6 4B**

在 iPhone 本地运行模型，Canvas 演示从聊天生成可交互页面。

App Store v1.3 历史说明明确新增 Spark X2.6；@TonyZ278264 的 Spark-X2.6-4B Canvas 原帖时间为北京时间 2026-10-26 01:56:12（原始 10-25 17:56:12 UTC）。

**适用条件：** 原帖“4×”缺可复核的对照配置，本页不采用该速度结论。Web Search 等可选功能联网，模型下载也需联网；不要把其他模型的视觉、语音能力转给 Spark。

[App Store](https://apps.apple.com/us/app/local-llm-on-device/id6804004948) · [iPhone Canvas 原帖](https://x.com/TonyZ278264/status/2114415748257022091)

![Local LLM 开发者 iPhone Canvas 原视频封面，点击原帖查看完整演示。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/local-llm-canvas.jpg)

Local LLM 开发者 iPhone Canvas 原视频封面，点击原帖查看完整演示。

#### AIでチャット

**iPhone / iPad · Spark-X2.5 / X2.6 · 4B / 1.7B**

日文离线聊天应用，官方兼容模型清单列出两个版本的两档 Spark 模型，并提供可选 DFlash。

Apple lookup 官方响应当前 v1.0.21，发布时间北京时间 2026-11-03 07:11:53（原始 11-02 23:11:53 UTC）；更新说明新增 Spark-X2.6 4B / 1.7B 的 DSpark 草稿模型。

**适用条件：** DFlash 为实验性功能，默认关闭，需另下草稿并匹配目标模型；官方说明部分组合可能变慢。未独立验证手机提速和实际兼容设备。

[App Store](https://apps.apple.com/jp/app/id6756705802) · [Apple 官方元数据](https://itunes.apple.com/lookup?id=6756705802&country=jp)

#### LocalEngine: Think Tank

**iPhone / iPad · iOS 17+ · Spark-X2.6 4B**

本地聊天应用，Metal 加速 llama.cpp，下载模型后在端侧推理。

App Store 历史 v0.6.8 说明明确新增 Spark X2.6 4B，列出约 3.8 GB 下载并建议较新设备。

**适用条件：** Spark 证据来自历史版本说明；最新 lookup 已为 v0.7.0，最新说明未重列 Spark。未安装核对当前目录；3.8 GB 是该应用说明值，不与 PocketPal 的 X2.5 文件直接比较。

[App Store 历史说明](https://apps.apple.com/be/app/localengine-think-tank/id6779024828) · [当前 Apple 元数据](https://itunes.apple.com/lookup?id=6779024828&country=us)

#### Local-LLM（Leo00703）

**Android 11+ · arm64 · Spark-X2.5 / X2.6 · 1.7B / 4B**

安卓本地 GGUF 聊天应用，另提供远端 LM Studio / Ollama / llama-server 连接。

固定提交 README 的 Supported Models 列出 Spark 两个版本的两档模型，提供 Releases APK 入口。

**适用条件：** 这是另一独立项目，与 Tony 的 iOS Local LLM 区分。支持清单已核，未安装 APK 实测；远端连接模式不能称手机本地推理。

[固定支持清单](https://github.com/Leo00703/Local-LLM/blob/a19cbf2584f8e4a7879e68b5e5602614f045a8ba/README.md) · [发行版本](https://github.com/Leo00703/Local-LLM/releases)

#### Weixuan / 微玄

**Android 14+ · arm64 · Spark-X2.5 4B · Q4_K_M**

安卓本地 AI 助手，通过应用模型市场下载 GGUF，并结合手机工具调用。

固定提交 README 的 Model Market 列出 Spark-X2.5-4B Q4_K_M，并给出模型下载和加载流程。

**适用条件：** 文档中约 18 tok/s 为作者特定设备/按需工具加载设置报告，未独立复测；项目开发构建与正式商店产品区分，不将自编 debug APK 当作正式发行。

[固定项目说明](https://github.com/YangRQ-2006/Weixuan/blob/142e55dcb683915a54cb9765818395f2924763c1/README_EN.md) · [项目入口](https://github.com/YangRQ-2006/Weixuan)

#### LocalAI（Apex Creators）

**Android · Spark-X2.6 · 4B / 1.7B**

团队发布适用于 LocalAI 的 Spark GGUF，并说明支持模型可在其安卓应用内发现和下载。

本轮补核团队 HF 主页和 4B 模型 API；既有台账保留 4B / 1.7B 固定版本模型文件证据。

**适用条件：** 模型文件分发与商店应用存在已确认，仍缺本轮应用内目录和实机运行核验；整个应用下载量不代表 Spark 用户数。

[团队分发说明](https://huggingface.co/weareapexcreators) · [4B 模型](https://huggingface.co/weareapexcreators/Spark-X2.6-4B-LocalAI) · [Google Play](https://play.google.com/store/apps/details?id=com.ApexCreator.localaiapp&hl=en_US)

#### IllAIra CLM

**Android 7.0+ · beta · Spark-X2.5 4B**

本地聊天与个人知识/记忆工具，官网提供 Android APK；应用同时支持其他平台与联网模型。

2026-11-03 官网下载页的历史说明明确：v0.1.136 新增 Spark-X2.5 4B 手机端模型。当前下载页显示 Android beta v0.1.157。

**适用条件：** Spark 支持证据为官方历史版本说明，未安装核验当前目录和运行表现；不把网页版、云端模型或整体产品功能当作 Spark 本地能力。历史版本具体发布时间未披露，保留空缺。

[官方下载与历史说明](https://illaira.com/download) · [中文入口](https://illaira.com/zh/download)

#### 检索与更新

每日检索沿用北京时间 10:17 的 GitHub Actions，覆盖 Spark-X2.5 / X2.6 与 Android、iPhone、App Store、Google Play、DSpark 等组合词，并复查官方页面、公开模型配置和开发者原帖。两站“企业与商业产品 · 每日检索”持续更新发现记录；本 Wiki 的人工核验案例有独立核验时间，新发现须复核后收录。

本轮完成 10 个案例的公开证据整理，6 张原图留存（TokenSpark 1 张、PocketPal 3 张、LlamaPal 1 张、Local LLM 原视频封面 1 张）。搜索引擎结果不是全网全集。

仍待补充 3 类证据：LocalEngine 当前应用内 Spark 目录；本页应用的独立安装与设备测试；PocketPal、Local LLM、LocalEngine、IllAIra 等历史页面/版本的精确发布时间。X 两条原帖时间已核实到秒；AIでチャット v1.0.21 使用 Apple 官方秒级发布时间。历史页面缺时分时不填默认时间。

PocketPal 原页未披露 2026-10-05 新增评测行的具体时分；当前页面说明工作站评测条件，本页保留原图。其他通用 GGUF 客户端、未具名 LiteRT 测试与桌面应用不按已核手机 App 案例收录。

图片来自用户提供的真实截图和开发者原始媒体，未重画。LlamaPal 海报内的速度为开发者自述，Local LLM 封面仅用于定位原演示。
