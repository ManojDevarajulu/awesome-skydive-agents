# Awesome Skydive Agents

[![English](https://img.shields.io/badge/English-Click-yellow)](README.md)
[![简体中文](https://img.shields.io/badge/简体中文-点击查看-orange)](README-zh.md)
[![Kordi](https://img.shields.io/badge/Kordi-Realtime_Agent-6d28d9)](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

<p>
  <a href="#desktop-agents"><img src="https://img.shields.io/badge/open--source_Skydive_agents-41-0f172a?style=flat-square" width="247" alt="41 open-source Skydive agents"></a>
  <a href="#realtime-model-apis"><img src="https://img.shields.io/badge/realtime_model_APIs-3-0f172a?style=flat-square" width="180" alt="3 realtime model APIs"></a>
  <a href="#benchmarks-and-evaluations"><img src="https://img.shields.io/badge/benchmark-1-0f172a?style=flat-square" width="115" alt="1 benchmark"></a>
  <br>
  <a href="#reverse-engineering"><img src="https://img.shields.io/badge/reverse_engineering_blogs-4-0f172a?style=flat-square" width="221" alt="4 reverse engineering blogs"></a>
  <a href="#embodied-and-robotics"><img src="https://img.shields.io/badge/Skydive_in_robotics-4-0f172a?style=flat-square" width="172" alt="4 Skydive in robotics"></a>
</p>

- [News](#news)
- [Start Here](#start-here)
- [Community](#community)
- [Projects](#projects)
- [Design Patterns](#design-patterns)

## <a name="news"></a>News

- **[2026-12-24]** [Oxidive](https://github.com/nhtera/oxidive) ships v0.12.33 and v0.12.34, adding screen reading between model calls, cross-screen memory that survives conversation cuts, countdown awareness, form field verification before submit, and Mac audio listening.
- **[2026-12-24]** [OpenSky](https://github.com/saadkamal/opensky) ships v0.9.12 and v0.9.13, fixing Apple silicon scrolling, adding GNOME click support, Windows ARM speech acceleration, and proxy support for restricted networks.
- **[2026-12-24]** [Dive Makeup](https://github.com/web-casa/divemakeup) ships v0.9.0 and v0.9.1, redesigning the UI with a Nordic sculpted ceramic theme, a 3-state floating island, a consolidated 3-tab control center, Windows 10 iGPU fallback, and personal instructions.
- **[2026-12-24]** [MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) ships a Windows preview with light, dark and glass themes, and a security fix blocking cross-site requests to the local API.
- **[2026-12-23]** [OpenSky](https://github.com/saadkamal/opensky) ships v0.9.10 and v0.9.11, adding multi-monitor support, noise-resistant listening, and resilience to on-screen changes during tasks.
- **[2026-12-23]** [Oxidive](https://github.com/nhtera/oxidive) ships v0.12.28 through v0.12.32, adding an adaptive-width bar, verification after destructive actions, deletion confirmation cards, and long-task memory across conversation cuts.
- **[2026-12-23]** [Dive Makeup](https://github.com/web-casa/divemakeup) ships v0.7.12 through v0.8.0, adding Linux Wayland fractional scaling, web-app URL resolution without an LLM call, a deep-water glass UI, and a license change to Apache-2.0.
- **[2026-12-23]** [Kalino](https://github.com/anycua/kalino) v0.2.0 rewrites the core in Rust and ships a single binary.
- **[2026-12-23]** [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) ships v0.15.0 through v0.18.0, adding iOS mode via WebDriverAgent, an LG webOS TV backend, and continuous planning mode.
- **[2026-12-22]** [Skydive-Neo](https://arxiv.org/abs/2612.36607), a paper from HKU, HKUST, NUS, Tsinghua, PKU and Zhejiang, trains a causal audio adapter and CrossLink ports on a frozen 27B VLM for full-duplex desktop control at 470 ms, approaching Skydive on OSWorld-Verified.
- **[2026-12-22]** [iCode Dive](https://github.com/icodehq/icode-dive) ships v0.5.6 through v0.5.8, adding cross-platform accessibility targeting and a resilient action loop.
- **[2026-12-21]** [DeskDive](https://github.com/lymvista/DeskDive) ships v0.4.1 and v0.4.2, adding optional local screen recording, Russian and German UI locales, macOS IME composition in the command pill, and Windows foreground-launch reconciliation.

## <a name="start-here"></a>Start Here

| If you want                                          | Start with                                                                                                                                               |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The most used agent, with any model                  | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)                                                                                  |
| One app with installers for macOS, Windows and Linux | [saadkamal/opensky](https://github.com/saadkamal/opensky)                                                                                                |
| Nothing leaves the machine                           | [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive), or [saadkamal/opensky](https://github.com/saadkamal/opensky) with local Qwen3-VL 2B |
| Linux first                                          | [lymvista/DeskDive](https://github.com/lymvista/DeskDive); [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) for GNOME on Wayland          |
| Windows only                                         | [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive), [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit)                                 |
| An agent built on one realtime voice session         | [icodehq/icode-dive](https://github.com/icodehq/icode-dive), [zicojiao/opendive](https://github.com/zicojiao/opendive)                                   |
| The smallest codebase to read                        | [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive), about 900 lines                                                               |
| The serving side: latency, interruption, GPU         | [SGLive](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive) in sgl-project/sglang-omni                                                |
| Robots instead of desktops                           | [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)                                                    |

## <a name="community"></a>Community

- [Kordi: Realtime Agent](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw)

## <a name="projects"></a>Projects

- 🖥️ - [Desktop Agents](#desktop-agents)
- 🗣️ - [Realtime Model APIs](#realtime-model-apis)
- 🧱 - [Building Blocks](#building-blocks)
- 📊 - [Benchmarks and Evaluations](#benchmarks-and-evaluations)
- 🪂 - [Skydive Clients and Integrations](#skydive-clients-and-integrations)
- 🔬 - [Reverse Engineering](#reverse-engineering)
- 🤖 - [Embodied and Robotics](#embodied-and-robotics)
- 🔁 - [Turn-Based Computer-Use Agents](#turn-based-computer-use-agents)
- 🎬 - [Demos Without Code](#demos-without-code)

### 🖥️ <a name="desktop-agents"></a>Desktop Agents

Independent agents that watch the screen, listen and act on the desktop or phone, without a Skydive account. Ordered by GitHub stars on 2026-12-18. Platforms: 🍎 macOS, 🪟 Windows, 🐧 Linux, 📱 Android.

| Project | Language | Platforms | Models | Live |
| --- | --- | --- | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | Python, Swift | 🍎 🪟 🐧 | Any (OpenAI, Claude, Gemini, OpenRouter, local); ChatGPT sign-in on Mac | ![stars](https://img.shields.io/github/stars/walidboulanouar/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/walidboulanouar/freefall?style=flat-square&label=updated) |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 🍎 🪟 🐧 | ChatGPT account; local Qwen3-VL 2B; API keys; Gemini / OpenAI realtime | ![stars](https://img.shields.io/github/stars/saadkamal/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/saadkamal/opensky?style=flat-square&label=updated) |
| [Anil-matcha/open-skydive](https://github.com/Anil-matcha/open-skydive) | Python | 🍎 🪟 🐧 | Any (OpenAI, Claude, Gemini, OpenRouter, DeepSeek, local); ChatGPT or Claude plan | ![stars](https://img.shields.io/github/stars/Anil-matcha/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Anil-matcha/open-skydive?style=flat-square&label=updated) |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 🍎 🪟 🐧 | DeepSeek, Gemini Live, Ollama, any compatible API | ![stars](https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/lymvista/DeskDive?style=flat-square&label=updated) |
| [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 🍎 🪟 🐧 | Qwen, Gemini Live, OpenAI, Ollama | ![stars](https://img.shields.io/github/stars/web-casa/divemakeup?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/web-casa/divemakeup?style=flat-square&label=updated) |
| [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 🍎 🪟 🐧 | Realtime only: Qwen-Omni-Realtime, Gemini Live | ![stars](https://img.shields.io/github/stars/icodehq/icode-dive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/icodehq/icode-dive?style=flat-square&label=updated) |
| [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | Python | 🍎 🪟 🐧 | Local only (Ollama) | ![stars](https://img.shields.io/github/stars/EschatiaLabs/localdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/EschatiaLabs/localdive?style=flat-square&label=updated) |
| [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive) | JavaScript | 🍎 🪟 🐧 | DeepSeek Vision; OpenAI; custom endpoint | ![stars](https://img.shields.io/github/stars/Valen-Team/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Valen-Team/open-skydive?style=flat-square&label=updated) |
| [AryaBandhu/jiwa](https://github.com/AryaBandhu/jiwa) | JavaScript | 🍎 🪟 | Gemini; local commands need no key | ![stars](https://img.shields.io/github/stars/AryaBandhu/jiwa?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AryaBandhu/jiwa?style=flat-square&label=updated) |
| [castor639/airglide](https://github.com/castor639/airglide) | Swift, C# | 🍎 🪟 | OpenAI-compatible, Anthropic, Gemini, local text models | ![stars](https://img.shields.io/github/stars/castor639/airglide?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/castor639/airglide?style=flat-square&label=updated) |
| [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 🍎 | Any OpenAI-compatible API | ![stars](https://img.shields.io/github/stars/MiG-NJU/MiniSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/MiG-NJU/MiniSkydive?style=flat-square&label=updated) |
| [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) | Python, CUDA, Swift | 🍎 🐧 | Qwen4-35B-A3B, Inkling 2 Small, DeepSeek-V4.1-Flash-1214, Muse Glimmer 1.5 30B | ![stars](https://img.shields.io/github/stars/Pranjal2041/FlashCUA?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Pranjal2041/FlashCUA?style=flat-square&label=updated) |
| [LarryWg/freedive](https://github.com/LarryWg/freedive) | Kotlin | 📱 | Any API key; Gemini Nano on-device | ![stars](https://img.shields.io/github/stars/LarryWg/freedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/LarryWg/freedive?style=flat-square&label=updated) |
| [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive) | Python | 🍎 | Any OpenAI Responses API, plus Dexter 0.8B executor | ![stars](https://img.shields.io/github/stars/Steelman-Labs/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Steelman-Labs/open-skydive?style=flat-square&label=updated) |
| [zicojiao/opendive](https://github.com/zicojiao/opendive) | Swift | 🍎 | Gemini Live only | ![stars](https://img.shields.io/github/stars/zicojiao/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/zicojiao/opendive?style=flat-square&label=updated) |
| [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive) | Swift | 🍎 | Apple Intelligence, Qwen, Ollama; OpenAI, Claude, Gemini | ![stars](https://img.shields.io/github/stars/nafisfaysal/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nafisfaysal/OpenSkydive?style=flat-square&label=updated) |
| [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive) | Python | 🍎 🐧 | Any vision model via OpenRouter | ![stars](https://img.shields.io/github/stars/TianyuCodings/NanoSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/TianyuCodings/NanoSkydive?style=flat-square&label=updated) |
| [kenveroworks/benson](https://github.com/kenveroworks/benson) | Swift | 🍎 | Bring your own key | ![stars](https://img.shields.io/github/stars/kenveroworks/benson?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/kenveroworks/benson?style=flat-square&label=updated) |
| [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio) | Python, Swift | 🍎 | GPT-6.1 Terra (reasoning), Jev-1.14 (decision), Qwen3 speech | ![stars](https://img.shields.io/github/stars/bigai-nlco/Doppio?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/bigai-nlco/Doppio?style=flat-square&label=updated) |
| [ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive) | Python | 🍎 🪟 🐧 | Any | ![stars](https://img.shields.io/github/stars/ThinkFlowLab/openSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ThinkFlowLab/openSkydive?style=flat-square&label=updated) |
| [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive) | TypeScript | 🍎 🪟 🐧 | Gemini Live, OpenAI Realtime, OpenRouter, local Whisper | ![stars](https://img.shields.io/github/stars/BOT-HARI-01/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/BOT-HARI-01/opendive?style=flat-square&label=updated) |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | JavaScript | 🍎 🪟 | Any MCP client | ![stars](https://img.shields.io/github/stars/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Mars-CRM-Agent/OpenSkydive?style=flat-square&label=updated) |
| [AlexanderDetkov/droid](https://github.com/AlexanderDetkov/droid) | Kotlin | 📱 | Free models, ChatGPT, Claude | ![stars](https://img.shields.io/github/stars/AlexanderDetkov/droid?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/AlexanderDetkov/droid?style=flat-square&label=updated) |
| [Abhishek764/opensky](https://github.com/Abhishek764/opensky) | Python | 🍎 🪟 🐧 | User's choice | ![stars](https://img.shields.io/github/stars/Abhishek764/opensky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Abhishek764/opensky?style=flat-square&label=updated) |
| [elreco/opendive](https://github.com/elreco/opendive) | JavaScript | 🍎 🪟 🐧 | ChatGPT, Gemini Live, offline Ollama + Whisper | ![stars](https://img.shields.io/github/stars/elreco/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/elreco/opendive?style=flat-square&label=updated) |
| [weishuyue/SkydiveKit](https://github.com/weishuyue/SkydiveKit) | JavaScript, Rust | 🪟 | DeepSeek | ![stars](https://img.shields.io/github/stars/weishuyue/SkydiveKit?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/weishuyue/SkydiveKit?style=flat-square&label=updated) |
| [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) | Swift | 🍎 | OpenRouter | ![stars](https://img.shields.io/github/stars/UllrAI/OpenSkydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/UllrAI/OpenSkydive?style=flat-square&label=updated) |
| [sahilmahendrakar/opendive](https://github.com/sahilmahendrakar/opendive) | Python | — | Not stated | ![stars](https://img.shields.io/github/stars/sahilmahendrakar/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sahilmahendrakar/opendive?style=flat-square&label=updated) |
| [sourabhsinha396/opendive](https://github.com/sourabhsinha396/opendive) | Rust | — | Existing subscription, local models | ![stars](https://img.shields.io/github/stars/sourabhsinha396/opendive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/sourabhsinha396/opendive?style=flat-square&label=updated) |
| [ferdousmikdad/Mikuda](https://github.com/ferdousmikdad/Mikuda) | Rust | 🪟 | Claude, Codex (ChatGPT plan), Gemini, local | ![stars](https://img.shields.io/github/stars/ferdousmikdad/Mikuda?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/ferdousmikdad/Mikuda?style=flat-square&label=updated) |
| [Rikinshah787/open-skydive](https://github.com/Rikinshah787/open-skydive) | Rust | 🍎 | Gemini Live, OpenAI Realtime, Ollama, Claude, Qwen-VL | ![stars](https://img.shields.io/github/stars/Rikinshah787/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Rikinshah787/open-skydive?style=flat-square&label=updated) |
| [wr-web/openskydive](https://github.com/wr-web/openskydive) | Python | — | Self-trained LoRA | ![stars](https://img.shields.io/github/stars/wr-web/openskydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/wr-web/openskydive?style=flat-square&label=updated) |
| [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive) | Swift | 🍎 | Gemini Live | ![stars](https://img.shields.io/github/stars/abuzar0013/spacedive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/abuzar0013/spacedive?style=flat-square&label=updated) |
| [simplexai-labs/linger-skydive](https://github.com/simplexai-labs/linger-skydive) | TypeScript, Swift | 🍎 | OpenAI, Claude, Gemini, Codex CLI, OpenAI-compatible VLMs (including local models) | ![stars](https://img.shields.io/github/stars/simplexai-labs/linger-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/simplexai-labs/linger-skydive?style=flat-square&label=updated) |
| [Ray-zuo/DeepDive](https://github.com/Ray-zuo/DeepDive) | Python | 🪟 | Not stated | ![stars](https://img.shields.io/github/stars/Ray-zuo/DeepDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Ray-zuo/DeepDive?style=flat-square&label=updated) |
| [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive) | Swift | 🍎 | The user's own Codex or Claude agent | ![stars](https://img.shields.io/github/stars/Nexting-ai/open-skydive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Nexting-ai/open-skydive?style=flat-square&label=updated) |
| [yang-yizhe/OpenDive](https://github.com/yang-yizhe/OpenDive) | Swift | 🍎 | Bring your own key | ![stars](https://img.shields.io/github/stars/yang-yizhe/OpenDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/yang-yizhe/OpenDive?style=flat-square&label=updated) |
| [starixs/SeedDive](https://github.com/starixs/SeedDive) | Python | 🍎 | Doubao Seed | ![stars](https://img.shields.io/github/stars/starixs/SeedDive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/starixs/SeedDive?style=flat-square&label=updated) |
| [galfrevn/airflow](https://github.com/galfrevn/airflow) | Python, Swift | 🍎 | Ollama, LM Studio, OpenRouter, Anthropic, Gemini Live, OpenAI Realtime | ![stars](https://img.shields.io/github/stars/galfrevn/airflow?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/galfrevn/airflow?style=flat-square&label=updated) |
| [anycua/kalino](https://github.com/anycua/kalino) | Python, Swift | 🍎 🐧 | ChatGPT sign-in, Claude, DeepSeek, Gemini, OpenAI, self-hosted Qwen4 | ![stars](https://img.shields.io/github/stars/anycua/kalino?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/anycua/kalino?style=flat-square&label=updated) |
| [nhtera/oxidive](https://github.com/nhtera/oxidive) | Rust, Swift | 🍎 | Gemini Live (default); any OpenAI-compatible API, including local Ollama / LM Studio; signed-in Claude Code or Codex | ![stars](https://img.shields.io/github/stars/nhtera/oxidive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/nhtera/oxidive?style=flat-square&label=updated) |

### 🗣️ <a name="realtime-model-apis"></a>Realtime Model APIs

Session APIs that take streaming audio and video and return speech and tool calls. Several agents above are built directly on them.

- [Gemini Live API](https://ai.google.dev/gemini-api/docs/live) - Bidirectional WebSocket sessions with Gemini for audio, video and tool calls.
- [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime) - Low-latency speech-to-speech sessions over WebRTC or WebSocket.
- [Qwen-Omni-Realtime](https://www.alibabacloud.com/help/en/model-studio/realtime) - Realtime multimodal sessions on Alibaba Cloud Model Studio.

### 🧱 <a name="building-blocks"></a>Building Blocks

Parts that Skydive agents are assembled from but that are not complete agents themselves: serving runtimes, computer-use drivers and screen parsers.

- [sgl-project/sglang-omni](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive) - SGLive, an example in the SGLang-Omni serving runtime. It uses self-hosted Qwen3-ASR for transcription and a 27B model for routing, and the executor can be any vision model. Execution pauses as soon as the user speaks. It includes detailed measurements and a list of gaps on the serving side.
- [trycua/cua](https://github.com/trycua/cua) - Computer-use drivers, cross-OS sandboxes and benchmarks. Several agents use its `cua-driver`.
- [microsoft/OmniParser](https://github.com/microsoft/OmniParser) - Screen parser that turns screenshots into structured elements for vision-only agents.
- [OpenGCUA/SkyBridge](https://github.com/OpenGCUA/SkyBridge) - Protocol bridge and Rust server kit (`sky-bridge-protocol`, `sky-bridge-server-kit`) that routes the official macOS `Skydive.app` to any custom agent server over WebRTC, DataChannel, H.264 `stime` SEI and Opus, with one-click switching back to official and a built-in trajectory inspector.
- [HUST-AI-HYZ/memory-for-skydive](https://github.com/HUST-AI-HYZ/memory-for-skydive) - Long-term memory add-on for Skydive-style desktop agents, built on [MIRIX](https://github.com/Mirix-AI/MIRIX). Plugs into Freefall, OpenSky, Open-Skydive, DeskDive and openskydive.

### 📊 <a name="benchmarks-and-evaluations"></a>Benchmarks and Evaluations

Benchmarks that score agents on tasks where timing decides success.

- [Realtime-Bench](https://realtimeagents.org/) - End-to-end benchmark of deployed agents on time-sensitive, interactive tasks. Version 1.5 has 15 tasks across work, life and play in 13 domains, such as air traffic control, IT operations, home security and falling-block puzzles. The application keeps changing while the agent acts, and a task succeeds only if the agent acts while the requested outcome is still achievable, so harness design and inference latency count toward the score. ([Leaderboard](https://realtimeagents.org/leaderboard/), [Paper](https://arxiv.org/abs/2610.22155), [Code](https://github.com/RealtimeAgents/Realtime-Bench))

### 🪂 <a name="skydive-clients-and-integrations"></a>Skydive Clients and Integrations

Clients and tools that connect to the official Skydive service. They need a ChatGPT account with Skydive access and are not alternatives. 📱 marks Android.

| Project | Language | What it does | Platforms | Live |
| --- | --- | --- | --- | --- |
| [fundotinc/joyride](https://github.com/fundotinc/joyride) | Kotlin | Skydive on Android 13+ | 📱 | ![stars](https://img.shields.io/github/stars/fundotinc/joyride?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/fundotinc/joyride?style=flat-square&label=updated) |
| [colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) | Rust | Skydive WebRTC client for Linux, Windows, Android | 🪟 🐧 📱 | ![stars](https://img.shields.io/github/stars/colonelpanic8/freefall?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/colonelpanic8/freefall?style=flat-square&label=updated) |
| [Samraaj/Pocketdive](https://github.com/Samraaj/Pocketdive) | TypeScript | Use Skydive from a phone browser | 🍎 | ![stars](https://img.shields.io/github/stars/Samraaj/Pocketdive?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Samraaj/Pocketdive?style=flat-square&label=updated) |
| [PallavAg/skydive-mac-cli](https://github.com/PallavAg/skydive-mac-cli) | Swift | macOS CLI with JSON replies | 🍎 | ![stars](https://img.shields.io/github/stars/PallavAg/skydive-mac-cli?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/PallavAg/skydive-mac-cli?style=flat-square&label=updated) |
| [OttoOps/opendyv](https://github.com/OttoOps/opendyv) | Rust | Cross-platform Rust client | 🍎 🪟 🐧 | ![stars](https://img.shields.io/github/stars/OttoOps/opendyv?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OttoOps/opendyv?style=flat-square&label=updated) |
| [Envious-Labs-LLC/skydive-skill](https://github.com/Envious-Labs-LLC/skydive-skill) | Python | Claude Code skill | 🍎 | ![stars](https://img.shields.io/github/stars/Envious-Labs-LLC/skydive-skill?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/Envious-Labs-LLC/skydive-skill?style=flat-square&label=updated) |
| [octer-ai/skydive_worker](https://github.com/octer-ai/skydive_worker) | Python | Feishu workspace and work queue for Skydive | 🍎 | ![stars](https://img.shields.io/github/stars/octer-ai/skydive_worker?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/octer-ai/skydive_worker?style=flat-square&label=updated) |

### 🔬 <a name="reverse-engineering"></a>Reverse Engineering

Notes and tools that document how Skydive works inside: its protocol, command language and capture pipeline.

- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc) - ESP32-S3 firmware that takes over Windows over USB, plus research on the Skydive protocol and WebRTC tooling.
- [leezhuuuuu/Skydive-Research](https://github.com/leezhuuuuu/Skydive-Research) - Research material; the repository has no description.
- [ClementineY/inside-skydive](https://github.com/ClementineY/inside-skydive) - Notes on Swift metadata, command dispatch, WebRTC settings and task storage across two ChatGPT releases, with byte offsets.
- [aezizhu/skydive-reverse-engineering](https://github.com/aezizhu/skydive-reverse-engineering) - Notes on Skydive's architecture, protocol, command language and capture pipeline.

### 🤖 <a name="embodied-and-robotics"></a>Embodied and Robotics

Experiments that point a computer-use agent at robots and simulators instead of a desktop.

- [LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) - Experiments and demos that use a computer-use agent to control robots.
- [ShengqianChen/Skydive-Humanoid](https://github.com/ShengqianChen/Skydive-Humanoid) - Browser task in which Skydive controls a Unitree G1 in MuJoCo.
- [HexaFuture/SkyRUA](https://github.com/HexaFuture/SkyRUA) - Uses Skydive as a robot-use agent.
- [619lyz/skydive-in-robotics](https://github.com/619lyz/skydive-in-robotics) - Tests whether Skydive can complete simulated arm manipulation from two camera views and on-screen controls only.

### 🔁 <a name="turn-based-computer-use-agents"></a>Turn-Based Computer-Use Agents

Earlier projects built around a screenshot, think, click loop without live voice. Several agents above credit them.

| Project | Language | Live |
| --- | --- | --- |
| [openinterpreter/openinterpreter](https://github.com/openinterpreter/openinterpreter) | Rust | ![stars](https://img.shields.io/github/stars/openinterpreter/openinterpreter?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/openinterpreter/openinterpreter?style=flat-square&label=updated) |
| [simular-ai/Agent-S](https://github.com/simular-ai/Agent-S) | Swift | ![stars](https://img.shields.io/github/stars/simular-ai/Agent-S?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/simular-ai/Agent-S?style=flat-square&label=updated) |
| [OthersideAI/self-operating-computer](https://github.com/OthersideAI/self-operating-computer) | Python | ![stars](https://img.shields.io/github/stars/OthersideAI/self-operating-computer?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/OthersideAI/self-operating-computer?style=flat-square&label=updated) |
| [farzaa/clicky](https://github.com/farzaa/clicky) | Swift | ![stars](https://img.shields.io/github/stars/farzaa/clicky?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/farzaa/clicky?style=flat-square&label=updated) |
| [google-gemini/computer-use-preview](https://github.com/google-gemini/computer-use-preview) | Python | ![stars](https://img.shields.io/github/stars/google-gemini/computer-use-preview?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/google-gemini/computer-use-preview?style=flat-square&label=updated) |
| [iFurySt/open-computer-use](https://github.com/iFurySt/open-computer-use) | Swift | ![stars](https://img.shields.io/github/stars/iFurySt/open-computer-use?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/iFurySt/open-computer-use?style=flat-square&label=updated) |
| [e2b-dev/open-computer-use](https://github.com/e2b-dev/open-computer-use) | Python | ![stars](https://img.shields.io/github/stars/e2b-dev/open-computer-use?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/e2b-dev/open-computer-use?style=flat-square&label=updated) |

### 🎬 <a name="demos-without-code"></a>Demos Without Code

Systems shown only in a video or post, with no code or weights released.

- [Skysurf](https://x.com/jianxliao/status/2133736734785433688) - Research prototype from Singular Intelligence in which one 4B model is natively full duplex: it watches, listens and acts at once on a single A100. The video shows a median of 86.6 ms from a dot appearing to the click. It is labelled as synthetic speech with replayed or simulated timing. No code, weights or paper have been released.

## <a name="design-patterns"></a>Design Patterns

The same handful of ideas recur across projects. The examples are not exhaustive.

| Pattern                             | How it works                                                                                                                                                              | Examples                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Act before the sentence ends        | Plan from the stable part of the transcript, or run each command as soon as it is complete. Some agents allow only reversible actions until the final transcript arrives. | [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive), [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive)                                                                                       |
| Stop when the user cuts in          | Pause execution and speech as soon as the user starts talking.                                                                                                            | [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio), [SGLive](https://github.com/sgl-project/sglang-omni/tree/main/examples/sglive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) (Live mode), [saadkamal/opensky](https://github.com/saadkamal/opensky)                                                                                        |
| Local fast path                     | Match the request to a control or on-screen text locally and act without calling a model.                                                                                 | [saadkamal/opensky](https://github.com/saadkamal/opensky), [nafisfaysal/OpenSkydive](https://github.com/nafisfaysal/OpenSkydive), [castor639/airglide](https://github.com/castor639/airglide), [lymvista/DeskDive](https://github.com/lymvista/DeskDive)                                                                                                                         |
| Guard against stale frames          | Compare pixels around the target before clicking, stamp each action with a scene version, or resolve the control again just before acting.                                | [saadkamal/opensky](https://github.com/saadkamal/opensky), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive)                                                                                                                                                                                                |
| Check which window has focus        | Right before acting, confirm that the window in front is still the one the agent looked at. If it changed, send nothing and look again.                                   | [icodehq/icode-dive](https://github.com/icodehq/icode-dive), [elreco/opendive](https://github.com/elreco/opendive), [saadkamal/opensky](https://github.com/saadkamal/opensky), [zicojiao/opendive](https://github.com/zicojiao/opendive)                                                                                                                                         |
| Planner and small executor          | A large model plans while a small model grounds, executes or answers side questions in parallel.                                                                          | [Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [TianyuCodings/NanoSkydive](https://github.com/TianyuCodings/NanoSkydive)                            |
| Constrain the model's output        | Turn actions into a short multiple choice, or give the model a single tool with a tiny command language.                                                                  | [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive), [zicojiao/opendive](https://github.com/zicojiao/opendive)                                                                                                                                                                                                                                                   |
| Verify without repeating input      | Track whether input may already have been sent; treat "no visible change" as unknown, not as success, and never retry it blindly; mark where the click actually landed.   | [bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio), [elreco/opendive](https://github.com/elreco/opendive), [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive), [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive), [saadkamal/opensky](https://github.com/saadkamal/opensky), [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) |
| Keep a log of every step            | Record each action and what came of it, so the user can see what the agent did and where it went wrong.                                                                   | [icodehq/icode-dive](https://github.com/icodehq/icode-dive), [elreco/opendive](https://github.com/elreco/opendive), [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)                                                                                                                                                                                          |
| Say where a stopped task stands     | When a task is paused or cut short, report how many steps were sent, what was next if known, and which result is unconfirmed.                                             | [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive), [elreco/opendive](https://github.com/elreco/opendive)                                                                                                                                                                                                                                                     |
| One realtime session for everything | Audio in, speech out, screen frames and tool calls share a single session with a realtime model.                                                                          | [icodehq/icode-dive](https://github.com/icodehq/icode-dive), [zicojiao/opendive](https://github.com/zicojiao/opendive), [abuzar0013/spacedive](https://github.com/abuzar0013/spacedive)                                                                                                                                                                                          |
| Gate what leaves the machine        | Black out password fields, ask before the first frame is sent, approve clicks, or grant frames through revocable tickets.                                                 | [BOT-HARI-01/opendive](https://github.com/BOT-HARI-01/opendive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive), [Nexting-ai/open-skydive](https://github.com/Nexting-ai/open-skydive), [icodehq/icode-dive](https://github.com/icodehq/icode-dive)                              |

## <a name="contributing"></a>Contributing

Your contributions are always welcome! Here's how you can help:

- **Add a project:** found an open-source Skydive agent, model or tool we missed? Open a pull request.
- **Share news:** a release or result that changes how these agents work belongs in [News](#news).

Please read the [contribution guidelines](CONTRIBUTING.md) first. You can also find us in the [Kordi community](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw).

Thanks to all [contributors](https://github.com/RealtimeAgents/awesome-skydive-agents/graphs/contributors)!
