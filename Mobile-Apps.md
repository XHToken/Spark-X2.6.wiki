# Spark 手机 App 应用案例 / Mobile apps

核验截至 **2026-11-03 18:39 北京时间**。

10 个公开手机应用案例；按官方入口、模型配置、商店说明与开发者展示区分，未独立安装实测。检索受搜索引擎索引、平台与分页限制，非全网穷尽。

模型下载通常需要联网；已下载模型的本地聊天与联网搜索分别说明。应用整体的视觉、语音功能不自动属于 Spark 文本模型。

| 应用 | 平台 | Spark 版本 | 证据类型 |
|---|---|---|---|
| TokenSpark 官方 Android 体验版 | Android 8.0+ | Spark-X2.5 · 1.7B / 4B | 官方体验入口 |
| PocketPal AI | Android / iOS | Spark-X2.5 · 4B / 1.7B · Q4_K_M | 应用配置与官方评测 |
| LlamaPal | Android 9+ · arm64 | Spark-X2.5 4B | 开发者发布与应用展示 |
| Local LLM: On-Device（Tony） | iPhone · iOS 17+ | Spark-X2.6 4B | 商店版本说明与开发者演示 |
| AIでチャット | iPhone / iPad | Spark-X2.5 / X2.6 · 4B / 1.7B | 商店官方模型清单 |
| LocalEngine: Think Tank | iPhone / iPad · iOS 17+ | Spark-X2.6 4B | 商店历史版本说明 |
| Local-LLM（Leo00703） | Android 11+ · arm64 | Spark-X2.5 / X2.6 · 1.7B / 4B | 开源项目明确支持清单 |
| Weixuan / 微玄 | Android 14+ · arm64 | Spark-X2.5 4B · Q4_K_M | 开源项目模型市场 |
| LocalAI（Apex Creators） | Android | Spark-X2.6 · 4B / 1.7B | 已登记应用分发线索 |
| IllAIra CLM | Android 7.0+ · beta | Spark-X2.5 4B | 官方历史版本说明 |

## 企业与商业产品应用案例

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


## TokenSpark 官方 Android 体验版

**Android 8.0+ · Spark-X2.5 · 1.7B / 4B**

下载 APK 后在应用内另行下载模型，用于本地聊天、写作和解题。

官网 Android 区明确标注原有 X2.5 体验版，提供 APK 下载和手机界面截图。

**适用条件：** 官网主视觉为 X2.6，但此 Android 入口仍为 X2.5；未在本轮安装实测，不将网页主标题当作 APK 模型版本。

