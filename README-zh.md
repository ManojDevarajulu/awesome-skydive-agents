# 精选 Skydive Agent

[![English](https://img.shields.io/badge/English-Click-yellow)](README.md)
[![简体中文](https://img.shields.io/badge/简体中文-点击查看-orange)](README-zh.md)
[![Kordi](https://img.shields.io/badge/Kordi-Realtime_Agent-6d28d9)](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

<p>
  <a href="#desktop-agents"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90_Skydive_agent-40-0f172a?style=flat-square" width="180" alt="40 开源 Skydive agent"></a>
  <a href="#realtime-model-apis"><img src="https://img.shields.io/badge/%E5%AE%9E%E6%97%B6%E6%A8%A1%E5%9E%8B%E6%8E%A5%E5%8F%A3-3-0f172a?style=flat-square" width="123" alt="3 实时模型接口"></a>
  <a href="#benchmarks-and-evaluations"><img src="https://img.shields.io/badge/%E5%9F%BA%E5%87%86-1-0f172a?style=flat-square" width="65" alt="1 基准"></a>
  <br>
  <a href="#reverse-engineering"><img src="https://img.shields.io/badge/%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B%E5%8D%9A%E5%AE%A2-4-0f172a?style=flat-square" width="123" alt="4 逆向工程博客"></a>
  <a href="#embodied-and-robotics"><img src="https://img.shields.io/badge/Skydive_%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BA%94%E7%94%A8-4-0f172a?style=flat-square" width="169" alt="4 Skydive 机器人应用"></a>
</p>

- [动态](#news)
- [从哪里开始](#start-here)
- [社区](#community)
- [项目](#projects)
- [设计模式](#design-patterns)

## <a name="news"></a>动态

- **[2026-12-24]** [Oxidive](https://github.com/nhtera/oxidive) 连发 v0.12.33 和 v0.12.34，加入模型思考间隙的屏幕持续读取、跨会话中断的屏幕记忆、倒计时感知、表单提交前字段复核和 Mac 系统音频监听。
- **[2026-12-24]** [OpenSky](https://github.com/saadkamal/opensky) 连发 v0.9.12 和 v0.9.13，修复 Apple silicon 滚动、加入 GNOME 点击支持、Windows ARM 语音加速和受限网络代理支持。
- **[2026-12-24]** [Dive Makeup](https://github.com/web-casa/divemakeup) 连发 v0.9.0 和 v0.9.1，以北欧雕刻陶瓷风格重新设计界面，加入三态悬浮岛、三合一控制中心、Windows 10 核显回退和个人指令文件。
- **[2026-12-24]** [MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) 发布 Windows 预览版，加入浅色、深色和玻璃主题，修复本地 API 跨站请求安全漏洞。
- **[2026-12-23]** [OpenSky](https://github.com/saadkamal/opensky) 连发 v0.9.10 和 v0.9.11，加入多显示器支持、抗噪拾音和任务执行中对屏幕变化的容错。
- **[2026-12-23]** [Oxidive](https://github.com/nhtera/oxidive) 连发 v0.12.28 到 v0.12.32，加入自适应宽度悬浮条、破坏性操作后的验证确认、删除确认卡片和跨会话中断的长任务记忆。
- **[2026-12-23]** [Dive Makeup](https://github.com/web-casa/divemakeup) 连发 v0.7.12 到 v0.8.0，加入 Linux Wayland 分数缩放、不调模型的网页 URL 解析、深水玻璃风格界面，许可证改为 Apache-2.0。
- **[2026-12-23]** [Kalino](https://github.com/anycua/kalino) v0.2.0 用 Rust 重写核心，整合为单个二进制文件。
- **[2026-12-23]** [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) 连发 v0.15.0 到 v0.18.0，加入经 WebDriverAgent 的 iOS 模式、LG webOS 电视后端和持续规划模式。
- **[2026-12-22]** [Skydive-Neo](https://arxiv.org/abs/2612.36607)，港大、科大、NUS、清华、北大、浙大合作论文，在冻结的 27B VLM 上训练因果音频适配器和 CrossLink 端口，实现 470 ms 全双工桌面控制，在 OSWorld-Verified 上接近 Skydive。
- **[2026-12-22]** [iCode Dive](https://github.com/icodehq/icode-dive) 连发 v0.5.6 到 v0.5.8，加入跨平台无障碍定位和弹性动作循环。
- **[2026-12-21]** [DeskDive](https://github.com/lymvista/DeskDive) 连发 v0.4.1 和 v0.4.2，加入可选的本地录屏、俄语和德语界面、macOS 输入法行内组合和 Windows 前台启动协调。

## <a name="start-here"></a>从哪里开始

| 想要                         | 先看                                                                                                                                                     |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 用的人最多、接任意模型       | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)                                                                                  |
| 一个应用，三个平台都有安装包 | [saadkamal/opensky](https://github.com/saadkamal/opensky)                                                                                                |
| 数据不出本机                 | [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)，或者用本地 Qwen3-VL 2B 的 [saadkamal/opensky](https://github.com/saadkamal/opensky) |
| Linux 优先                   | [lymvista/DeskDive](https://github.com/lymvista/DeskDive)；GNOME Wayland 用 [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive)              |
| 只用 Windows                 | [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive)、[weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit)                                 |
| 建在一条实时语音会话上       | [icodehq/icode-dive](https://github.com/icodehq/icode-dive)、[zicojiao/opendive](https://github.com/zicojiao/opendive)                                   |
| 代码最少、最好读             | [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive)，约 900 行                                                                     |
| 推理服务侧：延迟、打断、GPU  | sgl-project/sglang-omni 里的 [SGLive](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive)                                              |
| 控制机器人而不是桌面         | [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)                                                    |

## <a name="community"></a>社区

- [Kordi：Realtime Agent 社群](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

## <a name="projects"></a>项目

- 🖥️ - [桌面 agent](#desktop-agents)
- 🗣️ - [实时模型接口](#realtime-model-apis)
- 🧱 - [基础组件](#building-blocks)
- 📊 - [基准与评测](#benchmarks-and-evaluations)
- 🪂 - [Skydive 客户端与集成](#skydive-clients-and-integrations)
- 🔬 - [逆向分析](#reverse-engineering)
- 🤖 - [具身与机器人](#embodied-and-robotics)
- 🔁 - [回合制 computer-use agent](#turn-based-computer-use-agents)
- 🎬 - [只有演示、没有代码](#demos-without-code)

### 🖥️ <a name="desktop-agents"></a>桌面 agent

自己实现、不需要 Skydive 账号，能看屏幕、听语音、操作桌面或手机的 agent，按 2026-12-18 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python, Swift | 🍎 🪟 🐧 | 任意（OpenAI、Claude、Gemini、OpenRouter、本地）；Mac 上可用 ChatGPT 登录 | ![stars](https://img.shields.io/github/stars/walidboulanouar/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/walidboulanouar/freefall?style=flat-square&label=updated) |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 🍎 🪟 🐧 | ChatGPT 账号；本地 Qwen3-VL 2B；API 密钥；Gemini / OpenAI 实时会话 | ![stars](https://img.shields.io/github/stars/saadkamal/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/saadkamal/opensky?style=flat-square&label=updated) |
| [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) | Python | 🍎 🪟 🐧 | 任意（OpenAI、Claude、Gemini、OpenRouter、DeepSeek、本地）；ChatGPT 或 Claude 订阅 | ![stars](https://img.shields.io/github/stars/Anil-matcha/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Anil-matcha/open-skydive?style=flat-square&label=updated) |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 🍎 🪟 🐧 | DeepSeek, Gemini Live, Ollama, 任意兼容接口 | ![stars](https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/lymvista/DeskDive?style=flat-square&label=updated) |
| [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 🍎 🪟 🐧 | Qwen, Gemini Live, OpenAI, Ollama | ![stars](https://img.shields.io/github/stars/web-casa/divemakeup?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/web-casa/divemakeup?style=flat-square&label=updated) |
| [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 🍎 🪟 🐧 | 只接实时模型：Qwen-Omni-Realtime, Gemini Live | ![stars](https://img.shields.io/github/stars/icodehq/icode-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/icodehq/icode-dive?style=flat-square&label=updated) |
| [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | Python | 🍎 🪟 🐧 | 仅本地（Ollama） | ![stars](https://img.shields.io/github/stars/EschatiaLabs/localdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/EschatiaLabs/localdive?style=flat-square&label=updated) |
| [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) | JavaScript | 🍎 🪟 🐧 | DeepSeek Vision; OpenAI; 自定义接口 | ![stars](https://img.shields.io/github/stars/Valen-Team/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Valen-Team/open-skydive?style=flat-square&label=updated) |
| [AryaBandhu/jiwa](https://github.com/AryaBandhu/jiwa) | JavaScript | 🍎 🪟 | Gemini；本地命令无需密钥 | ![stars](https://img.shields.io/github/stars/AryaBandhu/jiwa?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AryaBandhu/jiwa?style=flat-square&label=updated) |
| [castor639/airglide](https://github.com/castor639/airglide) | Swift, C# | 🍎 🪟 | OpenAI-compatible, Anthropic, Gemini, 本地文本模型 | ![stars](https://img.shields.io/github/stars/castor639/airglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/castor639/airglide?style=flat-square&label=updated) |
| [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 🍎 | 任意 OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/MiG-NJU/MiniSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/MiG-NJU/MiniSkydive?style=flat-square&label=updated) |
| [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) | Python, CUDA, Swift | 🍎 🐧 | Qwen4-35B-A3B, Inkling 2 Small, DeepSeek-V4.1-Flash-1214, Muse Glimmer 1.5 30B | ![stars](https://img.shields.io/github/stars/Pranjal2041/FlashCUA?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Pranjal2041/FlashCUA?style=flat-square&label=updated) |
| [LarryWg/freedive](https://github.com/LarryWg/freedive) | Kotlin | 📱 | 任意 API 密钥；设备端 Gemini Nano | ![stars](https://img.shields.io/github/stars/LarryWg/freedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/LarryWg/freedive?style=flat-square&label=updated) |
| [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) | Python | 🍎 | 任意 OpenAI Responses 接口，加 0.8B 执行模型 Dexter | ![stars](https://img.shields.io/github/stars/Steelman-Labs/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Steelman-Labs/open-skydive?style=flat-square&label=updated) |
| [zicojiao/opendive](https://github.com/zicojiao/opendive) | Swift | 🍎 | 仅 Gemini Live | ![stars](https://img.shields.io/github/stars/zicojiao/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zicojiao/opendive?style=flat-square&label=updated) |
| [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive) | Swift | 🍎 | Apple Intelligence, Qwen, Ollama; OpenAI, Claude, Gemini | ![stars](https://img.shields.io/github/stars/nafisfaysal/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nafisfaysal/OpenSkydive?style=flat-square&label=updated) |
| [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | Python | 🍎 🐧 | 经 OpenRouter 的任意视觉模型 | ![stars](https://img.shields.io/github/stars/TianyuCodings/NanoSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/TianyuCodings/NanoSkydive?style=flat-square&label=updated) |
| [kenveroworks/benson](https://github.com/kenveroworks/benson) | Swift | 🍎 | 自带密钥 | ![stars](https://img.shields.io/github/stars/kenveroworks/benson?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kenveroworks/benson?style=flat-square&label=updated) |
| [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio) | Python, Swift | 🍎 | GPT-6.1 Terra（推理）、Jev-1.14（决策）、Qwen3 语音 | ![stars](https://img.shields.io/github/stars/bigai-nlco/Doppio?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/bigai-nlco/Doppio?style=flat-square&label=updated) |
| [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) | Python | 🍎 🪟 🐧 | 任意 | ![stars](https://img.shields.io/github/stars/ThinkFlowLab/openSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ThinkFlowLab/openSkydive?style=flat-square&label=updated) |
| [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) | TypeScript | 🍎 🪟 🐧 | Gemini Live, OpenAI Realtime, OpenRouter, 本地 Whisper | ![stars](https://img.shields.io/github/stars/BOT-HARI-01/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/BOT-HARI-01/opendive?style=flat-square&label=updated) |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | JavaScript | 🍎 🪟 | 任意 MCP 客户端 | ![stars](https://img.shields.io/github/stars/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=updated) |
| [AlexanderDetkov/droid](https://github.com/AlexanderDetkov/droid) | Kotlin | 📱 | 免费模型、ChatGPT、Claude | ![stars](https://img.shields.io/github/stars/AlexanderDetkov/droid?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AlexanderDetkov/droid?style=flat-square&label=updated) |
| [Abhishek764/opensky](https://github.com/Abhishek764/opensky) | Python | 🍎 🪟 🐧 | 自选 | ![stars](https://img.shields.io/github/stars/Abhishek764/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Abhishek764/opensky?style=flat-square&label=updated) |
| [elreco/opendive](https://github.com/elreco/opendive) | JavaScript | 🍎 🪟 🐧 | ChatGPT, Gemini Live, 离线 Ollama + Whisper | ![stars](https://img.shields.io/github/stars/elreco/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/elreco/opendive?style=flat-square&label=updated) |
| [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit) | JavaScript, Rust | 🪟 | DeepSeek | ![stars](https://img.shields.io/github/stars/weishuyue/SkydiveKit?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/weishuyue/SkydiveKit?style=flat-square&label=updated) |
| [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) | Swift | 🍎 | OpenRouter | ![stars](https://img.shields.io/github/stars/UllrAI/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/UllrAI/OpenSkydive?style=flat-square&label=updated) |
| [sahilmahendrakar/opendive](https://github.com/sahilmahendrakar/opendive) | Python | — | 未说明 | ![stars](https://img.shields.io/github/stars/sahilmahendrakar/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sahilmahendrakar/opendive?style=flat-square&label=updated) |
| [sourabhsinha396/opendive](https://github.com/sourabhsinha396/opendive) | Rust | — | 已有订阅、本地模型 | ![stars](https://img.shields.io/github/stars/sourabhsinha396/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sourabhsinha396/opendive?style=flat-square&label=updated) |
| [ferdousmikdad/Mikuda](https://github.com/ferdousmikdad/Mikuda) | Rust | 🪟 | Claude、Codex（ChatGPT 订阅）、Gemini、本地 | ![stars](https://img.shields.io/github/stars/ferdousmikdad/Mikuda?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ferdousmikdad/Mikuda?style=flat-square&label=updated) |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | Rust | 🍎 | Gemini Live, OpenAI Realtime, Ollama, Claude, Qwen-VL | ![stars](https://img.shields.io/github/stars/Rikinshah787/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Rikinshah787/open-skydive?style=flat-square&label=updated) |
| [wr-web/openskydive](https://github.com/wr-web/openskydive) | Python | — | 自训 LoRA | ![stars](https://img.shields.io/github/stars/wr-web/openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/wr-web/openskydive?style=flat-square&label=updated) |
| [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive) | Swift | 🍎 | Gemini Live | ![stars](https://img.shields.io/github/stars/abuzar0013/spacedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/abuzar0013/spacedive?style=flat-square&label=updated) |
| [simplexai-labs/linger-skydive](https://github.com/simplexai-labs/linger-skydive) | TypeScript, Swift | 🍎 | OpenAI、Claude、Gemini、Codex CLI、兼容 OpenAI API 的 VLM（含本地模型） | ![stars](https://img.shields.io/github/stars/simplexai-labs/linger-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/simplexai-labs/linger-skydive?style=flat-square&label=updated) |
| [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive) | Python | 🪟 | 未说明 | ![stars](https://img.shields.io/github/stars/Ray-zuo/DeepDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Ray-zuo/DeepDive?style=flat-square&label=updated) |
| [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive) | Swift | 🍎 | 用户自己的 Codex 或 Claude agent | ![stars](https://img.shields.io/github/stars/Nexting-ai/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Nexting-ai/open-skydive?style=flat-square&label=updated) |
| [yang-yizhe/OpenDive](https://github.com/yang-yizhe/OpenDive) | Swift | 🍎 | 自带密钥 | ![stars](https://img.shields.io/github/stars/yang-yizhe/OpenDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/yang-yizhe/OpenDive?style=flat-square&label=updated) |
| [starixs/SeedDive](https://github.com/starixs/SeedDive) | Python | 🍎 | Doubao Seed | ![stars](https://img.shields.io/github/stars/starixs/SeedDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/starixs/SeedDive?style=flat-square&label=updated) |
| [galfrevn/airflow](https://github.com/galfrevn/airflow) | Python, Swift | 🍎 | Ollama, LM Studio, OpenRouter, Anthropic, Gemini Live, OpenAI Realtime | ![stars](https://img.shields.io/github/stars/galfrevn/airflow?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/galfrevn/airflow?style=flat-square&label=updated) |
| [anycua/kalino](https://github.com/anycua/kalino) | Python, Swift | 🍎 🐧 | ChatGPT 登录、Claude、DeepSeek、Gemini、OpenAI、自托管 Qwen4 | ![stars](https://img.shields.io/github/stars/anycua/kalino?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/anycua/kalino?style=flat-square&label=updated) |
| [nhtera/oxidive](https://github.com/nhtera/oxidive) | Rust, Swift | 🍎 | Gemini Live（默认）；任意兼容 OpenAI 的 API，含本地 Ollama / LM Studio；已登录的 Claude Code 或 Codex | ![stars](https://img.shields.io/github/stars/nhtera/oxidive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nhtera/oxidive?style=flat-square&label=updated) |

### 🗣️ <a name="realtime-model-apis"></a>实时模型接口

接收流式音频和视频、返回语音和工具调用的会话接口，上面不少 agent 直接建在它们之上。

- [Gemini Live API](https://ai.google.dev/gemini-api/docs/live) - 与 Gemini 的双向 WebSocket 会话，支持音频、视频和工具调用。
- [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime) - 经 WebRTC 或 WebSocket 的低延迟语音对语音会话。
- [Qwen-Omni-Realtime](https://help.aliyun.com/zh/model-studio/realtime) - 阿里云百炼的实时多模态会话。

### 🧱 <a name="building-blocks"></a>基础组件

Skydive agent 的组成部件，本身不是完整的 agent：推理服务框架、computer-use 驱动、屏幕解析器。

- [sgl-project/sglang-omni](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive) - SGLive，SGLang-Omni 推理框架里的示例：自建的 Qwen3-ASR 转写、27B 模型分流，执行可换任意视觉模型；用户一开口就暂停执行；带详细实测和推理服务侧的缺口清单。
- [trycua/cua](https://github.com/trycua/cua) - computer-use 驱动、跨系统沙箱和基准，好几个 agent 用它的 `cua-driver`。
- [microsoft/OmniParser](https://github.com/microsoft/OmniParser) - 把截图解析成结构化元素，给纯视觉 agent 用。
- [OpenGCUA/SkyBridge](https://github.com/OpenGCUA/SkyBridge) - 协议桥接工具与 Rust 服务端套件（`sky-bridge-protocol`、`sky-bridge-server-kit`），把官方 macOS `Skydive.app` 经 WebRTC、DataChannel、H.264 `stime` SEI 和 Opus 路由到任意自定义 agent server，支持一键切回官方并内置轨迹回放查看器。
- [HUST-AI-HYZ/memory-for-skydive](https://github.com/HUST-AI-HYZ/memory-for-skydive) - 给 Skydive 类桌面 agent 加长期记忆，基于 [MIRIX](https://github.com/Mirix-AI/MIRIX)，可接 Freefall、OpenSky、Open-Skydive、DeskDive 和 openskydive。

### 📊 <a name="benchmarks-and-evaluations"></a>基准与评测

在"时机决定成败"的任务上给 agent 打分的基准。

- [Realtime-Bench](https://realtimeagents.org/) - 对已部署 agent 做端到端评测的基准，任务都有时效、需要交互。1.5 版共 15 个任务，工作、生活、娱乐各 5 个，覆盖 13 个领域，例如空中交通管制、IT 运维、家庭安防、方块下落类游戏。agent 操作时应用一直在变，只有在用户要的结果仍然来得及时做到才算成功，所以 harness 的设计和推理延迟都会计入成绩。（[排行榜](https://realtimeagents.org/leaderboard/)、[论文](https://arxiv.org/abs/2610.22155)、[代码](https://github.com/RealtimeAgents/Realtime-Bench)）

### 🪂 <a name="skydive-clients-and-integrations"></a>Skydive 客户端与集成

接 OpenAI 官方 Skydive 服务的客户端和工具，仍需要有 Skydive 权限的 ChatGPT 账号，不是替代品。📱 表示安卓。

| 项目 | 语言 | 做什么 | 平台 | 最新 |
| --- | --- | --- | --- | --- |
| [fundotinc/joyride](https://github.com/fundotinc/joyride) | Kotlin | 安卓 13 以上使用 Skydive | 📱 | ![stars](https://img.shields.io/github/stars/fundotinc/joyride?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fundotinc/joyride?style=flat-square&label=updated) |
| [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) | Rust | Linux、Windows、安卓上的 Skydive WebRTC 客户端 | 🪟 🐧 📱 | ![stars](https://img.shields.io/github/stars/colonelpanic8/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/colonelpanic8/freefall?style=flat-square&label=updated) |
| [Samraaj/Pocketdive](https://github.com/Samraaj/Pocketdive) | TypeScript | 在手机浏览器里用 Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/Samraaj/Pocketdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Samraaj/Pocketdive?style=flat-square&label=updated) |
| [PallavAg/skydive-mac-cli](https://github.com/PallavAg/skydive-mac-cli) | Swift | macOS 命令行，返回 JSON | 🍎 | ![stars](https://img.shields.io/github/stars/PallavAg/skydive-mac-cli?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PallavAg/skydive-mac-cli?style=flat-square&label=updated) |
| [OttoOps/opendyv](https://github.com/OttoOps/opendyv) | Rust | 跨平台 Rust 客户端 | 🍎 🪟 🐧 | ![stars](https://img.shields.io/github/stars/OttoOps/opendyv?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OttoOps/opendyv?style=flat-square&label=updated) |
| [Envious-Labs-LLC/skydive-skill](https://github.com/Envious-Labs-LLC/skydive-skill) | Python | Claude Code skill | 🍎 | ![stars](https://img.shields.io/github/stars/Envious-Labs-LLC/skydive-skill?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Envious-Labs-LLC/skydive-skill?style=flat-square&label=updated) |
| [octer-ai/skydive_worker](https://github.com/octer-ai/skydive_worker) | Python | 飞书工作台和任务队列，接 Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/octer-ai/skydive_worker?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/octer-ai/skydive_worker?style=flat-square&label=updated) |

### 🔬 <a name="reverse-engineering"></a>逆向分析

记录 Skydive 内部如何工作的笔记和工具：协议、命令语言、截屏管线。

- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc) - ESP32-S3 固件，经 USB 接管 Windows；附 Skydive 协议研究和 WebRTC 工具。
- [leezhuuuuu/Skydive-Research](https://github.com/leezhuuuuu/Skydive-Research) - 研究资料，仓库没有描述。
- [ClementineY/inside-skydive](https://github.com/ClementineY/inside-skydive) - 跨两个 ChatGPT 版本的逆向笔记：Swift 元数据、命令分发、WebRTC 设置、任务存储，附字节偏移。
- [aezizhu/skydive-reverse-engineering](https://github.com/aezizhu/skydive-reverse-engineering) - 架构、协议、命令语言、截屏管线的逆向笔记。

### 🤖 <a name="embodied-and-robotics"></a>具身与机器人

让 computer-use agent 去控制机器人和仿真器、而不是桌面的实验。

- [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) - 用 computer-use agent 控制机器人的实验和演示合集。
- [ShengqianChen/Skydive-Humanoid](https://github.com/ShengqianChen/Skydive-Humanoid) - 浏览器任务：让 Skydive 在 MuJoCo 里控制 Unitree G1。
- [HexaFuture/SkyRUA](https://github.com/HexaFuture/SkyRUA) - 把 Skydive 当作操作机器人的 agent。
- [619lyz/skydive-in-robotics](https://github.com/619lyz/skydive-in-robotics) - 只看双路相机画面、只用屏幕控件，测 Skydive 能否完成机械臂仿真任务。

### 🔁 <a name="turn-based-computer-use-agents"></a>回合制 computer-use agent

Skydive 之前就有的"截图、思考、点击"循环，没有实时语音。上面不少项目在致谢里提到它们。

| 项目 | 语言 | 最新 |
| --- | --- | --- |
| [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter) | Rust | ![stars](https://img.shields.io/github/stars/openinterpreter/openinterpreter?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/openinterpreter/openinterpreter?style=flat-square&label=updated) |
| [simular-ai/Agent-S](https://github.com/simular-ai/Agent-S) | Swift | ![stars](https://img.shields.io/github/stars/simular-ai/Agent-S?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/simular-ai/Agent-S?style=flat-square&label=updated) |
| [OthersideAI/self-operating-computer](https://github.com/OthersideAI/self-operating-computer) | Python | ![stars](https://img.shields.io/github/stars/OthersideAI/self-operating-computer?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OthersideAI/self-operating-computer?style=flat-square&label=updated) |
| [farzaa/clicky](https://github.com/farzaa/clicky) | Swift | ![stars](https://img.shields.io/github/stars/farzaa/clicky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/farzaa/clicky?style=flat-square&label=updated) |
| [google-gemini/computer-use-preview](https://github.com/google-gemini/computer-use-preview) | Python | ![stars](https://img.shields.io/github/stars/google-gemini/computer-use-preview?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/google-gemini/computer-use-preview?style=flat-square&label=updated) |
| [iFurySt/open-computer-use](https://github.com/iFurySt/open-computer-use) | Swift | ![stars](https://img.shields.io/github/stars/iFurySt/open-computer-use?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/iFurySt/open-computer-use?style=flat-square&label=updated) |
| [e2b-dev/open-computer-use](https://github.com/e2b-dev/open-computer-use) | Python | ![stars](https://img.shields.io/github/stars/e2b-dev/open-computer-use?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/e2b-dev/open-computer-use?style=flat-square&label=updated) |

### 🎬 <a name="demos-without-code"></a>只有演示、没有代码

只在视频或帖子里展示过、没有公开代码或权重的系统。

- [Skysurf](https://x.com/jianxliao/status/2133736734785433688) - Singular Intelligence 的研究原型：一个 4B 模型原生全双工，同时看、听、动手，跑在一张 A100 上。视频里新点出现到点击的中位时间 86.6 毫秒；视频标注为合成语音、重放或模拟计时。代码、权重、论文都没公开。

## <a name="design-patterns"></a>设计模式

各项目反复用到的几种做法，例子不求完整。

| 做法                 | 怎么做                                                                                           | 例子                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 没说完就开始         | 用已稳定的转写先做规划，或每写完一条命令就执行；有的在拿到最终转写前只放行可撤销的动作。         | [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive)、[MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)                                                                                       |
| 用户插话就停         | 用户一开口，执行和语音都暂停。                                                                   | [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio)、[SGLive](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)（Live 模式）、[saadkamal/opensky](https://github.com/saadkamal/opensky)                                                                                       |
| 本地快速通道         | 在本地把请求匹配到控件或屏幕文字，不调模型直接执行。                                             | [saadkamal/opensky](https://github.com/saadkamal/opensky)、[nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive)、[castor639/airglide](https://github.com/castor639/airglide)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)                                                                                                                         |
| 防止按旧画面点       | 点击前比对目标周围的像素，给每个动作打上场景版本，或者动作前重新确认控件。                       | [saadkamal/opensky](https://github.com/saadkamal/opensky)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive)                                                                                                                                                                                                |
| 动手前核对焦点窗口   | 动作发出前，确认最前面的窗口还是 agent 刚才看的那个；变了就不发，重新看屏幕。                    | [icodehq/icode-dive](https://github.com/icodehq/icode-dive)、[elreco/opendive](https://github.com/elreco/opendive)、[saadkamal/opensky](https://github.com/saadkamal/opensky)、[zicojiao/opendive](https://github.com/zicojiao/opendive)                                                                                                                                         |
| 规划模型加小执行模型 | 大模型规划，小模型负责定位、执行或并行回答旁支问题。                                             | [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive)                            |
| 收窄模型的输出       | 把动作变成很短的选择题，或者只给模型一个工具和一套很小的命令语言。                               | [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)、[zicojiao/opendive](https://github.com/zicojiao/opendive)                                                                                                                                                                                                                                                   |
| 核对结果、不重复输入 | 记录输入是否可能已经发出；看不到变化就当作结果未知，不算成功，也不盲目重做；标出点击的实际落点。 | [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio)、[elreco/opendive](https://github.com/elreco/opendive)、[MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)、[BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive)、[saadkamal/opensky](https://github.com/saadkamal/opensky)、[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) |
| 每一步都留记录       | 记下每个动作和它的结果，用户能看到 agent 做了什么、哪一步出了问题。                              | [icodehq/icode-dive](https://github.com/icodehq/icode-dive)、[elreco/opendive](https://github.com/elreco/opendive)、[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)                                                                                                                                                                                          |
| 停下时交代进度       | 任务暂停或中断时，说明已发出几步、下一步是什么（如果知道）、哪一步的结果还没确认。               | [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)、[elreco/opendive](https://github.com/elreco/opendive)                                                                                                                                                                                                                                                     |
| 一条实时会话包办一切 | 音频输入、语音输出、屏幕画面、工具调用都走同一条实时模型会话。                                   | [icodehq/icode-dive](https://github.com/icodehq/icode-dive)、[zicojiao/opendive](https://github.com/zicojiao/opendive)、[abuzar0013/spacedive](https://github.com/abuzar0013/spacedive)                                                                                                                                                                                          |
| 管住出本机的东西     | 涂黑密码框，发第一帧画面前先问，逐次批准点击，或用可撤销的票据授权画面。                         | [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)、[Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive)、[icodehq/icode-dive](https://github.com/icodehq/icode-dive)                              |

## <a name="contributing"></a>参与贡献

欢迎一起完善这份清单！你可以：

- **补充项目**：发现我们漏掉的开源 Skydive agent、模型或工具？直接提 pull request。
- **提供动态**：改变这类 agent 做法的新版本或新结果，可以加到[动态](#news)里。

提交前请先读[贡献指南](CONTRIBUTING.md)，也欢迎来 [Kordi 社群](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)交流。

感谢所有[贡献者](https://github.com/RealtimeAgents/awesome-skydive-agents/graphs/contributors)！
