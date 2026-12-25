# 精选 Skydive Agent

[![English](https://img.shields.io/badge/English-Click-yellow)](README.md)
[![简体中文](https://img.shields.io/badge/简体中文-点击查看-orange)](README-zh.md)
[![Kordi](https://img.shields.io/badge/Kordi-Realtime_Agent-6d28d9)](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

<p>
  <a href="#desktop-agents"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90_Skydive_agent-159-0f172a?style=flat-square" width="180" alt="159 开源 Skydive agent"></a>
  <a href="#realtime-model-apis"><img src="https://img.shields.io/badge/%E5%AE%9E%E6%97%B6%E6%A8%A1%E5%9E%8B%E6%8E%A5%E5%8F%A3-3-0f172a?style=flat-square" width="123" alt="3 实时模型接口"></a>
  <a href="#benchmarks-and-evaluations"><img src="https://img.shields.io/badge/%E5%9F%BA%E5%87%86-4-0f172a?style=flat-square" width="65" alt="4 基准"></a>
  <br>
  <a href="#reverse-engineering"><img src="https://img.shields.io/badge/%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B%E5%8D%9A%E5%AE%A2-4-0f172a?style=flat-square" width="123" alt="4 逆向工程博客"></a>
  <a href="#embodied-and-robotics"><img src="https://img.shields.io/badge/Skydive_%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BA%94%E7%94%A8-13-0f172a?style=flat-square" width="169" alt="13 Skydive 机器人应用"></a>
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
| 只用 Windows                 | [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive)、[deegolol/echo](https://github.com/deegolol/echo)                                 |
| 建在一条实时语音会话上       | [icodehq/icode-dive](https://github.com/icodehq/icode-dive)、[zicojiao/opendive](https://github.com/zicojiao/opendive)                                   |
| 代码最少、最好读             | [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive)，约 900 行                                                                     |
| 推理服务侧：延迟、打断、GPU  | sgl-project/sglang-omni 里的 [SGLive](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive)                                              |
| 控制机器人而不是桌面         | [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)                                                    |

## <a name="community"></a>社区

- [Kordi：Realtime Agent 社群](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

## <a name="projects"></a>项目

- **Agent**
  - 🖥️ - [跨平台 agent](#cross-platform-agents)
  - 🍎 - [Mac agent](#mac-agents)
  - 🪟 - [Windows agent](#windows-agents)
  - 🐧 - [Linux agent](#linux-agents)
  - 📱 - [手机与浏览器 agent](#phone-and-browser-agents)
  - 🔁 - [回合制 computer-use agent](#turn-based-computer-use-agents)
  - 🎬 - [只有演示、没有代码](#demos-without-code)
- **围绕官方 Skydive**
  - 🪂 - [Skydive 客户端与集成](#skydive-clients-and-integrations)
  - 🔬 - [逆向分析](#reverse-engineering)
- **用来搭 agent**
  - 🔌 - [插件与 MCP 服务](#plugins-and-mcp-servers)
  - 🧠 - [开放模型](#open-models)
  - 🗣️ - [实时模型接口](#realtime-model-apis)
  - 🧱 - [基础组件](#building-blocks)
- **评测与研究**
  - 📊 - [基准与评测](#benchmarks-and-evaluations)
  - 🤖 - [具身与机器人](#embodied-and-robotics)
  - 📚 - [其他列表](#other-lists)

<a name="desktop-agents"></a>

### 🖥️ <a name="cross-platform-agents"></a>跨平台 agent

支持 macOS、Windows、Linux 中至少两个的桌面 agent。这一组的 agent 都能看屏幕、动手操作，不需要 Skydive 账号，大多可以用语音指挥。 按 2026-12-25 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android、📲 iOS。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python, Swift | 🍎 🪟 🐧 | 任意（OpenAI、Claude、Gemini、OpenRouter、本地）；Mac 上可用 ChatGPT 登录 | ![stars](https://img.shields.io/github/stars/walidboulanouar/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/walidboulanouar/freefall?style=flat-square&label=updated) |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 🍎 🪟 🐧 | ChatGPT 账号；本地 Qwen3-VL 2B；API 密钥；Gemini / OpenAI 实时会话 | ![stars](https://img.shields.io/github/stars/saadkamal/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/saadkamal/opensky?style=flat-square&label=updated) |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 🍎 🪟 🐧 | DeepSeek, Gemini Live, Ollama, 任意兼容接口 | ![stars](https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/lymvista/DeskDive?style=flat-square&label=updated) |
| [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) | Python | 🍎 🪟 🐧 | 任意（OpenAI、Claude、Gemini、OpenRouter、DeepSeek、本地）；ChatGPT 或 Claude 订阅 | ![stars](https://img.shields.io/github/stars/Anil-matcha/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Anil-matcha/open-skydive?style=flat-square&label=updated) |
| [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 🍎 🪟 🐧 | Qwen, Gemini Live, OpenAI, Ollama | ![stars](https://img.shields.io/github/stars/web-casa/divemakeup?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/web-casa/divemakeup?style=flat-square&label=updated) |
| [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 🍎 🪟 🐧 📱 | 任意 OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/MiG-NJU/MiniSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/MiG-NJU/MiniSkydive?style=flat-square&label=updated) |
| [starixs/SeedDive](https://github.com/starixs/SeedDive) | Python | 🍎 🪟 | 豆包 Seed；自编译版可用任意密钥或本地模型 | ![stars](https://img.shields.io/github/stars/starixs/SeedDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/starixs/SeedDive?style=flat-square&label=updated) |
| [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) | JavaScript | 🍎 🪟 🐧 | DeepSeek Vision; OpenAI; 自定义接口 | ![stars](https://img.shields.io/github/stars/Valen-Team/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Valen-Team/open-skydive?style=flat-square&label=updated) |
| [jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive) | JavaScript | 🍎 🪟 🐧 📱 | OpenAI 或任意 OpenAI 兼容视觉模型 | ![stars](https://img.shields.io/github/stars/jd-opensource/AnyDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/jd-opensource/AnyDive?style=flat-square&label=updated) |
| [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | Python | 🍎 🪟 🐧 | 仅本地（Ollama） | ![stars](https://img.shields.io/github/stars/EschatiaLabs/localdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/EschatiaLabs/localdive?style=flat-square&label=updated) |
| [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 🍎 🪟 🐧 | 默认 MiniMax；可选 Qwen-Omni-Realtime、Gemini Live | ![stars](https://img.shields.io/github/stars/icodehq/icode-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/icodehq/icode-dive?style=flat-square&label=updated) |
| [AryaBandhu/jiwa](https://github.com/AryaBandhu/jiwa) | JavaScript | 🍎 🪟 | Gemini；本地命令无需密钥 | ![stars](https://img.shields.io/github/stars/AryaBandhu/jiwa?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AryaBandhu/jiwa?style=flat-square&label=updated) |
| [castor639/airglide](https://github.com/castor639/airglide) | Swift, C# | 🍎 🪟 | OpenAI-compatible, Anthropic, Gemini, 本地文本模型 | ![stars](https://img.shields.io/github/stars/castor639/airglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/castor639/airglide?style=flat-square&label=updated) |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | JavaScript | 🍎 🪟 | 任意 MCP 客户端 | ![stars](https://img.shields.io/github/stars/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=updated) |
| [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) | Python | 🍎 🪟 🐧 | 任意 | ![stars](https://img.shields.io/github/stars/ThinkFlowLab/openSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ThinkFlowLab/openSkydive?style=flat-square&label=updated) |
| [OnlyTerp/TerpPilot](https://github.com/OnlyTerp/TerpPilot) | Python | 🍎 🪟 | Claude, ChatGPT, API 密钥模型, Ollama, LM Studio, vLLM | ![stars](https://img.shields.io/github/stars/OnlyTerp/TerpPilot?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OnlyTerp/TerpPilot?style=flat-square&label=updated) |
| [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) | Python, CUDA, Swift | 🍎 🐧 | Qwen4-35B-A3B, Inkling 2 Small, DeepSeek-V4.1-Flash-1214, Muse Glimmer 1.5 30B | ![stars](https://img.shields.io/github/stars/Pranjal2041/FlashCUA?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Pranjal2041/FlashCUA?style=flat-square&label=updated) |
| [kenveroworks/benson](https://github.com/kenveroworks/benson) | Swift | 🍎 🪟 🐧 | 自带密钥 | ![stars](https://img.shields.io/github/stars/kenveroworks/benson?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kenveroworks/benson?style=flat-square&label=updated) |
| [elreco/opendive](https://github.com/elreco/opendive) | JavaScript | 🍎 🪟 🐧 | ChatGPT, Gemini Live, 离线 Ollama + Whisper | ![stars](https://img.shields.io/github/stars/elreco/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/elreco/opendive?style=flat-square&label=updated) |
| [promptadvisers/hover](https://github.com/promptadvisers/hover) | Rust | 🍎 🪟 🐧 | Codex, Claude Code, Gemini, API 密钥, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/promptadvisers/hover?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/promptadvisers/hover?style=flat-square&label=updated) |
| [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | Python | 🍎 🐧 | 经 OpenRouter 的任意视觉模型 | ![stars](https://img.shields.io/github/stars/TianyuCodings/NanoSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/TianyuCodings/NanoSkydive?style=flat-square&label=updated) |
| [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) | TypeScript | 🍎 🪟 🐧 | Gemini Live, OpenAI Realtime, OpenRouter, 本地 Whisper | ![stars](https://img.shields.io/github/stars/BOT-HARI-01/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/BOT-HARI-01/opendive?style=flat-square&label=updated) |
| [Abhishek764/opensky](https://github.com/Abhishek764/opensky) | Python | 🍎 🪟 🐧 | 自选 | ![stars](https://img.shields.io/github/stars/Abhishek764/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Abhishek764/opensky?style=flat-square&label=updated) |
| [prasanthsasikumar/openclicky](https://github.com/prasanthsasikumar/openclicky) | C# | 🍎 🪟 🐧 | Claude, OpenAI, Gemini, OpenRouter, Codex, Ollama (Windows) | ![stars](https://img.shields.io/github/stars/prasanthsasikumar/openclicky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/prasanthsasikumar/openclicky?style=flat-square&label=updated) |
| [zejazefugob456-ctrl/lingyu](https://github.com/zejazefugob456-ctrl/lingyu) | JavaScript | 🍎 🪟 | Codex, OpenAI, Gemini, DeepSeek | ![stars](https://img.shields.io/github/stars/zejazefugob456-ctrl/lingyu?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zejazefugob456-ctrl/lingyu?style=flat-square&label=updated) |
| [sourabhsinha396/opendive](https://github.com/sourabhsinha396/opendive) | Rust | 🍎 🪟 | 已有订阅、本地模型 | ![stars](https://img.shields.io/github/stars/sourabhsinha396/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sourabhsinha396/opendive?style=flat-square&label=updated) |
| [HenriGrimm/Kelpie](https://github.com/HenriGrimm/Kelpie) | TypeScript | 🍎 🪟 | Qwen4-35B-A3B, Qwen3.5-9B 经 llama.cpp | ![stars](https://img.shields.io/github/stars/HenriGrimm/Kelpie?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/HenriGrimm/Kelpie?style=flat-square&label=updated) |
| [wr-web/openskydive](https://github.com/wr-web/openskydive) | Python | 🍎 🪟 🐧 | 自训 LoRA | ![stars](https://img.shields.io/github/stars/wr-web/openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/wr-web/openskydive?style=flat-square&label=updated) |
| [nickvasilescu/open-sky](https://github.com/nickvasilescu/open-sky) | TypeScript | 🍎 🐧 | GPT-Live-1.2, orgo-agent | ![stars](https://img.shields.io/github/stars/nickvasilescu/open-sky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nickvasilescu/open-sky?style=flat-square&label=updated) |
| [priyanshusaini105/paraglide](https://github.com/priyanshusaini105/paraglide) | Rust | 🪟 🐧 | OpenRouter; Groq, Gemini, OpenAI, Anthropic, Ollama | ![stars](https://img.shields.io/github/stars/priyanshusaini105/paraglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/priyanshusaini105/paraglide?style=flat-square&label=updated) |
| [GeekLuffy/ZeroDrag](https://github.com/GeekLuffy/ZeroDrag) | Rust | 🪟 🐧 | Gemini, OpenAI, Anthropic, OpenRouter, DeepSeek, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/GeekLuffy/ZeroDrag?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/GeekLuffy/ZeroDrag?style=flat-square&label=updated) |
| [kingcharleslzy-ai/deepfall](https://github.com/kingcharleslzy-ai/deepfall) | Swift | 🍎 🪟 | DeepSeek Flash | ![stars](https://img.shields.io/github/stars/kingcharleslzy-ai/deepfall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kingcharleslzy-ai/deepfall?style=flat-square&label=updated) |
| [Alezander9/OpenDive](https://github.com/Alezander9/OpenDive) | Go | 🍎 🪟 | OpenAI, Claude, Gemini, MiniMax, DeepSeek | ![stars](https://img.shields.io/github/stars/Alezander9/OpenDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Alezander9/OpenDive?style=flat-square&label=updated) |
| [PansaLegrand/open-source-skydive](https://github.com/PansaLegrand/open-source-skydive) | Rust | 🍎 🪟 | gpt-6-sol 经 Kie, 其他 Responses 服务; Gemini Live 指引 | ![stars](https://img.shields.io/github/stars/PansaLegrand/open-source-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PansaLegrand/open-source-skydive?style=flat-square&label=updated) |
| [ml-rust/gliderun](https://github.com/ml-rust/gliderun) | Rust | 🍎 🪟 🐧 | Ollama, Blazr, Claude, OpenAI, Gemini, OpenRouter, Codex | ![stars](https://img.shields.io/github/stars/ml-rust/gliderun?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ml-rust/gliderun?style=flat-square&label=updated) |
| [arpitjain099/parachute](https://github.com/arpitjain099/parachute) | Python | 🍎 🪟 | Qwen3 4B 经 Ollama, OpenRouter（可选） | ![stars](https://img.shields.io/github/stars/arpitjain099/parachute?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/arpitjain099/parachute?style=flat-square&label=updated) |
| [yoni2528/george](https://github.com/yoni2528/george) | Rust | 🍎 🪟 📱 | Claude Code, Codex, Grok, Antigravity, OpenCode | ![stars](https://img.shields.io/github/stars/yoni2528/george?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/yoni2528/george?style=flat-square&label=updated) |
| [VishalRaut2106/mitra](https://github.com/VishalRaut2106/mitra) | JavaScript | 🍎 🪟 🐧 | Gemini Live, OpenAI Realtime, OpenRouter, DeepSeek, Ollama | ![stars](https://img.shields.io/github/stars/VishalRaut2106/mitra?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/VishalRaut2106/mitra?style=flat-square&label=updated) |
| [HosniBelfeki/actilo](https://github.com/HosniBelfeki/actilo) | Go | 🍎 🪟 🐧 | OpenAI, Anthropic, Gemini, OpenRouter, Vercel AI Gateway, Ollama | ![stars](https://img.shields.io/github/stars/HosniBelfeki/actilo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/HosniBelfeki/actilo?style=flat-square&label=updated) |
| [isonlycoolie/starfall](https://github.com/isonlycoolie/starfall) | Rust | 🍎 🪟 | Claude Code, Codex, OpenAI, Gemini, DeepSeek, Ollama | ![stars](https://img.shields.io/github/stars/isonlycoolie/starfall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/isonlycoolie/starfall?style=flat-square&label=updated) |
| [ppmpreetham/plonk](https://github.com/ppmpreetham/plonk) | Rust | 🍎 🪟 🐧 | Claude Code, Codex, OpenAI, Google, OpenRouter, Ollama 等 | ![stars](https://img.shields.io/github/stars/ppmpreetham/plonk?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ppmpreetham/plonk?style=flat-square&label=updated) |
| [okyssta/opendive](https://github.com/okyssta/opendive) | Python | 🍎 🪟 🐧 | OpenAI, Anthropic, OpenRouter, Ollama, LM Studio, 另有 40 多家 | ![stars](https://img.shields.io/github/stars/okyssta/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/okyssta/opendive?style=flat-square&label=updated) |
| [hasanyahsitr/opendive](https://github.com/hasanyahsitr/opendive) | Python | 🍎 🪟 | ChatGPT 经 Codex, OpenAI, Claude, Gemini, Ollama | ![stars](https://img.shields.io/github/stars/hasanyahsitr/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/hasanyahsitr/opendive?style=flat-square&label=updated) |
| [ReallyFloppyPenguin/UltraDive](https://github.com/ReallyFloppyPenguin/UltraDive) | Python | 🍎 🪟 🐧 | Claude, OpenRouter, Ollama, LM Studio, OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/ReallyFloppyPenguin/UltraDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ReallyFloppyPenguin/UltraDive?style=flat-square&label=updated) |
| [lusknchars/free-dive](https://github.com/lusknchars/free-dive) | JavaScript | 🍎 🪟 🐧 | OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/lusknchars/free-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/lusknchars/free-dive?style=flat-square&label=updated) |
| [HamedMP/scubadive](https://github.com/HamedMP/scubadive) | Swift | 🍎 🪟 🐧 📲 | GPT-Live 1.2, GPT-6 Luna, GPT-6.2 Sol, GPT-6.3 Astra | ![stars](https://img.shields.io/github/stars/HamedMP/scubadive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/HamedMP/scubadive?style=flat-square&label=updated) |
| [itsramananshul/flick](https://github.com/itsramananshul/flick) | Python | 🍎 🪟 🐧 📱 📲 | ChatGPT, Claude, Gemini, OpenRouter, DeepSeek, Ollama | ![stars](https://img.shields.io/github/stars/itsramananshul/flick?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/itsramananshul/flick?style=flat-square&label=updated) |
| [Samad126/veilrig](https://github.com/Samad126/veilrig) | Rust | 🍎 🪟 🐧 | Claude, OpenAI 兼容接口, Gemini, Ollama | ![stars](https://img.shields.io/github/stars/Samad126/veilrig?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Samad126/veilrig?style=flat-square&label=updated) |
| [ramitbuilds/OpenSkydive](https://github.com/ramitbuilds/OpenSkydive) | Python | 🍎 🪟 🐧 | OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Studio, vLLM | ![stars](https://img.shields.io/github/stars/ramitbuilds/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ramitbuilds/OpenSkydive?style=flat-square&label=updated) |
| [sonukumar-87/Cloudy](https://github.com/sonukumar-87/Cloudy) | Swift | 🍎 🪟 🐧 | Qwen （内置）, Ollama, LM Studio, Codex, OpenAI, OpenRouter | ![stars](https://img.shields.io/github/stars/sonukumar-87/Cloudy?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sonukumar-87/Cloudy?style=flat-square&label=updated) |
| [neel542/glide](https://github.com/neel542/glide) | Swift | 🍎 🪟 | LM Studio (Qwen4, Holo-3.1), Claude, ChatGPT | ![stars](https://img.shields.io/github/stars/neel542/glide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/neel542/glide?style=flat-square&label=updated) |
| [MFaiqKhan/OpenView](https://github.com/MFaiqKhan/OpenView) | Python | 🪟 🐧 | 本地或云端模型, Gemini Live | ![stars](https://img.shields.io/github/stars/MFaiqKhan/OpenView?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/MFaiqKhan/OpenView?style=flat-square&label=updated) |
| [aceparam/hover](https://github.com/aceparam/hover) | TypeScript | 🍎 🪟 🐧 | Claude, GPT, Gemini, Gemini Live | ![stars](https://img.shields.io/github/stars/aceparam/hover?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/aceparam/hover?style=flat-square&label=updated) |
| [anycua/kalino](https://github.com/anycua/kalino) | Python, Swift | 🍎 🪟 🐧 | ChatGPT 登录、Claude、DeepSeek、Gemini、OpenAI、自托管 Qwen4 | ![stars](https://img.shields.io/github/stars/anycua/kalino?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/anycua/kalino?style=flat-square&label=updated) |
| [Jihoo125/skydive](https://github.com/Jihoo125/skydive) | Rust | 🍎 🪟 🐧 | OpenAI, Claude, Gemini, Ollama, LM Studio, vLLM, llama.cpp | ![stars](https://img.shields.io/github/stars/Jihoo125/skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Jihoo125/skydive?style=flat-square&label=updated) |
| [MrArun005/FriedLiver-Code](https://github.com/MrArun005/FriedLiver-Code) | TypeScript | 🍎 🪟 | Claude, Codex, Gemini, Copilot, OpenCode | ![stars](https://img.shields.io/github/stars/MrArun005/FriedLiver-Code?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/MrArun005/FriedLiver-Code?style=flat-square&label=updated) |
| [Sarthib7/butler](https://github.com/Sarthib7/butler) | TypeScript | 🍎 🪟 | OpenAI, Anthropic, Ollama, LM Studio, Lemonade | ![stars](https://img.shields.io/github/stars/Sarthib7/butler?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Sarthib7/butler?style=flat-square&label=updated) |
| [Muminur/SkyNet](https://github.com/Muminur/SkyNet) | Rust | 🍎 🪟 🐧 | Claude, OpenAI, Gemini, OpenRouter, DeepSeek, Ollama | ![stars](https://img.shields.io/github/stars/Muminur/SkyNet?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Muminur/SkyNet?style=flat-square&label=updated) |
| [roomkit-live/roomkit-oskv](https://github.com/roomkit-live/roomkit-oskv) | Rust | 🍎 🪟 🐧 | OpenAI, Claude, Gemini, OpenRouter, 兼容服务 | ![stars](https://img.shields.io/github/stars/roomkit-live/roomkit-oskv?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/roomkit-live/roomkit-oskv?style=flat-square&label=updated) |
| [Projectmonetspace/Jester](https://github.com/Projectmonetspace/Jester) | Python | 🍎 🪟 🐧 📱 | OpenRouter, OpenAI, Anthropic, Gemini, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/Projectmonetspace/Jester?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Projectmonetspace/Jester?style=flat-square&label=updated) |
| [Emmanuel-Bain-Oduwo/computer-and-phone-control-agent](https://github.com/Emmanuel-Bain-Oduwo/computer-and-phone-control-agent) | Python | 🍎 🐧 | DeepSeek, Claude, OpenRouter, Gemini, OpenAI, Ollama | ![stars](https://img.shields.io/github/stars/Emmanuel-Bain-Oduwo/computer-and-phone-control-agent?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Emmanuel-Bain-Oduwo/computer-and-phone-control-agent?style=flat-square&label=updated) |
| [CiphersLab/Wispx](https://github.com/CiphersLab/Wispx) | Python | 🍎 🪟 🐧 | OpenAI, Claude, Gemini, OpenRouter, DeepSeek, OpenCode, Ollama | ![stars](https://img.shields.io/github/stars/CiphersLab/Wispx?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/CiphersLab/Wispx?style=flat-square&label=updated) |
| [Vansh-Sharmaa/voxclick](https://github.com/Vansh-Sharmaa/voxclick) | Python | 🍎 🪟 🐧 | OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/Vansh-Sharmaa/voxclick?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Vansh-Sharmaa/voxclick?style=flat-square&label=updated) |

### 🍎 <a name="mac-agents"></a>Mac agent

只支持 macOS 的桌面 agent。 按 2026-12-25 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android、📲 iOS。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [loperdev/wingsuit](https://github.com/loperdev/wingsuit) | Swift | 🍎 | Claude, OpenAI, OpenRouter, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/loperdev/wingsuit?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/loperdev/wingsuit?style=flat-square&label=updated) |
| [cybopal/PauliBot](https://github.com/cybopal/PauliBot) | Swift | 🍎 | 未说明 | ![stars](https://img.shields.io/github/stars/cybopal/PauliBot?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/cybopal/PauliBot?style=flat-square&label=updated) |
| [voice-cursor/open-voice-cursor](https://github.com/voice-cursor/open-voice-cursor) | Swift | 🍎 | OpenAI (GPT-6.x), Claude, 实验性本地模型 | ![stars](https://img.shields.io/github/stars/voice-cursor/open-voice-cursor?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/voice-cursor/open-voice-cursor?style=flat-square&label=updated) |
| [Souravdey777/notchling](https://github.com/Souravdey777/notchling) | TypeScript | 🍎 | Claude, Gemini, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/Souravdey777/notchling?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Souravdey777/notchling?style=flat-square&label=updated) |
| [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) | Python | 🍎 | 任意 OpenAI Responses 接口，加 0.8B 执行模型 Dexter | ![stars](https://img.shields.io/github/stars/Steelman-Labs/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Steelman-Labs/open-skydive?style=flat-square&label=updated) |
| [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive) | Swift | 🍎 | Apple Intelligence, Qwen, Ollama; OpenAI, Claude, Gemini | ![stars](https://img.shields.io/github/stars/nafisfaysal/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nafisfaysal/OpenSkydive?style=flat-square&label=updated) |
| [zicojiao/opendive](https://github.com/zicojiao/opendive) | Swift | 🍎 | 仅 Gemini Live | ![stars](https://img.shields.io/github/stars/zicojiao/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zicojiao/opendive?style=flat-square&label=updated) |
| [kendrekaran/glide](https://github.com/kendrekaran/glide) | Swift | 🍎 | Claude Code, OpenAI, Gemini, DeepSeek, Kimi, Groq, Ollama | ![stars](https://img.shields.io/github/stars/kendrekaran/glide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kendrekaran/glide?style=flat-square&label=updated) |
| [manurueda/dardo](https://github.com/manurueda/dardo) | Rust | 🍎 | Claude Code, Codex, Ollama, LM Studio, OpenAI, Gemini, OpenRouter | ![stars](https://img.shields.io/github/stars/manurueda/dardo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/manurueda/dardo?style=flat-square&label=updated) |
| [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio) | Python, Swift | 🍎 | GPT-6.1 Terra（推理）、Jev-1.14（决策）、Qwen3 语音 | ![stars](https://img.shields.io/github/stars/bigai-nlco/Doppio?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/bigai-nlco/Doppio?style=flat-square&label=updated) |
| [sahilmahendrakar/opendive](https://github.com/sahilmahendrakar/opendive) | Python | 🍎 | 仅本地（Earlybird 语音、Kinglet 操作） | ![stars](https://img.shields.io/github/stars/sahilmahendrakar/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sahilmahendrakar/opendive?style=flat-square&label=updated) |
| [LumenJSN/Aris](https://github.com/LumenJSN/Aris) | Swift | 🍎 | Claude Code, Codex, Antigravity, API 密钥, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/LumenJSN/Aris?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/LumenJSN/Aris?style=flat-square&label=updated) |
| [graseeel/Versailles](https://github.com/graseeel/Versailles) | Swift | 🍎 | Jev, Gemini, OpenAI, Claude, OpenRouter, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/graseeel/Versailles?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/graseeel/Versailles?style=flat-square&label=updated) |
| [shreyvaughn/osmodive](https://github.com/shreyvaughn/osmodive) | Swift | 🍎 | Claude, ChatGPT 经 Codex, Ollama, LM Studio, OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/shreyvaughn/osmodive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/shreyvaughn/osmodive?style=flat-square&label=updated) |
| [yang-yizhe/OpenDive](https://github.com/yang-yizhe/OpenDive) | Swift | 🍎 | 自带密钥 | ![stars](https://img.shields.io/github/stars/yang-yizhe/OpenDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/yang-yizhe/OpenDive?style=flat-square&label=updated) |
| [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit) | JavaScript, Rust | 🍎 | DeepSeek | ![stars](https://img.shields.io/github/stars/weishuyue/SkydiveKit?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/weishuyue/SkydiveKit?style=flat-square&label=updated) |
| [simplexai-labs/linger-skydive](https://github.com/simplexai-labs/linger-skydive) | TypeScript, Swift | 🍎 | OpenAI、Claude、Gemini、Codex CLI、兼容 OpenAI API 的 VLM（含本地模型） | ![stars](https://img.shields.io/github/stars/simplexai-labs/linger-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/simplexai-labs/linger-skydive?style=flat-square&label=updated) |
| [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) | Swift | 🍎 | OpenRouter | ![stars](https://img.shields.io/github/stars/UllrAI/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/UllrAI/OpenSkydive?style=flat-square&label=updated) |
| [zqkra/cloudglide](https://github.com/zqkra/cloudglide) | Swift | 🍎 | Claude Code, Codex, OpenCode, Cursor, OpenRouter, OpenAI, Gemini | ![stars](https://img.shields.io/github/stars/zqkra/cloudglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zqkra/cloudglide?style=flat-square&label=updated) |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | Rust | 🍎 | Gemini Live, OpenAI Realtime, Ollama, Claude, Qwen-VL | ![stars](https://img.shields.io/github/stars/Rikinshah787/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Rikinshah787/open-skydive?style=flat-square&label=updated) |
| [FangKuaiAAA/DSDiveX](https://github.com/FangKuaiAAA/DSDiveX) | JavaScript | 🍎 | DeepSeek; 本地 Qwen3-ASR（语音） | ![stars](https://img.shields.io/github/stars/FangKuaiAAA/DSDiveX?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/FangKuaiAAA/DSDiveX?style=flat-square&label=updated) |
| [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive) | Swift | 🍎 | Gemini Live | ![stars](https://img.shields.io/github/stars/abuzar0013/spacedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/abuzar0013/spacedive?style=flat-square&label=updated) |
| [Nanodiveapp/nanodive](https://github.com/Nanodiveapp/nanodive) | Rust | 🍎 | Ollama, OpenAI, Anthropic, Gemini, Codex CLI, Claude Code | ![stars](https://img.shields.io/github/stars/Nanodiveapp/nanodive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Nanodiveapp/nanodive?style=flat-square&label=updated) |
| [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive) | Swift | 🍎 | 用户自己的 Codex 或 Claude agent | ![stars](https://img.shields.io/github/stars/Nexting-ai/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Nexting-ai/open-skydive?style=flat-square&label=updated) |
| [galfrevn/airflow](https://github.com/galfrevn/airflow) | Python, Swift | 🍎 | Ollama, LM Studio, OpenRouter, Anthropic, Gemini Live, OpenAI Realtime | ![stars](https://img.shields.io/github/stars/galfrevn/airflow?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/galfrevn/airflow?style=flat-square&label=updated) |
| [YuyanYYt/AirCue](https://github.com/YuyanYYt/AirCue) | Swift | 🍎 | 任意实时或 OpenAI 兼容视觉模型；实测 Qwen | ![stars](https://img.shields.io/github/stars/YuyanYYt/AirCue?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/YuyanYYt/AirCue?style=flat-square&label=updated) |
| [krishbuilds01/skyglide](https://github.com/krishbuilds01/skyglide) | Swift | 🍎 | Gemini Live, Ollama | ![stars](https://img.shields.io/github/stars/krishbuilds01/skyglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/krishbuilds01/skyglide?style=flat-square&label=updated) |
| [luizsdev/mindsurf](https://github.com/luizsdev/mindsurf) | Swift | 🍎 | Claude, OpenAI, Gemini, OpenRouter, ChatGPT 经 Codex, Ollama | ![stars](https://img.shields.io/github/stars/luizsdev/mindsurf?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/luizsdev/mindsurf?style=flat-square&label=updated) |
| [Heman10x-NGU/skydrift-openskydive](https://github.com/Heman10x-NGU/skydrift-openskydive) | Python | 🍎 | Codex CLI, Claude Code, Antigravity, API 密钥, Ollama | ![stars](https://img.shields.io/github/stars/Heman10x-NGU/skydrift-openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Heman10x-NGU/skydrift-openskydive?style=flat-square&label=updated) |
| [Piyusinha/open-skydive-alternative](https://github.com/Piyusinha/open-skydive-alternative) | Python | 🍎 | ChatGPT, Claude, OpenRouter, OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/Piyusinha/open-skydive-alternative?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Piyusinha/open-skydive-alternative?style=flat-square&label=updated) |
| [itcharge/SayDo](https://github.com/itcharge/SayDo) | Swift | 🍎 | DeepSeek Flash, OpenAI 兼容模型 | ![stars](https://img.shields.io/github/stars/itcharge/SayDo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/itcharge/SayDo?style=flat-square&label=updated) |
| [falcons-eyes/open-skydive](https://github.com/falcons-eyes/open-skydive) | Swift | 🍎 | OpenAI 或 Anthropic 兼容服务，例如 vLLM 加 Qwen | ![stars](https://img.shields.io/github/stars/falcons-eyes/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/falcons-eyes/open-skydive?style=flat-square&label=updated) |
| [terencela/spacedive](https://github.com/terencela/spacedive) | Python | 🍎 | OpenRouter, Gemini, ChatGPT订阅, Ollama | ![stars](https://img.shields.io/github/stars/terencela/spacedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/terencela/spacedive?style=flat-square&label=updated) |
| [eccstartup/desktop-ai](https://github.com/eccstartup/desktop-ai) | TypeScript | 🍎 | DeepSeek, Qwen, OpenAI, Claude, Gemini, Kimi, GLM, Ollama | ![stars](https://img.shields.io/github/stars/eccstartup/desktop-ai?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/eccstartup/desktop-ai?style=flat-square&label=updated) |
| [the-ternellius/OpenPeeP](https://github.com/the-ternellius/OpenPeeP) | Python | 🍎 | Claude, Cerebras, OpenAI, DeepSeek, Ollama, Gemini Live | ![stars](https://img.shields.io/github/stars/the-ternellius/OpenPeeP?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/the-ternellius/OpenPeeP?style=flat-square&label=updated) |
| [erusev/Dive](https://github.com/erusev/Dive) | Swift | 🍎 | Holo4 35B | ![stars](https://img.shields.io/github/stars/erusev/Dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/erusev/Dive?style=flat-square&label=updated) |
| [getyak/tapacross](https://github.com/getyak/tapacross) | Rust | 🍎 📲 | ChatGPT 经 Codex CLI; Qwen3 0.6B（本地，处理短指令） | ![stars](https://img.shields.io/github/stars/getyak/tapacross?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/getyak/tapacross?style=flat-square&label=updated) |
| [hridaya423/perry](https://github.com/hridaya423/perry) | Rust | 🍎 | ChatGPT, Claude Code, Antigravity, Gemini, OpenRouter, Ollama | ![stars](https://img.shields.io/github/stars/hridaya423/perry?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/hridaya423/perry?style=flat-square&label=updated) |
| [abhinv98/blink](https://github.com/abhinv98/blink) | HTML | 🍎 | Ollama, Claude, OpenAI, Gemini, DeepSeek, OpenRouter, Groq | ![stars](https://img.shields.io/github/stars/abhinv98/blink?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/abhinv98/blink?style=flat-square&label=updated) |
| [toolod-glitch/freefall_mac](https://github.com/toolod-glitch/freefall_mac) | Python | 🍎 | NVIDIA Nemotron, OpenAI, Anthropic, Gemini, OpenRouter, Ollama | ![stars](https://img.shields.io/github/stars/toolod-glitch/freefall_mac?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/toolod-glitch/freefall_mac?style=flat-square&label=updated) |
| [apoorvgarg31/glide](https://github.com/apoorvgarg31/glide) | Swift | 🍎 | OpenAI | ![stars](https://img.shields.io/github/stars/apoorvgarg31/glide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/apoorvgarg31/glide?style=flat-square&label=updated) |
| [shivatmax/heymint](https://github.com/shivatmax/heymint) | Python | 🍎 | Gemini Live, Claude, ChatGPT, Ollama | ![stars](https://img.shields.io/github/stars/shivatmax/heymint?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/shivatmax/heymint?style=flat-square&label=updated) |
| [Open-Dev-Society/OpenSkydive](https://github.com/Open-Dev-Society/OpenSkydive) | Swift | 🍎 | Apple Intelligence, Ollama, Codex, Claude Code, 自定义接口 | ![stars](https://img.shields.io/github/stars/Open-Dev-Society/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Open-Dev-Society/OpenSkydive?style=flat-square&label=updated) |
| [nhtera/oxidive](https://github.com/nhtera/oxidive) | Rust, Swift | 🍎 | Gemini Live（默认）；任意兼容 OpenAI 的 API，含本地 Ollama / LM Studio；已登录的 Claude Code 或 Codex | ![stars](https://img.shields.io/github/stars/nhtera/oxidive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nhtera/oxidive?style=flat-square&label=updated) |
| [fountainnnnn/FountainDive](https://github.com/fountainnnnn/FountainDive) | Rust | 🍎 | OpenRouter 模型；默认 meta/muse-ember-1.1 | ![stars](https://img.shields.io/github/stars/fountainnnnn/FountainDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fountainnnnn/FountainDive?style=flat-square&label=updated) |
| [joshdeanski/skyfall](https://github.com/joshdeanski/skyfall) | Swift | 🍎 | Claude Haiku, Sonnet, Opus; 可选 Jev | ![stars](https://img.shields.io/github/stars/joshdeanski/skyfall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/joshdeanski/skyfall?style=flat-square&label=updated) |
| [ImLukeF/scuba](https://github.com/ImLukeF/scuba) | Swift | 🍎 | Claude Code, Codex, Antigravity, Gemini API | ![stars](https://img.shields.io/github/stars/ImLukeF/scuba?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ImLukeF/scuba?style=flat-square&label=updated) |
| [StopBanning/wilco](https://github.com/StopBanning/wilco) | Rust | 🍎 | Claude, Gemini | ![stars](https://img.shields.io/github/stars/StopBanning/wilco?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/StopBanning/wilco?style=flat-square&label=updated) |
| [samvidh75/Skyfall](https://github.com/samvidh75/Skyfall) | Python | 🍎 | OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, Ollama | ![stars](https://img.shields.io/github/stars/samvidh75/Skyfall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/samvidh75/Skyfall?style=flat-square&label=updated) |
| [Siim/superdive](https://github.com/Siim/superdive) | Swift | 🍎 | Claude Code, Codex, Antigravity; Jev, Groq, MLX 或 Ollama 视觉模型 | ![stars](https://img.shields.io/github/stars/Siim/superdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Siim/superdive?style=flat-square&label=updated) |

### 🪟 <a name="windows-agents"></a>Windows agent

只支持 Windows 的桌面 agent，其中几个也能操作手机。 按 2026-12-25 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android、📲 iOS。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) | Python | 🪟 📱 | NVIDIA Nemotron, OpenRouter, Gemini, Ollama, Gemma, Claude, OpenAI | ![stars](https://img.shields.io/github/stars/codeWithNitish01/OpenUltron?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/codeWithNitish01/OpenUltron?style=flat-square&label=updated) |
| [deegolol/echo](https://github.com/deegolol/echo) | Python | 🪟 | Claude Haiku, GPT-6 Luna, DeepSeek, Qwen4 本地, Echo Vision 1 | ![stars](https://img.shields.io/github/stars/deegolol/echo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/deegolol/echo?style=flat-square&label=updated) |
| [Kryzern/Nyx](https://github.com/Kryzern/Nyx) | Python | 🪟 | Gemini Live, Claude Haiku, DeepSeek, OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/Kryzern/Nyx?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Kryzern/Nyx?style=flat-square&label=updated) |
| [PHANTOMTONYT/line](https://github.com/PHANTOMTONYT/line) | Python | 🪟 📱 | OpenAI, Sarvam （语音）, 任意 OpenAI 兼容服务 | ![stars](https://img.shields.io/github/stars/PHANTOMTONYT/line?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PHANTOMTONYT/line?style=flat-square&label=updated) |
| [ferdousmikdad/Mikuda](https://github.com/ferdousmikdad/Mikuda) | Rust | 🪟 | Claude、Codex（ChatGPT 订阅）、Gemini、本地 | ![stars](https://img.shields.io/github/stars/ferdousmikdad/Mikuda?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ferdousmikdad/Mikuda?style=flat-square&label=updated) |
| [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive) | Python | 🪟 | 未说明 | ![stars](https://img.shields.io/github/stars/Ray-zuo/DeepDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Ray-zuo/DeepDive?style=flat-square&label=updated) |
| [huangciallo67-dotcom/freefall-windows](https://github.com/huangciallo67-dotcom/freefall-windows) | Python | 🪟 | Codex, DeepSeek, OpenAI, Anthropic, Gemini, Ollama | ![stars](https://img.shields.io/github/stars/huangciallo67-dotcom/freefall-windows?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/huangciallo67-dotcom/freefall-windows?style=flat-square&label=updated) |
| [Sh1fuIs/urPal](https://github.com/Sh1fuIs/urPal) | Python | 🪟 | Gemini Live | ![stars](https://img.shields.io/github/stars/Sh1fuIs/urPal?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Sh1fuIs/urPal?style=flat-square&label=updated) |
| [voyager67/freefall-windows](https://github.com/voyager67/freefall-windows) | Python | 🪟 | Gemini, OpenAI, Claude, DeepSeek, OpenRouter, Ollama | ![stars](https://img.shields.io/github/stars/voyager67/freefall-windows?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/voyager67/freefall-windows?style=flat-square&label=updated) |
| [pesach/Parachuting](https://github.com/pesach/Parachuting) | Python | 🪟 | OpenAI, Claude, Gemini, OpenRouter, Codex CLI, Ollama | ![stars](https://img.shields.io/github/stars/pesach/Parachuting?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/pesach/Parachuting?style=flat-square&label=updated) |
| [dhanushscience/PROJECT-OASIS](https://github.com/dhanushscience/PROJECT-OASIS) | Rust | 🪟 | 本地小模型； Gemini, OpenAI, Anthropic, Ollama（处理目标） | ![stars](https://img.shields.io/github/stars/dhanushscience/PROJECT-OASIS?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/dhanushscience/PROJECT-OASIS?style=flat-square&label=updated) |
| [swimchicken777/Freefall-for-Windows-GPU-edition-](https://github.com/swimchicken777/Freefall-for-Windows-GPU-edition-) | Python | 🪟 | OpenAI, OpenRouter, Anthropic, Gemini, DeepSeek, Qwen3-VL (Ollama) | ![stars](https://img.shields.io/github/stars/swimchicken777/Freefall-for-Windows-GPU-edition-?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/swimchicken777/Freefall-for-Windows-GPU-edition-?style=flat-square&label=updated) |
| [fursonek/wingmode](https://github.com/fursonek/wingmode) | Rust | 🪟 | Claude, OpenAI, Gemini, OpenRouter, Ollama, LM Studio | ![stars](https://img.shields.io/github/stars/fursonek/wingmode?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fursonek/wingmode?style=flat-square&label=updated) |
| [ChenlizheMe/deepseek-open-skydive](https://github.com/ChenlizheMe/deepseek-open-skydive) | Python | 🪟 | DeepSeek | ![stars](https://img.shields.io/github/stars/ChenlizheMe/deepseek-open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ChenlizheMe/deepseek-open-skydive?style=flat-square&label=updated) |
| [priyanshusta/ZEHEN](https://github.com/priyanshusta/ZEHEN) | Python | 🪟 | Claude, Antigravity, Groq, Gemini, OpenAI, Ollama, Qwen3 1.7B | ![stars](https://img.shields.io/github/stars/priyanshusta/ZEHEN?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/priyanshusta/ZEHEN?style=flat-square&label=updated) |
| [NOTWINT/Vibes](https://github.com/NOTWINT/Vibes) | Python | 🪟 | Faster-Whisper; LM Studio 或 Ollama（可选） | ![stars](https://img.shields.io/github/stars/NOTWINT/Vibes?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/NOTWINT/Vibes?style=flat-square&label=updated) |
| [cyanseek/OpenSkydive-Windows](https://github.com/cyanseek/OpenSkydive-Windows) | C# | 🪟 | Gemini, DeepSeek; Codex, Claude（经 MCP） | ![stars](https://img.shields.io/github/stars/cyanseek/OpenSkydive-Windows?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/cyanseek/OpenSkydive-Windows?style=flat-square&label=updated) |
| [AlanECE/skycraft](https://github.com/AlanECE/skycraft) | PowerShell | 🪟 | Gemma 4, Qwen, GPT-OSS 经 Ollama; OpenRouter, Claude, OpenAI | ![stars](https://img.shields.io/github/stars/AlanECE/skycraft?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AlanECE/skycraft?style=flat-square&label=updated) |
| [harsha7123/DeskPilot](https://github.com/harsha7123/DeskPilot) | Python | 🪟 | Claude Haiku 5.5, Sonnet 5.5, Opus 5.5 | ![stars](https://img.shields.io/github/stars/harsha7123/DeskPilot?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/harsha7123/DeskPilot?style=flat-square&label=updated) |
| [00mn/my-skydive](https://github.com/00mn/my-skydive) | Python | 🪟 | Gemini 4 Live | ![stars](https://img.shields.io/github/stars/00mn/my-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/00mn/my-skydive?style=flat-square&label=updated) |
| [qocfick-dotcom/skydive-fieldlink](https://github.com/qocfick-dotcom/skydive-fieldlink) | Python | 🪟 | Codex | ![stars](https://img.shields.io/github/stars/qocfick-dotcom/skydive-fieldlink?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/qocfick-dotcom/skydive-fieldlink?style=flat-square&label=updated) |
| [shenwz1986/skyuse-win](https://github.com/shenwz1986/skyuse-win) | JavaScript | 🪟 | Doubao Seed-Realtime, OpenAI, DeepSeek, 自定义接口 | ![stars](https://img.shields.io/github/stars/shenwz1986/skyuse-win?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/shenwz1986/skyuse-win?style=flat-square&label=updated) |
| [ramgopal99/saydo](https://github.com/ramgopal99/saydo) | TypeScript | 🪟 | OpenAI, Claude, Gemini, Grok, OpenRouter, Ollama | ![stars](https://img.shields.io/github/stars/ramgopal99/saydo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ramgopal99/saydo?style=flat-square&label=updated) |
| [FelixJiashengFu/freefall-windows](https://github.com/FelixJiashengFu/freefall-windows) | Python | 🪟 | OpenRouter, OpenAI, Anthropic, Gemini, DeepSeek, Ollama | ![stars](https://img.shields.io/github/stars/FelixJiashengFu/freefall-windows?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/FelixJiashengFu/freefall-windows?style=flat-square&label=updated) |
| [glidebridge-ai/glidebridge](https://github.com/glidebridge-ai/glidebridge) | JavaScript | 🪟 | ChatGPT, OpenAI, Claude, Azure, OpenRouter, Groq, Ollama | ![stars](https://img.shields.io/github/stars/glidebridge-ai/glidebridge?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/glidebridge-ai/glidebridge?style=flat-square&label=updated) |
| [ankit1063/HandDive](https://github.com/ankit1063/HandDive) | Rust | 🪟 | LFM3-Omni-2B, LFM3-1.7B, laya-cua, laya-browser | ![stars](https://img.shields.io/github/stars/ankit1063/HandDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ankit1063/HandDive?style=flat-square&label=updated) |
| [vaibhav4046/bluemoon](https://github.com/vaibhav4046/bluemoon) | Rust | 🪟 | Claude Code, Ollama, LM Studio, API 密钥, Parakeet（语音） | ![stars](https://img.shields.io/github/stars/vaibhav4046/bluemoon?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/vaibhav4046/bluemoon?style=flat-square&label=updated) |
| [DH0511/freefall-windows](https://github.com/DH0511/freefall-windows) | Python | 🪟 | Qwen Omni Realtime, Qwen Flash, Ollama | ![stars](https://img.shields.io/github/stars/DH0511/freefall-windows?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/DH0511/freefall-windows?style=flat-square&label=updated) |
| [prajwalsinha-ai/opendive](https://github.com/prajwalsinha-ai/opendive) | Python | 🪟 | Gemini, OpenRouter, OpenAI 兼容接口 | ![stars](https://img.shields.io/github/stars/prajwalsinha-ai/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/prajwalsinha-ai/opendive?style=flat-square&label=updated) |

### 🐧 <a name="linux-agents"></a>Linux agent

专为 Linux 做的桌面 agent。 按 2026-12-25 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android、📲 iOS。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [vicfei/Skydive](https://github.com/vicfei/Skydive) | Rust | 🐧 | OpenAI 兼容接口；实测 qwen3-vl-plus | ![stars](https://img.shields.io/github/stars/vicfei/Skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/vicfei/Skydive?style=flat-square&label=updated) |
| [heisck/computer-dive](https://github.com/heisck/computer-dive) | Python | 🐧 | Claude Code, Codex, Antigravity, Ollama, LM Studio, vLLM | ![stars](https://img.shields.io/github/stars/heisck/computer-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/heisck/computer-dive?style=flat-square&label=updated) |
| [vipulgote1999/openskydive](https://github.com/vipulgote1999/openskydive) | Python | 🐧 | OpenAI 兼容接口, d1-Omni-2B, Dexter-1 | ![stars](https://img.shields.io/github/stars/vipulgote1999/openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/vipulgote1999/openskydive?style=flat-square&label=updated) |
| [mutex-solutions/parachute](https://github.com/mutex-solutions/parachute) | Rust | 🐧 📱 | 任意 Anthropic 或 OpenAI 兼容接口，含本地 | ![stars](https://img.shields.io/github/stars/mutex-solutions/parachute?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/mutex-solutions/parachute?style=flat-square&label=updated) |

### 📱 <a name="phone-and-browser-agents"></a>手机与浏览器 agent

操作安卓手机、iPhone 或浏览器，而不是整个桌面的 agent。 按 2026-12-25 的 GitHub 星数排序。平台：🍎 macOS、🪟 Windows、🐧 Linux、📱 Android、📲 iOS。

| 项目 | 语言 | 平台 | 模型 | 最新 |
| --- | --- | --- | --- | --- |
| [LarryWg/freedive](https://github.com/LarryWg/freedive) | Kotlin | 📱 | 任意 API 密钥；设备端 Gemini Nano | ![stars](https://img.shields.io/github/stars/LarryWg/freedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/LarryWg/freedive?style=flat-square&label=updated) |
| [PallavAg/mobile-dive](https://github.com/PallavAg/mobile-dive) | Swift | 📲 | OpenAI Skydive 服务, OpenRouter | ![stars](https://img.shields.io/github/stars/PallavAg/mobile-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PallavAg/mobile-dive?style=flat-square&label=updated) |
| [notef-neighbor/musedive-iphone](https://github.com/notef-neighbor/musedive-iphone) | Swift | 📲 | Muse | ![stars](https://img.shields.io/github/stars/notef-neighbor/musedive-iphone?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/notef-neighbor/musedive-iphone?style=flat-square&label=updated) |
| [chongyangzhang92-hub/codex-go](https://github.com/chongyangzhang92-hub/codex-go) | Kotlin | 📱 | DeepSeek, OpenAI, Claude, Gemini, OpenRouter | ![stars](https://img.shields.io/github/stars/chongyangzhang92-hub/codex-go?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/chongyangzhang92-hub/codex-go?style=flat-square&label=updated) |
| [AlexanderDetkov/droid](https://github.com/AlexanderDetkov/droid) | Kotlin | 📱 | 免费模型、ChatGPT、Claude | ![stars](https://img.shields.io/github/stars/AlexanderDetkov/droid?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AlexanderDetkov/droid?style=flat-square&label=updated) |
| [chenshaorong0118/apple-hid-agent](https://github.com/chenshaorong0118/apple-hid-agent) | Python | 📲 | Gemini Live, Claude Code, Codex, OpenClaw, Ollama | ![stars](https://img.shields.io/github/stars/chenshaorong0118/apple-hid-agent?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/chenshaorong0118/apple-hid-agent?style=flat-square&label=updated) |
| [andrewmlu/parachute](https://github.com/andrewmlu/parachute) | Python | 🍎 🐧 | OpenAI, ChatGPT 经 Codex, OpenRouter, vLLM, Ollama | ![stars](https://img.shields.io/github/stars/andrewmlu/parachute?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/andrewmlu/parachute?style=flat-square&label=updated) |
| [dafaaifiando/skydive-fold](https://github.com/dafaaifiando/skydive-fold) | Kotlin | 📱 | Gemini Live, GLM-5.4, Gemini, OpenAI, OpenRouter, UI-TARS | ![stars](https://img.shields.io/github/stars/dafaaifiando/skydive-fold?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/dafaaifiando/skydive-fold?style=flat-square&label=updated) |
| [himanshujain112/skytaps](https://github.com/himanshujain112/skytaps) | Kotlin | 📱 | ChatGPT Skydive, Gemini Live, GPT Realtime, Vosk（指令） | ![stars](https://img.shields.io/github/stars/himanshujain112/skytaps?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/himanshujain112/skytaps?style=flat-square&label=updated) |
| [zkcpku/OpenWebSkydive](https://github.com/zkcpku/OpenWebSkydive) | TypeScript | 🍎 🪟 🐧 | Qwen3-VL-4B, MiniCPM-o 4.5, Gemini 2.5, Qwen-Omni | ![stars](https://img.shields.io/github/stars/zkcpku/OpenWebSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zkcpku/OpenWebSkydive?style=flat-square&label=updated) |
| [StarLight1212/open-skydive-mobile](https://github.com/StarLight1212/open-skydive-mobile) | JavaScript | 📱 | Codex CLI 模型 | ![stars](https://img.shields.io/github/stars/StarLight1212/open-skydive-mobile?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/StarLight1212/open-skydive-mobile?style=flat-square&label=updated) |
| [dimivelev/droiddive-android](https://github.com/dimivelev/droiddive-android) | Kotlin | 📱 | Gemini 4 Live | ![stars](https://img.shields.io/github/stars/dimivelev/droiddive-android?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/dimivelev/droiddive-android?style=flat-square&label=updated) |
| [hl-yang96/PhoneDive](https://github.com/hl-yang96/PhoneDive) | Python | 🍎 📱 | Codex CLI, OpenAI, DeepSeek | ![stars](https://img.shields.io/github/stars/hl-yang96/PhoneDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/hl-yang96/PhoneDive?style=flat-square&label=updated) |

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

### 🪂 <a name="skydive-clients-and-integrations"></a>Skydive 客户端与集成

接 OpenAI 官方 Skydive 服务的客户端和工具，仍需要有 Skydive 权限的 ChatGPT 账号，不是替代品。📱 表示安卓，📲 表示 iOS。

| 项目 | 语言 | 做什么 | 平台 | 最新 |
| --- | --- | --- | --- | --- |
| [qybaihe/skyphone](https://github.com/qybaihe/skyphone) | Rust | 把安卓手机画面传给官方 Skydive 服务，由它操作手机 | 📱 | ![stars](https://img.shields.io/github/stars/qybaihe/skyphone?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/qybaihe/skyphone?style=flat-square&label=updated) |
| [fundotinc/joyride](https://github.com/fundotinc/joyride) | Kotlin | 安卓 13 以上使用 Skydive | 📱 | ![stars](https://img.shields.io/github/stars/fundotinc/joyride?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fundotinc/joyride?style=flat-square&label=updated) |
| [JuanQuenga/skydive-ios](https://github.com/JuanQuenga/skydive-ios) | Swift | 在 iPhone 本机上运行 Skydive，点按和滑动经本地 VPN 发送 | 📲 | ![stars](https://img.shields.io/github/stars/JuanQuenga/skydive-ios?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/JuanQuenga/skydive-ios?style=flat-square&label=updated) |
| [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) | Rust | Linux、Windows、安卓上的 Skydive WebRTC 客户端 | 🪟 🐧 📱 | ![stars](https://img.shields.io/github/stars/colonelpanic8/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/colonelpanic8/freefall?style=flat-square&label=updated) |
| [Samraaj/Pocketdive](https://github.com/Samraaj/Pocketdive) | TypeScript | 在手机浏览器里用 Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/Samraaj/Pocketdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Samraaj/Pocketdive?style=flat-square&label=updated) |
| [PallavAg/skydive-mac-cli](https://github.com/PallavAg/skydive-mac-cli) | Swift | macOS 命令行，返回 JSON | 🍎 | ![stars](https://img.shields.io/github/stars/PallavAg/skydive-mac-cli?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PallavAg/skydive-mac-cli?style=flat-square&label=updated) |
| [OttoOps/opendyv](https://github.com/OttoOps/opendyv) | Rust | 跨平台 Rust 客户端 | 🍎 🪟 🐧 | ![stars](https://img.shields.io/github/stars/OttoOps/opendyv?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OttoOps/opendyv?style=flat-square&label=updated) |
| [Envious-Labs-LLC/skydive-skill](https://github.com/Envious-Labs-LLC/skydive-skill) | Python | Claude Code skill | 🍎 | ![stars](https://img.shields.io/github/stars/Envious-Labs-LLC/skydive-skill?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Envious-Labs-LLC/skydive-skill?style=flat-square&label=updated) |
| [basionwang-bot/mosen](https://github.com/basionwang-bot/mosen) | Kotlin | 从手机或浏览器对 Mac 上的 Skydive 或 Codex 说话的工具包 | 🍎 | ![stars](https://img.shields.io/github/stars/basionwang-bot/mosen?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/basionwang-bot/mosen?style=flat-square&label=updated) |
| [HS1CMU/SkySilent](https://github.com/HS1CMU/SkySilent) | Python | 用 Mac 摄像头读唇，把无声指令发给官方 Skydive 应用 | 🍎 | ![stars](https://img.shields.io/github/stars/HS1CMU/SkySilent?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/HS1CMU/SkySilent?style=flat-square&label=updated) |
| [Wangnov/skydive-cli](https://github.com/Wangnov/skydive-cli) | C# | 命令行工具，让别的 agent 给 Skydive 派任务并读取对应回复 | 🍎 🪟 | ![stars](https://img.shields.io/github/stars/Wangnov/skydive-cli?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Wangnov/skydive-cli?style=flat-square&label=updated) |
| [DaxYang-03/AlwaysDive](https://github.com/DaxYang-03/AlwaysDive) | Swift | 在后台听着，忽略闲聊，只在真有指令时唤醒 Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/DaxYang-03/AlwaysDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/DaxYang-03/AlwaysDive?style=flat-square&label=updated) |
| [octer-ai/skydive_worker](https://github.com/octer-ai/skydive_worker) | Python | 飞书工作台和任务队列，接 Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/octer-ai/skydive_worker?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/octer-ai/skydive_worker?style=flat-square&label=updated) |
| [kevinjosethomas/skydive](https://github.com/kevinjosethomas/skydive) | Python | Python 库，把游戏、机器人和仿真器接到 Skydive 服务 | — | ![stars](https://img.shields.io/github/stars/kevinjosethomas/skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kevinjosethomas/skydive?style=flat-square&label=updated) |
| [falling-duke/ripcord](https://github.com/falling-duke/ripcord) | Swift | 用唤醒词启动官方 Skydive，并结束空闲语音会话以节省额度 | 🍎 | ![stars](https://img.shields.io/github/stars/falling-duke/ripcord?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/falling-duke/ripcord?style=flat-square&label=updated) |
| [fivetaku/bungee](https://github.com/fivetaku/bungee) | Rust | Claude Code 插件，写好任务说明交给官方 Skydive 应用并跟踪进度 | 🍎 | ![stars](https://img.shields.io/github/stars/fivetaku/bungee?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fivetaku/bungee?style=flat-square&label=updated) |
| [alexeykrol/AI_Sound_SkyDive](https://github.com/alexeykrol/AI_Sound_SkyDive) | Swift | 用 Mac 自带语音或本地 Qwen3-TTS 以英语或俄语念出 Skydive 的回复 | 🍎 | ![stars](https://img.shields.io/github/stars/alexeykrol/AI_Sound_SkyDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/alexeykrol/AI_Sound_SkyDive?style=flat-square&label=updated) |
| [kisara115522/Skydive-Mobile](https://github.com/kisara115522/Skydive-Mobile) | Swift | 在安卓手机上显示 Mac 桌面，并把手机麦克风传给 Skydive | 🍎 📱 | ![stars](https://img.shields.io/github/stars/kisara115522/Skydive-Mobile?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kisara115522/Skydive-Mobile?style=flat-square&label=updated) |
| [jnsahaj/skydive-wake](https://github.com/jnsahaj/skydive-wake) | Swift | 用菜单栏开关、快捷键和唤醒词开关官方 Skydive 应用 | 🍎 | ![stars](https://img.shields.io/github/stars/jnsahaj/skydive-wake?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/jnsahaj/skydive-wake?style=flat-square&label=updated) |
| [1510207073/skydive-bridge](https://github.com/1510207073/skydive-bridge) | Python | MCP 服务，让 Codex 把任务交给官方 Skydive 并核对结果 | 🍎 | ![stars](https://img.shields.io/github/stars/1510207073/skydive-bridge?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/1510207073/skydive-bridge?style=flat-square&label=updated) |
| [plazatm/skydive-jarvis-voice](https://github.com/plazatm/skydive-jarvis-voice) | Swift | 念出官方 Skydive 的回复，人走开时让它停下 | 🍎 | ![stars](https://img.shields.io/github/stars/plazatm/skydive-jarvis-voice?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/plazatm/skydive-jarvis-voice?style=flat-square&label=updated) |
| [portpowered/Wifedive](https://github.com/portpowered/Wifedive) | Rust | 接 Skydive 服务的 Windows 客户端，按游戏循环的方式降低延迟，带虚拟形象 | 🪟 | ![stars](https://img.shields.io/github/stars/portpowered/Wifedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/portpowered/Wifedive?style=flat-square&label=updated) |
| [xfey/skydive-skills](https://github.com/xfey/skydive-skills) | Python | 66 个应用的 4,186 篇操作指南，供 Skydive 工作时查阅 | 🍎 | ![stars](https://img.shields.io/github/stars/xfey/skydive-skills?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/xfey/skydive-skills?style=flat-square&label=updated) |

### 🔬 <a name="reverse-engineering"></a>逆向分析

记录 Skydive 内部如何工作的笔记和工具：协议、命令语言、截屏管线。

- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc) - ESP32-S3 固件，经 USB 接管 Windows；附 Skydive 协议研究和 WebRTC 工具。
- [leezhuuuuu/Skydive-Research](https://github.com/leezhuuuuu/Skydive-Research) - 研究资料，仓库没有描述。
- [ClementineY/inside-skydive](https://github.com/ClementineY/inside-skydive) - 跨两个 ChatGPT 版本的逆向笔记：Swift 元数据、命令分发、WebRTC 设置、任务存储，附字节偏移。
- [aezizhu/skydive-reverse-engineering](https://github.com/aezizhu/skydive-reverse-engineering) - 架构、协议、命令语言、截屏管线的逆向笔记。

### 🔌 <a name="plugins-and-mcp-servers"></a>插件与 MCP 服务

给编码 agent 加上看屏幕、操作电脑的能力，本身不是独立应用。

| 项目 | 语言 | 做什么 | 平台 | 最新 |
| --- | --- | --- | --- | --- |
| [howtomakeaname/dsh-cua-turbo](https://github.com/howtomakeaname/dsh-cua-turbo) | JavaScript | DeepSeek Harness 插件，在一次工具调用里批量、流式执行桌面操作 | 🍎 | ![stars](https://img.shields.io/github/stars/howtomakeaname/dsh-cua-turbo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/howtomakeaname/dsh-cua-turbo?style=flat-square&label=updated) |
| [lzx6133-cloud-all/dsh-skydive-win](https://github.com/lzx6133-cloud-all/dsh-skydive-win) | JavaScript | Windows 悬浮面板，给 DeepSeek Harness 单独开一个语音操作桌面的会话 | 🪟 | ![stars](https://img.shields.io/github/stars/lzx6133-cloud-all/dsh-skydive-win?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/lzx6133-cloud-all/dsh-skydive-win?style=flat-square&label=updated) |
| [aninstein/openskydive](https://github.com/aninstein/openskydive) | JavaScript | MCP 服务和命令行，让编码 agent 操作 Mac，并逐步核对屏幕结果 | 🍎 | ![stars](https://img.shields.io/github/stars/aninstein/openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/aninstein/openskydive?style=flat-square&label=updated) |
| [anfreshman/dsh-skydive](https://github.com/anfreshman/dsh-skydive) | JavaScript | DeepSeek Harness 插件，可以对桌宠说话，用红圈在屏幕上标注 | 🍎 🪟 | ![stars](https://img.shields.io/github/stars/anfreshman/dsh-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/anfreshman/dsh-skydive?style=flat-square&label=updated) |
| [Sakura-0311/open-computeruse](https://github.com/Sakura-0311/open-computeruse) | Python | 经 MCP 控制 Windows，审批留在本地，另有悬浮语音胶囊 Sidekick | 🍎 🪟 | ![stars](https://img.shields.io/github/stars/Sakura-0311/open-computeruse?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Sakura-0311/open-computeruse?style=flat-square&label=updated) |
| [DollarAkshay/Windows-Skydive](https://github.com/DollarAkshay/Windows-Skydive) | Rust | Windows MCP 服务，在屏幕上显示 agent 的指针、点击和动作 | 🪟 | ![stars](https://img.shields.io/github/stars/DollarAkshay/Windows-Skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/DollarAkshay/Windows-Skydive?style=flat-square&label=updated) |
| [makersradar/stormrider-mcp](https://github.com/makersradar/stormrider-mcp) | Python | Windows MCP 服务，用本地视觉找按钮；另有预览版语音 agent | 🪟 | ![stars](https://img.shields.io/github/stars/makersradar/stormrider-mcp?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/makersradar/stormrider-mcp?style=flat-square&label=updated) |
| [Yusuf-Yonturk/skytux](https://github.com/Yusuf-Yonturk/skytux) | Python | 让 Claude Code 只看、只用你在 KDE、GNOME 或 Hyprland 上允许的窗口 | 🐧 | ![stars](https://img.shields.io/github/stars/Yusuf-Yonturk/skytux?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Yusuf-Yonturk/skytux?style=flat-square&label=updated) |
| [DrCarmine/UpDive-Skydive-Antigravity](https://github.com/DrCarmine/UpDive-Skydive-Antigravity) | Python | 给 Antigravity IDE 加上 Windows 控制、屏幕悬浮层和免手动语音对话 | 🪟 | ![stars](https://img.shields.io/github/stars/DrCarmine/UpDive-Skydive-Antigravity?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/DrCarmine/UpDive-Skydive-Antigravity?style=flat-square&label=updated) |
| [x3r081/antigravity-computer-use](https://github.com/x3r081/antigravity-computer-use) | JavaScript | Antigravity 插件，带桌面控制工具，可选 Gemini Live 语音模式 Nova | 🍎 🪟 🐧 | ![stars](https://img.shields.io/github/stars/x3r081/antigravity-computer-use?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/x3r081/antigravity-computer-use?style=flat-square&label=updated) |

### 🧠 <a name="open-models"></a>开放模型

为边看、边听、边操作而训练的开放权重，或训练它们的代码。

- [AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive) - 开源的全双工语音模型和 harness；Mac 预览版可用语音操作 Chrome。
- [wenfengwang/opendive](https://github.com/wenfengwang/opendive) - 训练和部署全双工 computer-use 模型的框架；自有模型尚未就绪。
- [lose4578/skyduplex](https://github.com/lose4578/skyduplex) - 训练来边看屏幕流边操作的 Qwen 权重，附训练代码和一个小的 Mac 客户端。
- [approximatelabs/OpenSkydive](https://github.com/approximatelabs/OpenSkydive) - 9B 开放权重，根据屏幕画面每秒约三次操作鼠标和键盘。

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
- [waple0820/skydive-game-bench](https://github.com/waple0820/skydive-game-bench) - 五十个浏览器游戏，agent 思考时游戏照常进行，带排行榜。
- [lexmount/livestage](https://github.com/lexmount/livestage) - 测试 agent 能否完成电脑任务，并在被语音打断时正确反应。
- [HaochengWang23/SkydivetoLab](https://github.com/HaochengWang23/SkydivetoLab) - 由操作屏幕的 agent 完成的实验室机器人和仪器任务，附录像和检查。

### 🤖 <a name="embodied-and-robotics"></a>具身与机器人

让 computer-use agent 去控制机器人和仿真器、而不是桌面的实验。

- [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) - 用 computer-use agent 控制机器人的实验和演示合集。
- [ShengqianChen/Skydive-Humanoid](https://github.com/ShengqianChen/Skydive-Humanoid) - 浏览器任务：让 Skydive 在 MuJoCo 里控制 Unitree G1。
- [HexaFuture/SkyRUA](https://github.com/HexaFuture/SkyRUA) - 把 Skydive 当作操作机器人的 agent。
- [619lyz/skydive-in-robotics](https://github.com/619lyz/skydive-in-robotics) - 只看双路相机画面、只用屏幕控件，测 Skydive 能否完成机械臂仿真任务。
- [phy17/RoboSky](https://github.com/phy17/RoboSky) - 视觉模型看屏幕、按键盘，操作仿真机械臂。
- [Hooraydaydayup/skydive2robot](https://github.com/Hooraydaydayup/skydive2robot) - 浏览器控制台，由 Skydive 或人按按钮移动两只仿真机械臂。
- [Andrea010725/Skydive-CoDriver](https://github.com/Andrea010725/Skydive-CoDriver) - CARLA 驾驶仿真里的语音副驾，机动中途可以改主意。
- [Mosi-AI/JevStream-RUA](https://github.com/Mosi-AI/JevStream-RUA) - 仿真机械臂，动作途中可用语音改指令，并记得每只手拿着什么。
- [Roboparty/skydive-RUA](https://github.com/Roboparty/skydive-RUA) - 仿真机器人当前动作还在执行时，视觉模型就规划下一步。
- [FreePolaris/Skydive4Real](https://github.com/FreePolaris/Skydive4Real) - Skydive 经浏览器控制台移动 UR5e 机械臂，可以先在仿真里试。
- [synsis/StreamRUA](https://github.com/synsis/StreamRUA) - 在仿真中逐行流式发送机械臂指令，动作途中可以改。
- [by-luckk/skydive-robot-harness](https://github.com/by-luckk/skydive-robot-harness) - Skydive 给两只仿真机械臂输入指令，可回放 54 个已评分任务。
- [AnAQwQ/Embodive](https://github.com/AnAQwQ/Embodive) - 由 Skydive 决定怎样分拣积木，再在本地规划仿真双臂机器人的动作。

### 📚 <a name="other-lists"></a>其他列表

别人维护的 Skydive 相关列表。

- [LambdaHumanoid/Awesome-Skydive-GPT-Ada-Robotics](https://github.com/LambdaHumanoid/Awesome-Skydive-GPT-Ada-Robotics) - Skydive 和 GPT-Ada 机器人演示与项目目录，有排名，可按任务浏览。
- [manuelpaulo/awesome-skydive-alternatives](https://github.com/manuelpaulo/awesome-skydive-alternatives) - 替代品索引，附平台、模型、本地支持和安全性对比表。
- [Wanli-Lee/awesome-skydive](https://github.com/Wanli-Lee/awesome-skydive) - 官方 Skydive 的使用案例索引，附视频、结果和失败情况。
- [BobQC/Awesome-Skydive-Robotics](https://github.com/BobQC/Awesome-Skydive-Robotics) - Skydive 用于机器人操作的指南：基准结果、精选演示和控制接口。
- [sleep2agi/Awesome-SkyDive](https://github.com/sleep2agi/Awesome-SkyDive) - Skydive 资源、替代品、设计模式和基准的精选列表。
- [95percentile/awesome-skydive](https://github.com/95percentile/awesome-skydive) - 边听你说边操作电脑的开源应用，并排对比表格。
- [Ruiqi-Yan/Awesome-Skydive](https://github.com/Ruiqi-Yan/Awesome-Skydive) - Skydive 相关链接精选：官方文档、替代品、配套工具、研究和展示。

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