[官方体验入口](https://tokenspark.xunfei.cn/#android)

![TokenSpark 官网 Android 区：原有 Spark X2.5 体验版。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/tokenspark.png)

TokenSpark 官网 Android 区：原有 Spark X2.5 体验版。

## PocketPal AI

**Android / iOS · Spark-X2.5 · 4B / 1.7B · Q4_K_M**

本地 AI 助手，两款官方 GGUF 进入设备推荐配置；联网搜索与网页阅读是独立联网功能。

固定提交的 Android/iOS 设备规则列出 Spark 两款模型。80 个新近事实（399 种问法）联网搜索评测：4B 0.89、1.7B 0.87，GGUF 文件约 2.6 / 1.1 GB；两款均处于准确率与文件大小的 Pareto 前沿。

**适用条件：** 评测为工作站运行手机同款 GGUF，推理模式关闭，使用 Brave 搜索、5 轮上限；90% 置信区间重叠。不是离线能力排名，未测手机延迟、耗电或发热。文件大小不等于运行内存。

[Android 固定配置](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.android.json) · [iOS 固定配置](https://github.com/a-ghorbani/pocketpal-ai/blob/d67f5a3300e76c98c2090aa8c2052fe1807b53ff/src/store/bundledDeviceRules/rules.ios.json) · [官方评测与方法](https://pocketpal.dev/evals/web-search) · [应用与下载](https://github.com/a-ghorbani/pocketpal-ai)

![PocketPal 联网搜索准确率：80 个新近事实，90% 置信区间。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-accuracy.png)

PocketPal 联网搜索准确率：80 个新近事实，90% 置信区间。

![PocketPal 官方评测表：Spark-X2.5 两档 Q4_K_M；属于工作站工具调用评测。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-table.png)

PocketPal 官方评测表：Spark-X2.5 两档 Q4_K_M；属于工作站工具调用评测。

![PocketPal 准确率与 GGUF 文件大小前沿；不是手机运行内存或耗电测量。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/pocketpal-size.png)

PocketPal 准确率与 GGUF 文件大小前沿；不是手机运行内存或耗电测量。

## LlamaPal

**Android 9+ · arm64 · Spark-X2.5 4B**

开发者展示在安卓手机离线运行 Spark-X2.5 4B，并指引到 Google Play 搜索 LlamaPal。

开发者 @vishistvv 原帖与配图明确写出模型名称及应用内模型卡。原帖北京时间 2026-10-30 17:07:05（原始 UTC 09:07:05）。

**适用条件：** 配图中的 2.4 GB、4 GB RAM、约 18 words/s 为开发者宣传，缺设备与完整测试条件；不转述为独立实测，不把 words/s 当作 tokens/s。Google Play 列出包名 com.vishistv.llamapal，建议多数模型使用 6GB+ RAM；免费聊天与可选 Pro/广告区分。

[开发者原帖](https://x.com/vishistvv/status/2116094527522152863) · [原始配图](https://pbs.twimg.com/media/HV3gwOPaYAAjYhU?format=jpg&name=large) · [Google Play 正式入口](https://play.google.com/store/apps/details?id=com.vishistv.llamapal)

![LlamaPal 开发者原始海报：其中速度与资源数字为作者自述，未独立复测。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/llamapal.jpg)

LlamaPal 开发者原始海报：其中速度与资源数字为作者自述，未独立复测。

## Local LLM: On-Device（Tony）

**iPhone · iOS 17+ · Spark-X2.6 4B**

在 iPhone 本地运行模型，Canvas 演示从聊天生成可交互页面。

App Store v1.3 历史说明明确新增 Spark X2.6；@TonyZ278264 的 Spark-X2.6-4B Canvas 原帖时间为北京时间 2026-10-26 01:56:12（原始 10-25 17:56:12 UTC）。

**适用条件：** 原帖“4×”缺可复核的对照配置，本页不采用该速度结论。Web Search 等可选功能联网，模型下载也需联网；不要把其他模型的视觉、语音能力转给 Spark。

[App Store](https://apps.apple.com/us/app/local-llm-on-device/id6804004948) · [iPhone Canvas 原帖](https://x.com/TonyZ278264/status/2114415748257022091)

![Local LLM 开发者 iPhone Canvas 原视频封面，点击原帖查看完整演示。](https://raw.githubusercontent.com/FenjuFu/xhtoken-images/8e67c2dadf3dee4045e5d6ac1d501e9be47dcc82/images/spark-mobile-apps-20261103/local-llm-canvas.jpg)

Local LLM 开发者 iPhone Canvas 原视频封面，点击原帖查看完整演示。

## AIでチャット

**iPhone / iPad · Spark-X2.5 / X2.6 · 4B / 1.7B**

日文离线聊天应用，官方兼容模型清单列出两个版本的两档 Spark 模型，并提供可选 DFlash。

Apple lookup 官方响应当前 v1.0.21，发布时间北京时间 2026-11-03 07:11:53（原始 11-02 23:11:53 UTC）；更新说明新增 Spark-X2.6 4B / 1.7B 的 DSpark 草稿模型。

**适用条件：** DFlash 为实验性功能，默认关闭，需另下草稿并匹配目标模型；官方说明部分组合可能变慢。未独立验证手机提速和实际兼容设备。

[App Store](https://apps.apple.com/jp/app/id6756705802) · [Apple 官方元数据](https://itunes.apple.com/lookup?id=6756705802&country=jp)

## LocalEngine: Think Tank

**iPhone / iPad · iOS 17+ · Spark-X2.6 4B**

本地聊天应用，Metal 加速 llama.cpp，下载模型后在端侧推理。

App Store 历史 v0.6.8 说明明确新增 Spark X2.6 4B，列出约 3.8 GB 下载并建议较新设备。

**适用条件：** Spark 证据来自历史版本说明；最新 lookup 已为 v0.7.0，最新说明未重列 Spark。未安装核对当前目录；3.8 GB 是该应用说明值，不与 PocketPal 的 X2.5 文件直接比较。

[App Store 历史说明](https://apps.apple.com/be/app/localengine-think-tank/id6779024828) · [当前 Apple 元数据](https://itunes.apple.com/lookup?id=6779024828&country=us)

## Local-LLM（Leo00703）

**Android 11+ · arm64 · Spark-X2.5 / X2.6 · 1.7B / 4B**

安卓本地 GGUF 聊天应用，另提供远端 LM Studio / Ollama / llama-server 连接。

固定提交 README 的 Supported Models 列出 Spark 两个版本的两档模型，提供 Releases APK 入口。

**适用条件：** 这是另一独立项目，与 Tony 的 iOS Local LLM 区分。支持清单已核，未安装 APK 实测；远端连接模式不能称手机本地推理。

[固定支持清单](https://github.com/Leo00703/Local-LLM/blob/a19cbf2584f8e4a7879e68b5e5602614f045a8ba/README.md) · [发行版本](https://github.com/Leo00703/Local-LLM/releases)

## Weixuan / 微玄

**Android 14+ · arm64 · Spark-X2.5 4B · Q4_K_M**

安卓本地 AI 助手，通过应用模型市场下载 GGUF，并结合手机工具调用。

固定提交 README 的 Model Market 列出 Spark-X2.5-4B Q4_K_M，并给出模型下载和加载流程。

**适用条件：** 文档中约 18 tok/s 为作者特定设备/按需工具加载设置报告，未独立复测；项目开发构建与正式商店产品区分，不将自编 debug APK 当作正式发行。

[固定项目说明](https://github.com/YangRQ-2006/Weixuan/blob/142e55dcb683915a54cb9765818395f2924763c1/README_EN.md) · [项目入口](https://github.com/YangRQ-2006/Weixuan)

## LocalAI（Apex Creators）

**Android · Spark-X2.6 · 4B / 1.7B**

团队发布适用于 LocalAI 的 Spark GGUF，并说明支持模型可在其安卓应用内发现和下载。

本轮补核团队 HF 主页和 4B 模型 API；既有台账保留 4B / 1.7B 固定版本模型文件证据。

**适用条件：** 模型文件分发与商店应用存在已确认，仍缺本轮应用内目录和实机运行核验；整个应用下载量不代表 Spark 用户数。

[团队分发说明](https://huggingface.co/weareapexcreators) · [4B 模型](https://huggingface.co/weareapexcreators/Spark-X2.6-4B-LocalAI) · [Google Play](https://play.google.com/store/apps/details?id=com.ApexCreator.localaiapp&hl=en_US)

## IllAIra CLM

**Android 7.0+ · beta · Spark-X2.5 4B**

本地聊天与个人知识/记忆工具，官网提供 Android APK；应用同时支持其他平台与联网模型。

2026-11-03 官网下载页的历史说明明确：v0.1.136 新增 Spark-X2.5 4B 手机端模型。当前下载页显示 Android beta v0.1.157。

**适用条件：** Spark 支持证据为官方历史版本说明，未安装核验当前目录和运行表现；不把网页版、云端模型或整体产品功能当作 Spark 本地能力。历史版本具体发布时间未披露，保留空缺。

[官方下载与历史说明](https://illaira.com/download) · [中文入口](https://illaira.com/zh/download)

## 检索与更新

每日检索沿用北京时间 10:17 的 GitHub Actions，覆盖 Spark-X2.5 / X2.6 与 Android、iPhone、App Store、Google Play、DSpark 等组合词，并复查官方页面、公开模型配置和开发者原帖。两站“企业与商业产品 · 每日检索”持续更新发现记录；本 Wiki 的人工核验案例有独立核验时间，新发现须复核后收录。

本轮完成 10 个案例的公开证据整理，6 张原图留存（TokenSpark 1 张、PocketPal 3 张、LlamaPal 1 张、Local LLM 原视频封面 1 张）。搜索引擎结果不是全网全集。

仍待补充 3 类证据：LocalEngine 当前应用内 Spark 目录；本页应用的独立安装与设备测试；PocketPal、Local LLM、LocalEngine、IllAIra 等历史页面/版本的精确发布时间。X 两条原帖时间已核实到秒；AIでチャット v1.0.21 使用 Apple 官方秒级发布时间。历史页面缺时分时不填默认时间。

PocketPal 原页未披露 2026-10-05 新增评测行的具体时分；当前页面说明工作站评测条件，本页保留原图。其他通用 GGUF 客户端、未具名 LiteRT 测试与桌面应用不按已核手机 App 案例收录。

图片来自用户提供的真实截图和开发者原始媒体，未重画。LlamaPal 海报内的速度为开发者自述，Local LLM 封面仅用于定位原演示。
