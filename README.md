<!-- evergreen:intro:start -->
![LocalBrain · HyphenTech](screenshots/readme-hero.svg)

# 方寸智匣 LocalBrain · 本地 AI 大模型与文件、媒体工作台

**把本地大模型、文件工具和媒体生成放进一个桌面应用，按自己的授权范围完成任务。**

方寸智匣是黑粉科技开发的本地 AI 工作台，面向希望在电脑上运行大语言模型、处理文件和管理语音、图片、视频、音乐任务的用户。它整合模型下载、导入、启停、流式对话、附件和工具调用；模型规划任务，程序保留真实执行回执。Apple Silicon Mac 提供 MLX、Metal llama.cpp、Splash 与 Prism 集成，Windows 使用适配的 llama.cpp / Prism，Linux 为预览支持。


<p align="center"><a href="README.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.en.md">English</a></p>

<p align="center"><a href="https://github.com/HackerChi-Hub/localbrain-releases/releases/latest"><img alt="立即下载" src="https://img.shields.io/badge/立即下载-18181b?style=for-the-badge&amp;logo=github" /></a> <a href="https://hyphentech.top"><img alt="官网" src="https://img.shields.io/badge/官网-334155?style=for-the-badge" /></a></p>
<!-- evergreen:intro:end -->

<!-- recent-features:start -->
## 近期新增与改进（最近 5 项）

- **2.5.8** · 2.5.8 全平台（Mac / Windows / Linux）全面升级智能体内核至 DeepSeek Harness 0.3.0-rc.1（Node.js 24.24.0 LTS，支持前缀缓存无损提醒注入与旧版会话零重放恢复）并同步升级 llama.cpp b13171、mlx-serve 26.12.3、Sushi 1.9.3（解锁 qwen4_moe 并排除 38.15 GiB SSD N-gram 虚占内存）、Splash 1.8.1、Prism b12368 与 Trivy 0.77.0；正式上线 Cohere Transcribe 2（2B / 450M Nano 零幻觉极速语音识别）、Nanbeige4.3-3B（2.14 GB 端侧推理）、Swift-Qwen4-35B-A3B（GGUF + MLX oQ4e-mtp 低思考开销双版）、Qwen4 Unbound v1.4、Qwen4 Sushi STQ 4bpw/3bpw 与 ACE-Music-V1-Flash（8bit/4bit 本地音乐生成），并刷新 unsloth/Qwen4 1207 MTP 修订版。
- **2.5.7** · 2.5.7 全平台（Mac / Windows / Linux）正式上线 MiniCPM5-15B-A2.5B 官方 DSpark 加速版（M5 Pro 实测 117.4–122.8 tok/s）与去审查版、MiniCPM5-1B 极速端侧 GGUF（0.69 GB）、MiniCPM5-2B Apple 原生 MLX（1.43 GB）、Google MedGemma 2（26B-A4B MoE / E4B 医学多模态，非临床科研用）及 AtomicChat Qwen4-35B-A3B 单文件去审查 GGUF（24.0–44.6 GB），同步升级 mlx-serve 26.12.2 与 llama.cpp b13024 并修复 *-DSpark.gguf 附属权重识别。
- **2.5.6** · 2.5.6 全平台（Mac / Windows / Linux）上线 Qwen4-35B-A3B 优选去审查双通道整包：Apple Silicon 原生 MLX oQ4e-mtp（dsif2012/Qwen4-35B-A3B-Uncensored-oQ4e-mtp，免 Python 远程代码、常驻约 20.9 GiB、含 BF16 视觉与内置 MTP）与跨平台 Unsloth Dynamic 同构双分片 GGUF（SC117/Qwen4-35B-A3B-abliterated-UD-GGUF 全 5 档，中英双模正交消融零降智、内嵌跨平台 MTP 且 20B N-gram 免占独显显存）。
- **2.5.5** · 2.5.5 全平台（Mac / Windows / Linux）升级 DocFactory 深度文章引擎（新增 article/editorial 现代排版预设、分色段落提示框、斑马纹跨页表头表格与去机器腔深度成文规约，修复 lxml 表格边框崩溃），修复多子代理只读工具名失配以真正打通并发联网检索与文件读取，并为 WebMiner 新增 Bing News / Google News 双 RSS 国际新闻时效源。
- **2.5.4** · Mac 2.5.4 上线阿里开源 Qwen4-35B-A3B（MLX oQ4e-mtp 原生视觉 + Unsloth 动态 GGUF + 官方 GGUF），新增免 Python 单二进制 mlx-serve 26.12.1 引擎并升级主线 llama.cpp 至 b12977；M5 Pro 64GB 实测 SSD mmap 卸载 20B N-gram 词表让 32.8 GiB 权重仅占 21.0 GiB 空载物理内存（峰值 27.0 GiB），代码生成 77.9–82.0 tok/s、6 题 71 分看图满分零幻觉（89.8–100.7 tok/s）。
<!-- recent-features:end -->

## 2.5.8 · Mac / Windows / Linux 三平台同步发版

2.5.8 全平台全面升级嵌入式智能体内核至 `DeepSeek Harness 0.3.0-rc.1`（捆绑 `Node.js 24.24.0 LTS` 安全补丁版，接入独立会话存储与原生工具注册表、支持前缀缓存无损 `<system-reminder>` 动态规则注入与旧版检查点零重放恢复），同步升级五大受管推理运行时与安全扫描器（`llama.cpp b13171`、`mlx-serve 26.12.3`、`Sushi 1.9.3` 解锁 `qwen4_moe` 并排除 `38.15 GiB` 纯 SSD N-gram 词表虚占内存、`Splash 1.8.1`、`PrismML prism-b12368-cefef7c` 与 `Trivy 0.77.0`）；正式随包上线 `Cohere Transcribe 2`（`2B` / `450M Nano` 零幻觉极速 Apple MLX 语音识别）、`Nanbeige/Nanbeige4.3-3B-GGUF`（`2.14 GB` 端侧推理）、`Swift-Qwen4-35B-A3B` 低思考开销双版（`ukisai` GGUF + `mlx-community` MLX `oQ4e-mtp`）、`nokeepai/Qwen4-35B-A3B-Unbound-GGUF`（`Unbound v1.4` 含 `RCO-IQ3`）、`beamster/Qwen4-35B-A3B-Sushi-STQ-4bpw`（及 `3bpw`）与 `mlx-community/ACE-Music-V1-Flash-8bit`（及 `4bit` 本地音乐生成），并刷新 `unsloth/Qwen4-35B-A3B-GGUF` `1207` 新版 MTP 修订。

[Mac DMG (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校验](SHA256SUMS-2.5.8.txt) · [构建记录](BUILD-2.5.8.json)

## 2.5.7 · Mac / Windows / Linux 三平台同步发版

2.5.7 全平台正式上线 `MiniCPM5` 端侧智能体家族（`openbmb/MiniCPM5-15B-A2.5B-GGUF` 配套官方 `DSpark` 草稿头在 M5 Pro 64GB 实测提速至 `117.4–122.8 tok/s`、`AtomicChat/MiniCPM5-15B-A2.5B-Uncensored-GGUF` 五档、`0.69 GB` 超轻量 `MiniCPM5-1B-GGUF` 与 `1.43 GB` Apple 原生 `MiniCPM5-2B-MLX`），新增 Google `MedGemma 2`（`26B-A4B MoE` / `E4B` 医学多模态，仅供非临床科研与学习）与单文件免分片 `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`（`24.0–44.6 GB` 六档 + 内嵌 MTP + BF16 视觉），同步升级 `mlx-serve 26.12.2` 与 `llama.cpp b13024` 并修复后缀命名 `*-DSpark.gguf` 草稿文件识别。

[Mac DMG (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校验](SHA256SUMS-2.5.8.txt) · [构建记录](BUILD-2.5.7.json)

## 2.5.6 · Mac / Windows / Linux 三平台同步发版

2.5.6 全平台同步上线 `Qwen4-35B-A3B` 优选去审查双通道整包：Apple Silicon 原生 MLX `oQ4e-mtp`（`dsif2012/Qwen4-35B-A3B-Uncensored-oQ4e-mtp`，由原生单二进制 `mlx-serve 26.12.1` 直接承载、免 Python 远程代码风险，SSD `mmap` 卸载 20B N-gram 词表后常驻约 `20.9 GiB`，保留 BF16 原生视觉与内置 MTP 草稿头）与跨平台 Unsloth Dynamic 同构双分片 GGUF（`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` 全 5 档 + 官方 `mmproj-BF16`，中英双语×双模正交消融零降智、内嵌跨平台 MTP 投机加速且分片 2 免占独显显存）。

[Mac DMG (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校验](SHA256SUMS-2.5.8.txt) · [构建记录](BUILD-2.5.6.json)

## 2.5.5 · Mac / Windows / Linux 三平台同步发版

2.5.5 全平台同步升级 DocFactory 深度文章/专栏排版引擎（默认 `article` / `editorial` 现代版式、分色左描边提示框、跨页重复表头斑马纹表格与深度成文规约，修复新版 `lxml` 表格边框崩溃），修复多子代理（Subagents）只读工具名失配以打通并发联网检索与文件审阅，并为内置 `WebMiner` 新增 Bing News + Google News 双 RSS 国际/国内实时新闻检索；同步包含 2.5.4 接入的 `Qwen4-35B-A3B`（MLX `oQ4e-mtp` + Unsloth / 官方 GGUF）及 `mlx-serve 26.12.1`、`llama.cpp b12977` 升级。

[Mac DMG (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校验](SHA256SUMS-2.5.8.txt) · [构建记录](BUILD-2.5.6.json)

## Windows / Linux 2.5.3 · 外部 Inkling GGUF 启动修复

外部导入的单文件 Inkling GGUF 缺少 DSpark 草稿时，可以直接启动。受管模型包和未完成草稿仍执行完整性检查。Windows 实测受管 Inkling Q2 工具往返，以及外部单文件启动和问答。Linux Debian 和 AppImage 在 WSL2 Ubuntu 22.04 启动通过，Linux 裸机 GPU 和新模型推理待实测。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校验](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.3-win-linux/SHA256SUMS-2.5.8.txt)

## Windows / Linux 2.5.1

Windows/Linux 2.5.1 已完成本机安装、技能卡统一记忆与原生 CUDA 工具往返验收：「技能与记忆」升级为统一技能卡工作台，置顶内置「个人长期记忆（`personal-memory`）」核心卡，并与官方任务技能卡及自定义技能卡统一维护 `card_memories/<card>/*.md` 标准 YAML + Markdown 账本；加载技能卡时按 `1800` 字符预算自动附带本卡记忆与置顶个人记忆，内置纯 CPU 中英混合（ASCII + CJK 2-gram/3-gram + BM25）检索（零显存占用）；聊天新增 `/remember` 快捷指令与原生代理 `localbrain_skill_remember` 工具（单条 `500` 字上限、SHA-256 去重、不递增 `policy.revision`），网页读取后自动进入「待确认技能卡记忆」防注入隔离队列；并只读兼容同步 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、DSH、Cursor（`.mdc`）、Windsurf、Cline、Continue 与 MCP `memory.jsonl`。Windows x64 覆盖安装（13,994 项文件一致）、技能卡记忆写入/网页防注入隔离审批/无空格中文 BM25 检索、`Unsloth b12651` CUDA 12.8 自检与原生 GGUF Q2 工具往返验收通过；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安装启动（14,020 项资源）与 ext4 包内 DSH 宿主校验通过。`Atomic Engine` 冷专家流式与 `oMLX 0.8.3` 仅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推理、Unbound v2.1 权重及 Linux 模型推理尚未在本机实测；源码 CI 受 GitHub 账单／额度限制未运行，本地测试（Rust 511、TS 全套、DSH 60）与远端 CI 分开记录。Mac 2.5.1 原包保留，三平台 `latest.json` 统一对齐至 2.5.1。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [验收记录](VERIFICATION-2.5.1-WIN-LINUX.md)

## Windows / Linux 2.5.0

Windows/Linux 2.5.0 已完成本机安装、对话页「超级权限」全链路与原生 CUDA 工具往返验收：对话页输入框右侧（`[附件]` 与 `[停止]` / `[发送]` 旁）上线会话级 `[超级权限]` 独立按钮（`54px` 等高对齐，支持空闲与 `生成中...` 实时切换），开启前强制弹出后果担责确认模态框（`使用者须对一切后果负全部责任`）并展示常驻警示横幅与一键 `[退出超级权限]` 入口；按 `sessionId` 严格内存隔离（新建或切换对话默认关闭），开启后解锁原生 `run_shell_command`（Windows 采用 `PowerShell -NoProfile -NonInteractive -ExecutionPolicy Bypass` 与标准盘符路径归一化、Linux 采用 `bash`）、`write_any_file` 与 `remove_path`（内置 `/`、`~`、Windows `C:\Windows`·`C:\Users`·`C:\Program Files` 及 Linux `/usr`·`/etc`·`/home` 系统根目录防误删硬保护），同步解除本会话 `system` / `network` 目录与命令白名单及逐次确认弹窗。Windows x64 覆盖安装（13,994 项文件一致）、超级权限弹窗/会话隔离/PowerShell 执行/系统根目录拦截、`Unsloth b12651` CUDA 12.8 自检与原生 GGUF Q2 工具往返验收通过；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安装启动（14,020 项资源）与 ext4 包内 DSH 宿主校验通过。`Atomic Engine` 冷专家流式与 `oMLX 0.8.3` 仅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推理、Unbound v2.1 权重及 Linux 模型推理尚未在本机实测；源码 CI 受 GitHub 账单／额度限制未运行，本地测试（Rust 508、TS 全套、DSH 60）与远端 CI 分开记录。Mac 2.5.0 原包保留，三平台 `latest.json` 统一对齐至 2.5.0。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [验收记录](VERIFICATION-2.5.0-WIN-LINUX.md)

## Windows / Linux 2.4.9

Windows/Linux 2.4.9 已完成本机安装、引擎升级与多布局挂载验收：跨平台独立 `inkling-gguf` 升级至 `Unsloth b12651-mix-c7059d6`（Windows CUDA 12.8 / Vulkan、Linux Vulkan），同时兼容 `inkling2` 与主线 `inkling2_loop` 并解锁 `Q8_0` KV 缓存；发现页上线 `nokeepai/Inkling-2-Mini-Unbound-GGUF`（`v2.1` `IQ2_M / IQ3_M / Q4_K_M` + `mmproj-Q8_0` + `DSpark`）、主线 `unsloth/Inkling-2-Mini-GGUF` 与 `RX5950XT/Inkling-2-Mini-Uncensored-Strata`（`SQ-10/15/20` + `Vision.strata`），合并独立单文件 `.gguf` 挂载、软链外部目录防环扫描、`.localbrain-reference.json` 路径加载授权及对话原生看图统一判定。Windows x64 覆盖安装、`Unsloth b12651` CUDA 12.8 探针、原生 GGUF Q2 工具往返、新旧卡片隔离及单文件 `.gguf` 挂载/移除验收通过；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安装启动与 ext4 包内 DSH 宿主校验通过。`Atomic Engine` 冷专家流式与 `oMLX 0.8.3` 仅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推理、Unbound v2.1 权重及 Linux 模型推理尚未在本机实测；源码 CI 受 GitHub 账单／额度限制未运行，本地测试（Rust 505、TS 1720+、DSH 60）与远端 CI 分开记录。Mac 2.4.9 原包保留，三平台 `latest.json` 统一对齐至 2.4.9。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [验收记录](VERIFICATION-2.4.9-WIN-LINUX.md)

## Windows / Linux 2.4.8

Windows/Linux 2.4.8 已完成本机安装与真实模型目录界面验收：彻底解决新上架模型下载完毕仍显示未完成、重开发现页错落到未安装量化档位、跨档位虚报缓存字节与外部模型目录无法移除的问题。统一量化子目录（如 `Q2_K_XL/` + 根部共享 `dspark`/`mmproj`）与外部库识别、默认聚焦已安装档位、按主权重隔离断点缓存，并打通 `managed` / `library` / `reference` 三类来源的移除目标路径与确认提示，补齐覆盖全量 `CURATED_MODELS` 的跨布局回归门禁。Windows x64 安装核对（13,994 项）、CUDA 运行库校验、GGUF Q2 工具往返及本机 `Q2_K_XL` / `Strata SQ-10` 状态与外部库移除验收通过；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安装启动与 ext4 包内 DSH 宿主校验通过。Strata 在 Windows/Linux 上的推理及 Linux 模型推理尚未实测；源码 CI 受 GitHub 账单／额度限制未运行，本地测试（Rust 501、TS 1695、DSH 60）与远端 CI 分开记录。Mac 2.4.8 已在 Apple Silicon 本机完成实盘构建与安装验收并同步上线。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [验收记录](VERIFICATION-2.4.8-WIN-LINUX.md)

## Windows / Linux 2.4.7

Windows/Linux 2.4.7 已完成本地安装验收，首页模型统一展示，移除 PolyStrata 独立说明卡片，安装和接入收进「添加模型」。Windows GGUF Q2、CUDA 引擎与工具往返通过；Linux Debian/AppImage 在 WSL2 Ubuntu22.04 安装启动、宿主检查通过。Strata Windows/Linux 推理尚未实测，Locals 限 Apple Silicon。Python 全套未通过：Mac Locals 测试缺少 locals 依赖，画布变化断言连续复测失败；这两项不列为已验证能力。源码 CI 因 GitHub 账单／额度限制未运行，作者已授权先发布已验证范围。Mac 原包保留。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage)


## Windows/Linux 2.4.3 · Inkling GGUF 与 DSpark

三档量化下载与独立固定引擎；默认 DSpark。Windows 已安装并通过原生 Q2、工具往返与内存标签检查；Linux 已在 WSL2 Ubuntu22.04 安装、启动并检查包内引擎。Q3/Q4及Linux模型推理未实测，小输出预算仍可能被思考耗尽。源码CI因账户额度／付款限制未运行，本地测试不冒充远端CI。Mac保留2.4.3。



## Windows / Linux 2.3.7：FLUX 3 Image Klein 可用，GGUF 图像引擎按驱动选后端

Windows x64 与 Linux amd64 现在能下载、启动并实际生图与改图。GGUF 图像引擎（`stable-diffusion.cpp` `master-1106-532d2c1`）按驱动选包：Windows 驱动 ≥570.26 装 CUDA 12.8 版，低于该门槛的 NVIDIA 装同版本 Vulkan 版（仍走显卡），没有 NVIDIA 才装 CPU 版；Linux 使用同一提交在 Ubuntu 22.04（glibc 2.35）上构建的 CPU 包，绕开上游包对 glibc 2.43 的要求。所选归档与 6.30 GiB 三件套都先核对 SHA-256，安装回执记录实际后端。

RTX 4070 Laptop 8GB、驱动 546.26 实测（应用内受管链路，自动选 Vulkan）：`1024×1024` 十六步文生图服务端 32–59 秒、显存峰值 5.3–7.1 GiB；单参考图加坐标框编辑 72–84 秒、显存峰值 6.3–7.1 GiB。Ubuntu 22.04 WSL2（32 线程 CPU）`512×512` 十六步 190.4 秒；Linux 本批只有 CPU 后端。CUDA 12.8 分支需要 NVIDIA 570.26 及以上，本机驱动 546.26 未实测该分支。`--auto-fit` 不是命令行参数，而是引擎按实时空闲显存自动规划。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [完整验收](VERIFICATION-2.3.7-WIN-LINUX.md)


## 2.3.4 · Mac 生图与改图

方寸智匣 2.3.4 提供 Mac、Windows 和 Linux 安装包。MiniMax H3-Image 可在 Apple Silicon 与 macOS 26 及以上使用。进入「对话 → 本地多媒体工具」即可生图或编辑参考图，也可选择已有的官方提示词扩写模型。Mac 实测跑通原生 4096×4096 生图与参考图编辑。

[发行说明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校验文件](SHA256SUMS-2.5.8.txt) · [验收记录](VERIFICATION-2.3.4.md)

## Mac 2.3.3：受管 Splash 1.6.0

Mac 受管 Splash 的新装基线升到 1.6.0。已有用户可到「设置 → 运行环境与诊断」检查环境更新，确认 Splash 版本后升级。应用校验官方归档和服务接口，保留上一版供回滚，模型权重继续使用。

上游本版集中改善内存受限时的请求调度、缓存回收和异常恢复，并增强分片 GGUF 支持。速度仍受模型、草稿匹配和并发负载影响。

安装版复用 Qwen3.8-27B-4bit，在 256K 服务窗口下通过中文回复、流式输出和严格工具参数往返。实际切换过 1.5.0 → 1.6.0 → 1.5.0 → 1.6.0。256K 是服务窗口，回复验收使用短输入。

Mac 安装包为 75,350,839 字节，使用本地临时签名，未 Apple 公证。Windows 和 Linux 正式版为 2.3.2。安装包的 SHA-256 为 `50755c412ccacccbe1350aab9026aa561b137e8d7c0d161fdce8344adc8d1983`。

[下载 Mac 2.5.8](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [发行说明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校验文件](SHA256SUMS-2.5.8.txt) · [实测范围](VERIFICATION-2.3.3-MAC.md) · [官方发行说明](https://github.com/incoai/splash/releases/tag/1.6.0)

## Windows / Linux 2.3.2：在线构建与签名

2026-11-06，源码 `b7eb0eb`。Windows x64 NSIS、Linux amd64 Debian 与 AppImage 由 GitHub Actions 在线构建；更新器签名由本机私钥对 CI 产物生成。**只完成构建、签名与哈希核对，未在 Windows / Linux 上安装运行**；功能验收在 macOS 2.3.2 完成。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [完整验收](VERIFICATION-2.3.2-WIN-LINUX.md)

SHA-256：exe `d3ac974d4b912d9aab2a57e2f49cde2ee4ed4dfcc39d4da72d40b28108eaeaab`、deb `bac2cbdaa804dc70057b6418d072593533b00ae108c6c43b7a4f8faf931e3d12`、AppImage `853f0a49e3a78e5bd260ddba5f188d4cdc7cb98ea43e8bc42c59e85ba494ce2b`。

## Mac 2.3.0：Drama 3 本人克隆、长稿配音与分段修改

这次把 Fish Audio Drama 3 放进同一套配音流程：选好模型和本人参考声，输入全文；生成后如果只想改时间、数字或语气，可以在工程中选一段重新生成，其余音频继续用原来的，完整新版本另存，原稿和原音频都保留。

Mac 使用 [Drama 3 的 MLX 4bit 社区转换版](https://huggingface.co/mlx-community/fish-audio-drama-3-4bit)，不是 Fish Audio 官方 Mac 发行版；[官方原模型与说明](https://huggingface.co/fishaudio/drama-3)另列。已有完整权重可以导入，不必重新下载。Drama 3 使用独立语音环境，不升级原有语言模型、语音或转写环境。下载和商用前请分别阅读原模型、转换仓的现行许可。

### 本人声音怎么用

1. 在“发现”找到 Drama 3，下载或导入已有模型；只补缺少文件。需要准备环境时，到“设置→运行环境与诊断”安装或校验 Drama 3 语音环境。
2. 在“设置→语音合成”选择本人参考录音，填入与录音一致的准确转写。参考声和转写是一组，换录音时一起核对。
3. 从主页或“对话→本地多媒体工具→配音”进入，选择 Drama 3，输入正文并生成。配音入口共用所选模型与参考声，完成后可播放并打开输出文件。

### 情绪怎样控制

“语气补充”可以写“轻快自然，带一点笑意”或“平静地解释”。程序把它转成模型实际接受的方括号表达标签；正文也可在相应位置写 `[laughs]`、`[sighs]`、`[whispers]`。先用一小段听效果，再应用到长稿；不同文本和参考声的表现会有差别。

当前没有精确语速、强制语言或精确毫秒停顿控制；不支持的参数会明确提示。它也没有把所有自然语言描述都变成稳定、可量化的情绪强度旋钮。

### 长稿怎样保存和继续改

输入完整稿件后直接生成。模型原生分块时携带首段与前一段上下文，程序保留全文、分段音频、完整 WAV、工程、设置和日志，不自动删字或压缩时长。生成后打开配音工程，选择需要修改的段落，改词或调整情绪，再点“仅重生成这一段”；新版本保存后可与旧版对照试听。

局部修改的范围是**一个完整分段**。其他段落逐字节保留，所选段重新生成并无损拼接，原版本不覆盖；这与采样级音频填补或官方服务端的历史 VQ 延续接口不同。修改后的语速、段长和接缝自然度仍需试听。已有生成任务运行时，新请求提示占用，不停止当前任务。

### 已安装版本实际核对了什么

独立 HTTP 测试输入211字，生成3个原生段、45.929秒音频；只修改中间段后另存36.409秒版本，另外两段逐字节一致。安装版原生界面又生成2段、24.335秒配音，将首段“三点”改成“四点”并调整情绪后保存24.102秒新版本，第二段字节保持；独立转写回读为“明天下午4点”。音色相似度、情绪自然度及拼接听感留给试听，不用转写分数代替音质评分。

15,655项安装文件、权限与链接和构建一致；应用签名、更新包验签和 DMG 校验通过，本地签名、未 Apple 公证。前端1671项、Rust478项、受管 Python399条用例通过，另有跳过或忽略项。长稿链路已测试，数小时成片和新机器在线从零安装环境未单独验收。

[下载 Mac 2.3.2（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [发行与更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [完整验收](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/VERIFICATION-2.3.0-MAC.md)

安装包75,327,316字节，约75.3MB。SHA-256：`47723f13f004cc70ad7ae02845ad9658f8dde6c581997bc19ded08b4bb1e276e`。本次同时提供 Windows/Linux 2.3.2 在线构建包（见上方小节，未在对应平台安装运行）；2.2.9 原包与分平台清单保留。现有模型、环境、数据与任务不作改动。下方旧文、旧图及各版记录保留其原日期与验收范围，当前下载以本节和下载表为准。

## Windows / Linux 2.2.9：已安装和容器离线分开显示

设置→运行环境与诊断现在只把确认缺少或文件不完整的组件计入“一键安装缺少组件”。容器服务尚未连接时，已有工具不再一起显示成需要重装；镜像和数据卷标为待核实，先启动容器服务，再刷新状态。查询失败会保留具体原因，不用空清单代替失败。已有外部工具的受管副本仍需单独选择。

运行环境页面在维护结束、重新进入和窗口恢复时重新读取清单，减少旧状态停留。Windows x64 提供安装程序，Linux amd64 提供 Debian 和 AppImage；Linux 本轮安装与启动验收使用 Ubuntu 22.04 WSL2/Xvfb，未作为裸机 GPU 验收。

Mac 端已独立发布 2.2.9，本批保留其正式安装资产和更新清单；H3、LTX、Pika 视频后端仍限 Apple Silicon Mac。本批没有接入此前调查的新模型，也没有升级用户驱动、模型权重或特殊推理引擎。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [Verification](VERIFICATION-2.2.9-WIN-LINUX.md)

## Mac 2.2.9：环境装没装，与服务通不通分开显示

已经安装的工具，却被统计成“缺少13项”，这次修复的就是这个问题。容器服务连接失效时，软件无法确认里面的工具；现在会显示“状态待核实”，先恢复连接再读清单，不再把查询失败算成文件丢失。

进入“设置→运行环境与诊断”，顶部只统计确认缺少或不完整的组件。已安装组件不重复安装；已有的容器服务、包管理器和构建工具保留原版本，单项不提供卸载。前台每30秒自动检测，返回窗口立即刷新，维护期间暂停轮询。

容器启动会等待真实服务响应。“已经运行”一条日志不再代替服务就绪结果。历史维护失败仍能展开查看；当前已恢复时显示“上次维护未完成；当前检测已就绪”。连接失效时保留原磁盘、镜像与数据，不自动重启或重建虚拟机。

11月5日实际安装版识别27项受管组件、3项已有系统依赖，缺少0项、待核实0项；单选Sushi、系统依赖按钮、旧错误详情及手动刷新均已点选核实。15,653项安装子条目、权限和链接一致，模型与运行环境目录、配置及视频资料库摘要保持。应用和更新包验签、DMG校验与挂载核对通过；本地签名，未Apple公证。本轮不重新生成视频，原有视频测试与截图继续保留各自日期。

[下载 Mac 2.2.9（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [发行与更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [完整验收](VERIFICATION-2.2.9-MAC.md)

安装包为75,310,516字节，约75.3MB。SHA-256：`8323c521ec6d0fb39fcd838a1c38636e775381559c9211213ec24ead39dc342a`。Windows/Linux继续使用现有2.2.8原包、签名和独立更新清单；下方旧文、旧图与历史验收记录保留，当前下载以本节和下载表为准。

## Mac 2.2.8：视频尺寸提前校验，同步归档安全修复

Mac 正式包补齐后续安全修复，并公开此前候选中的分辨率设置。视频工作台先选模型，再从常用分辨率预设或自定义输入中选择画幅；立即显示该模型的合法尺寸、对齐要求、边长与面积限制。非法值保持原输入并提示可选值，用户主动选择后才更改，不自动缩图、截短或降低画质。

![视频自定义尺寸即时提示，11月2日安装版验收](screenshots/2.2.8-mac/resolution-validation.png)

内存提示区分引擎预算和当前可用内存。未知峰值作提示，实际执行保留原参数并受引擎预算约束；像素与帧数的相对规模不冒充精确内存预测。

![LTX分辨率预设与内存提示，11月2日安装版验收](screenshots/2.2.8-mac/ltx-resolution-memory.png)

安全修复在源码包解压前同时检查两套系统路径规则，拒绝绝对路径、盘符、目录穿越、符号链接、硬链接和特殊文件。合法源码正常解压，已有源码直接复用。升级保留用户模型、运行环境、正式配置和录制素材，无需清空模型后重装。

11月3日新包已安装：15,653项文件、权限与链接一致，应用、更新包与可信签注验签通过，DMG校验通过；本地签名、未Apple公证。安装包实际解包实现8项回归、系统MCP文件写入与读取通过；前端主测试1668、Rust474、Python395条单元用例及两项脚本、DSH53项通过，另有明确跳过项。原生辅助功能读回2.2.8、已有模型卡和0个服务运行中；原生操作工具服务不可用，本轮未重做全部点选或生成新视频。11月2日六段视频和原生尺寸验收作为此前独立记录保留。

[下载 Mac 2.2.8（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [正式发行与更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [本轮验收](VERIFICATION-2.2.8-MAC.md)

DMG为75,294,743字节，SHA-256：`4b66333e2778a637291e069fd2bd7cd7836b3e07f3877cf4bd3795e3ca2e2481`。Windows/Linux保留独立发布的2.2.8原包、签名及清单。以下各版说明保留当时状态，当前下载以本节和下载表为准。

## Windows / Linux 2.2.8：同步最新资源，补齐跨平台解包校验

Windows和Linux本批同步到2.2.8，内部工具包随宿主升级。源码归档解包同时核对POSIX与Windows路径，拒绝绝对路径、盘符、上级目录穿越和链接，已有源码与运行环境继续保留。

Windows安装版核对五个适用模块从2.2.4迁移并保留回退、已有Qwen3.8 2B请求、文档读写与维护状态；Linux分别验收Debian和AppImage的资源、宿主初始化及WSL2/Xvfb启动。模型请求与文档工具是独立检查，不能当作自主完成复杂任务的成绩。

H3、LTX、Pika及视频增强仍只适配Apple Silicon Mac，本批不启用Windows/Linux视频后端。近期调查的Bonsai、LFM3及低显存图片方案尚未接入，不列为已可用模型。Mac正式下载保持2.2.7，2.2.8的Mac六段视频是独立候选验收，不借用为两平台成绩。用户模型、驱动、特殊引擎和既有配置保留。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [Verification](VERIFICATION-2.2.8-WIN-LINUX.md)

## Mac 2.2.7：选好模型，再选视频功能

这次把此前分散的视频增强收回同一条使用流程：在发现页准备模型及可选功能，进入对话后先选模型，再选生成方式、增强和参数，最后点“生成视频”。H3四步、八步加速放在MiniMax H3八位模型下面；Transition首尾帧过渡、Layout预演转成片放在LTX-2.5下面。普通生成继续保留，H3加速默认关闭。

![发现页 H3 加速](screenshots/2.2.7-mac/discover-h3.jpg)

![发现页 LTX 功能](screenshots/2.2.7-mac/discover-ltx.jpg)

它们复用两个基础模型，不需要为了四个功能安装四份基模。已有完整H3八位转换文件时跳过约41.4GB原始骨干。先点“选择模型目录／使用已有文件”，连接已经准备好的目录；新用户则先看安装清单，确认实际缺少的共享文件、适配器和环境。模型、转换、缓存与成片随所选目录保存，可以直接放外置磁盘。下载安装支持暂停、断点续传和固定摘要校验，安装不会自动开始生成。

使用顺序是：

1. 在发现页找到MiniMax H3八位或LTX-2.5，连接已有目录，安装或启用需要的功能。
2. 点“去使用”，进入统一视频工作台，先选择模型。H3选择普通采样、四步或八步；LTX选择普通文字、首尾帧过渡或预演转成片。
3. Transition提供首尾两张图；Layout提供24帧/秒、与请求等长的预演视频及同构图外观图，再设置画幅、帧数和种子。
4. 点击生成，完成后预览、定位文件或引用到对话；回执可核对真实参数、用时和日志。

Layout需要先在官方模型页获得访问权限，并在本机提供Hugging Face令牌。软件不会替用户接受账号信息共享条款。导入的模型只建立引用，关闭增强保留文件；卸载仅处理本软件下载并登记的适配器，保留共享基模、环境、输入和成片。已有任务运行时，新生成会提示占用，不自动停止其他模型。没有重新下载Pika，也不会暗自缩小画面或降低解码精度。

### 四项安装版小样，分别确认成功调用

这一轮使用M5 Pro、64GB，从已安装的2.2.7原生界面逐项选择并生成。四项使用同一句玩具小车提示词、固定种子22704和24帧/秒。为确认调用而选择约一秒小样，耗时不能直接当成五秒720P速度；峰值为MLX活动分配，不是整机内存。

|功能|真实输出|生成用时|MLX活动峰值|
|---|---|---:|---:|
|H3四步|256×256，22帧，约0.92秒|21.56秒|25.63 GiB|
|H3八步|256×256，22帧，约0.92秒|25.96秒|25.63 GiB|
|Transition|384×256，25帧，约1.04秒|27.61秒|21.81 GiB|
|Layout|384×256，25帧，约1.04秒|33.28秒|24.57 GiB|

![H3 四步实测抽帧](screenshots/2.2.7-mac/h3-4-contact.jpg)

![H3 八步实测抽帧](screenshots/2.2.7-mac/h3-8-contact.jpg)

H3回执分别记录四次、八次真实前向计算，208层适配匹配，视频完整32位解码。采样步数变少可以缩短计算，但不保证每种内容的细节都等同普通采样。

![Transition 实测抽帧](screenshots/2.2.7-mac/transition-contact.jpg)

Transition使用2.3适配器与2.5八位蒸馏基模的兼容配方，本轮576对适配层匹配；这不等同原生2.3全功能验收。

![Layout 实测抽帧](screenshots/2.2.7-mac/layout-contact.jpg)

Layout使用明确准备的25帧预演，原81帧素材另行保留；480对适配层匹配，两阶段完成。软件要求输入与请求等长，不自动截短或变速。四个输出均完成视频和音频解码、画幅与帧数核对；原音轨保留，但有音轨不等于声音响度、台词或音画同步已完成听感评测。高分辨率、长片与复杂构图仍需分别验证。

### 下载与安装核对

Mac2.2.7安装包为Apple Silicon DMG，92,790,171字节，约92.8MB。构建、镜像和安装应用共15,652项文件、权限与链接一致，应用签名、更新归档验签与镜像校验通过；本地签名，未做Apple公证。Rust474项、前端1660项通过，另有明确忽略或跳过的项目；Python49个文件通过。新机器从零下载全部大型基模、Windows/Linux视频推理不在本轮范围。

[下载 Mac 2.2.7 安装包（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [完整下载与更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/latest) · [本轮验收记录](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/VERIFICATION-2.2.7-MAC.md)

SHA-256：`a0eea9853c6f5c8f8ff142749257c6ae4e5b426bb1a75f0646c21a9f3523c89f`。

本轮只更新Mac，Windows/Linux保持2.2.4。下文保留各版发布时的说明与旧图，历史参数、平台范围和当时的限制不作为本轮新成绩。

## Windows / Linux 2.2.4：保留启动错误原因，修复内部工具升级

模型启动失败时保留真正的错误原因，进程回收后仍可诊断。内部工具包跟随宿主版本升级，避免固定1.0.0让已有环境跳过工具更新；不开放自定义插件安装。

Windows隔离安装验收从2.2.2应用的1.0.0模块迁移到2.2.4，保留旧模块用于回退；原生粘贴副本、维护回执、已有2B请求和真实文档读写单独核对。

当前Pika H3 Flex运行时仅支持Apple Silicon/MLX；Windows/Linux明确显示不适用，不借用Mac视频成绩，也不下载Pika权重。

两平台各53项DSH通过；Windows Rust454通过/37忽略，前端1650通过/2跳过、适配器14、维护队列7通过，Python46文件（44个单元文件375条用例及两个脚本）和额外安全7项通过。后台任务测试首轮固定400毫秒等待失败，已改为有界就绪轮询并在断言前清理，完整重跑通过。Linux仅Ubuntu22.04 WSL2/Xvfb资源与启动验收，不冒称裸机GPU或媒体推理通过。源码CI账户限制及本批发布状态见验收。

[Verification](VERIFICATION-2.2.4-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac段落保留首次发布时的独立验收范围，Windows/Linux当前批次以上文为准。

## Mac 2.2.4：Pika H3 Flex 文字与首帧有声视频

Pika H3 Flex 已合并到方寸智匣主项目：可以用文字描述生成短视频，也可以用一张本地图片作为首帧。当前管线固定六步、124 帧、24 帧/秒，输出约 5.17 秒的有声视频；尾帧、多参考图和自动续段暂未接入。它使用 Pika 的专用适配器，不会把 Wuli 或普通 H3 权重当成 Pika 运行。

使用 Apple Silicon Mac、macOS 26 或更新系统，建议 64 GB 统一内存。原始文件约 78.2 GB，Q8 转换与适配器另需约 23 GB；下载前请预留足够磁盘空间。已有完整文件和有效下载片段会复用。模型原件、转换文件、缓存和回执留在软件的受管目录，Pika 使用独立运行环境，其他模型和环境保留。准备生成前，请先确认其他大型模型任务结束并释放相应内存。

使用步骤：

1. 在“发现”中准备 Pika H3 Flex；已有文件可直接复用。
2. 在“设置 → 运行环境与诊断”安装或校验 Pika 专用环境。
3. 在“设置 → 多媒体后端 → 视频生成”选择已有 Pika 模型并保存。
4. 在对话页选择视频工具，使用“纯文字生成”或“首帧参考（图生视频）”。先用 256×256 或 448×256、六步、124 帧测试。

同一天此前的开发验收，在 M5 Pro、64 GB、256×256、六步及固定种子条件下，文字生成耗时 63.71 秒，首帧生成 64.12 秒；引擎观测峰值分别为 25.658 GiB 和 26.540 GiB。此前安装版的真实 MCP 调用生成 448×256 样片耗时 102.90 秒。三份样片均有 124 帧和 32 kHz 双声道音轨，完成解码与非静音检查；这些是本机小样，不是跨设备速度承诺，音轨检查也没有代替人耳听感评测。

![此前 Pika 文字生成样片：首、中、末帧](screenshots/2.2.4-mac/pika-text-contact.jpg)

![此前 Pika 首帧生成样片：首、中、末帧](screenshots/2.2.4-mac/pika-first-frame-contact.jpg)

本次从合并后的主项目重新打包安装，15,401 项文件、权限和链接与镜像及更新包一致，应用和更新包签名通过，尚未 Apple 公证。Pika 与媒体接口的 13 项针对性测试通过；合并阶段另有 Rust 467 项和前端 1,650 项通过的记录。本次重打包没有重新下载模型，没有运行视频生成，文字与首帧效果按作者要求留待本人验收。内部工具包随宿主版本更新，活动任务占用时延后切换；修正旧工具包被同版号跳过，以及未设为默认的媒体模型被过滤的问题。

本次只提供 Mac 新包。Windows/Linux 继续使用独立发布的 2.2.2，Mac 的 Pika 结果不代表其他平台已适配。[查看本轮核对与实际验收范围](VERIFICATION-2.2.4-MAC.md)。

[Mac 2.5.8 发行页](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [下载 Mac 2.2.4（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg)

Mac DMG SHA-256：`63f040f7ea65df5afe4a28b8e7d9b64c4686db0ed2772ee81b6b70dd3a8495a0`。


## Mac 2.2.3：启动失败显示实际原因

Mac 2.2.3修复模型启动时误报“后端已被移除”的问题。状态刷新先回收退出进程后，启动调用仍保留本次退出状态和日志；Sushi驻留预算与上下文缓存超限时显示引擎报告的实际数值。模型和运行环境保留，不自动修改参数、不提高系统内存上限，也不重新下载权重。参数超限时，请到设置→运行环境与诊断手动降低驻留预算或上下文后重试。

本机安装版已从主页点击启动并读回真实预检查失败原因，失败后按钮恢复，模型卡仍在；15,639项文件、权限与链接一致，配置校验值未变。Rust回归462通过、39忽略，应用签名、更新归档验签和镜像校验通过，未做Apple公证。作者于2026-10-31明确批准本次源码说明CI计费限制例外，本地检查通过不冒称远端CI通过。Windows/Linux保持独立发布的2.2.2。

[Mac 2.2.3](VERIFICATION-2.2.3-MAC.md)



## Windows / Linux 2.2.2：环境维护回执与粘贴附件

设置→运行环境与诊断统一安装、更新、校验、回滚、卸载和缓存操作，维护结果按组件保存。显式检查官方更新，启动模型不更新引擎；Windows/Linux独立更新通道当前仅支持Trivy，llama.cpp和Prism继续使用已验证的多资源安装器，Mac六引擎升级不能当作本平台成绩。对话支持粘贴文件和图片草稿，手动发送后读取；视频和未知二进制仅引用，不冒称已经理解。内嵌DSH固定0.2.1-rc.5，Node22.23.4按官方散列准备。Windows安装版验证原文件引用、粘贴副本创建及删除、Torch真实校验回执、已有2B请求及真实DOCX/Markdown。Linux两包完成WSL2/Xvfb启动与宿主初始化；不冒称裸机GPU、媒体生成或系统剪贴板实际手势验收。Windows Rust445通过/37忽略，前端1650通过/2跳过，适配器14、维护队列7、两平台DSH各53通过；Python43文件371用例及两个脚本分别通过，安全7通过。浏览器画布首轮失败、单独重跑通过，保留不稳定性记录。本批CI账户限制及作者例外批准见验收记录。

[Verification](VERIFICATION-2.2.2-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac段落保留首次发布时的独立范围，Windows/Linux当前批次以上文为准。

## Mac 2.2.2：统一环境维护与对话粘贴

Mac 2.2.2 已完成本机安装验收并正式发布。作者于2026-10-31批准本轮源码CI计费限制例外；本地检查通过，不冒称远端CI通过。安装版已验证统一按钮、六个独立引擎升级、数据库结果反馈和 Trivy 双向回滚；已有 Splash 1.5 模型完成普通回复与图片理解。图片、文本和视频可粘贴到对话，手动发送后才读取，视频目前只引用位置。内嵌 Harness 适配到 0.2.1-rc.5。Mac 本地签名、未 Apple 公证；Windows/Linux 保持 2.2.1，由作者另行打包。

[Mac 2.5.8 详细验收](VERIFICATION-2.2.2-MAC.md)。以下旧版段落保留当时的范围，当前平台状态以下载表为准。



## Windows / Linux 2.2.1：维护阶段清楚显示，完成及时刷新

Windows及WSL2 Debian已构建安装2.2.1，另提供AppImage；Mac2.2.1原包保留。设置→运行环境与诊断只有收到有效下载字节和总量才显示百分比；准备、安装、解压、校验与卸载显示阶段，切换时清除旧数字。主漏洞库和Java索引库分别说明缓存、下载源及校验；完成、失败或暂停先结束维护提示，再刷新真实清单。Windows原生Torch校验、已有2B模型请求、35项MCP清单及真实DOCX/Markdown通过；受控界面另外验证37.5%字节样本及慢刷新，不冒称Windows真实下载。Windows Rust435通过/36忽略，前端1641通过/2跳过，适配器14与队列3项通过，两平台DSH各53通过，完整Python45文件及额外安全7项通过。Linux限Ubuntu22.04 WSL2/Xvfb；未扩大为裸机GPU、媒体生成或完整Harness8K任务已通过。作者已明确批准本批Windows/Linux2.2.1以本地验收例外发布，并记录源码CI账户限制；本地通过不冒称线上源码CI通过。

[Windows/Linux verification](VERIFICATION-2.2.1-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac 2.2.1段落保留2026-10-30首次发布时的独立范围；Windows/Linux本批状态以上文为准。

## Mac 2.2.1：维护阶段与真实下载进度

维护不再固定显示0%。打开“设置 → 运行环境与诊断”：有有效下载字节和总量才显示百分比；准备、解压、依赖安装、校验和卸载显示具体阶段。容器漏洞库分别说明主库与Java索引库的有效期检查、缓存复用、下载源和提交；完成后维护提示立即结束，再刷新真实状态及回执。

本机已安装并完成真实49.0MB工具下载及容器漏洞库缓存维护验收：下载完成后自动变为已安装；两份有效库保留原下载时间，本次核对时间自动更新。没有清库制造重下，没有下载大型模型。Mac本地签名、更新包独立验签通过，未Apple公证。Windows/Linux保持2.2.0，旧发行物保留；完整范围和发布检查边界见[本轮核对](VERIFICATION-2.2.1-MAC.md)。

![安装版真实下载字节、速度与百分比](screenshots/2.2.1-mac/measured-download.png)

![安装版未知总量只显示具体校验阶段](screenshots/2.2.1-mac/maintenance-stage.png)

![维护完成后保留有效缓存并刷新本次核对时间](screenshots/2.2.1-mac/completed-receipt.png)

## Windows / Linux 2.2.0：内部模块与文档调用验收

Windows及WSL2 Debian已安装2.2.0，Linux AppImage同步提供，Mac已有2.2.0包保留。八类工具包随软件交付；Windows/Linux当前适用五类，安装版全部1.0.0就绪，自定义插件安装入口和命令仍关闭。模型、页面及运行环境共用能力注册，压缩前后统一内核计量并包含摘要包装；Windows图像环境状态修复保留。已有2B模型完成实际请求，五类随包MCP的35个工具清单一致，真实DOCX创建/读取与Markdown导出通过；模型请求与MCP调用分别验收，不冒称完整自主任务链。初次文档失败定位到旧打包源码副本，最终两平台采用2.2.0提交内的文档实现重新构建。Rust435通过/36忽略、两项真实模块测试通过，TypeScript1638通过/2跳过、适配器14通过，两平台DSH各53通过，完整Python45文件及额外安全7项、打包2项通过。Linux仅WSL2/Xvfb；Windows媒体生成、完整外部Harness8K任务和真实HTB边界仍保留。本批CI限制及批准状态见验收记录，下方Mac段落保留其独立验收范围。

[Windows/Linux verification](VERIFICATION-2.2.0-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

## Mac 2.2.0：内部模块化与上下文计量修正

2026-10-26已正式发布并完成本机安装。作者明确批准本批源码CI付款／支出限制例外；本地检查、签名及实际安装核对通过，不冒称线上源码CI通过。

八类工具纳入内部版本包，模型后端、页面和运行环境共用能力注册；核心继续管理任务、权限、上下文、技能、记忆和用户数据。自定义插件安装仍不开放，原有运行环境的一键安装与维护继续可用。模块更新先校验，任务占用时延后，失败保留原实现。

“立即压缩”前后统一使用内核计量并计入摘要包装，保留原始消息，恢复不重放已执行工具。下图来自同源2.2.0真实功能验收，已裁去控制栏及无关会话；不代表安全靶场完整任务通过。

![2.2.0上下文压缩与原文保留](screenshots/2.2.0-mac/context-compaction.png)

![2.2.0运行环境与诊断](screenshots/2.2.0-mac/runtime-center.png)

本机已有缓存完成代表性对话、文档和多媒体实际调用；网页、SSH、本地证书VPN适配器独立测试通过。三轮原生模型靶场任务最终超时，尚无模型标记核验、模型报告导出及修复后模型复测；真实HTB未验收。实验材料只留本地，不随软件分发。[安装与发布核对](VERIFICATION-2.2.0-MAC.md)。本批只更新Mac，Windows/Linux保持2.1.7；下方版本段落保留历史状态，当前下载以平台表为准。

## Windows / Linux 2.1.7：修正 Windows 图像环境误报

图像生成安装成功后仍显示“部分安装 · 待修复”，原因是状态检测漏查 Windows 的 Lib/site-packages。本版修正该路径，保留 Linux/macOS 的目录识别；不重装已就绪环境，不升级模型、CUDA 或驱动。Windows 安装包已核对原生状态：已有 Torch/Diffusers 显示已安装且不提供重复安装。现有环境两个图像流水线与 Torchvision 可导入、CUDA 可用；未以导入成功冒称真实出图通过。Windows 与 WSL2 Debian 已安装，Linux Debian/AppImage 已完成 WSL2+Xvfb 启动与资源检查，Mac 保留 2.1.6。当前源码 CI 付款/额度限制和本批发布状态见验收记录；既有外部 Harness 8K 超窗问题仍保留。

[Verification](VERIFICATION-2.1.7-WIN-LINUX.md) · [Windows/Linux downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

## Windows / Linux 2.1.6 已发布

Windows与WSL2 Debian已升级安装。新版包含运行环境管理、下载暂停/续传及固定0.2.1-rc.3 DSH内核；Node22.23.3、模型与驱动保留。Windows原生环境中心渲染和已有PolyStrata35B的真实只读工具往返通过；两平台各53项DSH回归及旧会话不重放迁移通过。Windows Rust427通过/34忽略，TypeScript1632通过/2跳过、适配器14通过，完整Python45文件及额外安全7项通过。三个安装包更新签名已验证。作者已明确批准本批源码CI付款/额度限制例外；不冒称线上源码CI通过。Linux仅WSL2/Xvfb验收，完整外部Harness8K超限及图片/工具任务边界仍见已知问题。

[Windows/Linux verification](VERIFICATION-2.1.6-WIN-LINUX.md) · [Known issues](KNOWN-ISSUES-DSH-LOCAL-MODELS.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac初次发布与旧Windows/Linux段落保留当时的记录，当前平台状态以本节和下载表为准。

## Mac 2.1.6：更新 Harness 内核，修正重复安装和卸载提示

Mac 2.1.6 已正式发布并完成本机安装；Windows/Linux 保留已发布的 2.1.3，由作者另行打包。内嵌 DSH 从 0.2.0-rc.2 适配到官方当前候选版 **0.2.1-rc.3**，依赖与锁文件精确固定。它随方寸智匣更新，不修改独立 Harness 客户端、账户或原来的模型配置。

这次修复了“已经全部安装，单独勾选后却还能安装”的矛盾。在“设置 → 运行环境与诊断”，已就绪普通组件不再有单项安装入口，勾选后也不会启用批量安装。确实缺少的组件仍可一键补齐；离线数据库保留明确的“更新并校验”。

![安装版：已安装项不会启用安装](screenshots/2.1.6-mac/installed-selection.png)

卸载也会立即交代原因。只选 Python 而没有选择依赖它的环境时，系统确认框会列出全部未选依赖，本轮实测显示四项；程序不擅自替你勾选，更不会直接删除。Docker 等系统程序继续先检测本地：已有环境复用，离线时提供启动，缺少才准备安装。系统共享组件保留原版本，不提供卸载。

![安装版卸载依赖提示](screenshots/2.1.6-mac/uninstall-blocker.png)

内核更新遇到的实际兼容差异是技能插件新增了工作目录服务。适配后只传递宿主已选的目录身份，工具调用仍回到方寸智匣的授权执行器。技能按需读取、完全关闭、中文增量摘要和旧会话恢复继续保留。

安装版使用已有 Splash 模型完成两轮、一次只读安全能力查询，实际读回 phase=2、dockerInstalled=true，没有扫描目标。随后点击“立即压缩”，持久日志记录了精简中文摘要、可信用户原文与真实回执，原始日志保留。另用旧版生成的会话升级恢复，验证工具只执行一次、不完整尾记录可以恢复；53 项内核回归在随包 Node 上通过，1632 项 TypeScript 与 14 项适配器测试通过，另有 2 项跳过。

![安装版：工具调用与上下文压缩](screenshots/2.1.6-mac/compaction-final.png)

构建包、DMG、更新归档和安装应用的 13,984 个文件、权限与链接一致，应用及更新包签名通过，四处正式配置校验值未变。本轮没有下载模型，也没有卸载环境模拟新机。原生按钮、实际工具结果与压缩终态均已读回；临时验收会话和原始副本已移出正式资料库，证据只留本地。Mac 仍是本地签名、未 Apple 公证；全新 Mac、Windows/Linux 和真实 HTB 不属于本轮实测。

![系统共享服务保留已有版本](screenshots/2.1.6-mac/system-services.png)

源码 GitHub 说明检查因账户付款／支出限制未启动；作者已于 2026-10-25 明确批准本次 Mac 2.1.6 例外发布。本地检查通过，不冒称远端 CI 通过。


[本轮验收与限制](VERIFICATION-2.1.6-MAC.md)。


## Mac 2.1.5：新用户依赖与容器服务统一准备

Mac 2.1.5 已正式发布，完成打包、安装及本轮原生界面验收；Windows/Linux 保留各自已发布的 2.1.3，由作者另行打包。

新用户打开“设置 → 运行环境与诊断”，点击“一键安装缺少组件”，核对清单后开始。程序先准备缺少的系统安装管理器、构建工具和容器服务，再准备依赖它们的环境。一项失败后停止后续，修复后重新补齐；已就绪组件会跳过。容器服务只有连接成功才标记就绪，已安装但离线时提供启动入口。

![2.1.5 安装版运行环境管理](screenshots/2.1.5-mac/runtime-overview.png)

已有本地 Docker Desktop 或 Colima 会优先复用，保留默认连接、虚拟机资源参数和现有容器。系统共享组件不提供卸载；Python、FFmpeg、模型引擎和工具使用各自受管环境。Mac 缺少 Homebrew 时下载校验官方安装包，再交给系统安装器。首次许可、管理员授权和重启仍需用户确认。

![系统共享依赖保留原版本](screenshots/2.1.5-mac/system-services.png)

下载中可暂停并保留分片，恢复后显式继续；解压、pip 或容器步骤在当前组件完成后暂停后续。没有缓存显示下载，有分片显示续传，有完整归档显示使用缓存安装；只对确认已安装的受管组件显示卸载，有缓存才显示清理。内置文档、网页工具和 Harness 内核随软件更新，不再单列维护行。

![筛选、批量选择与条件按钮](screenshots/2.1.5-mac/filter-selection.png)

本轮安装版已核对五类组件、缺少项 0、三项系统依赖无卸载、筛选、批量选择、安装范围确认和取消。取消后未执行安装。此前构建、镜像、更新包与安装应用的 12,995 项文件及链接一致；应用及更新签名通过。真实复用已有环境、官方安装包下载/签名/缓存复用通过。无 Homebrew 全新 Mac、Windows/Linux 首次系统安装仍未实装验收；本轮没有卸载环境模拟新机，也没有下载模型或停止既有容器。

![安装范围确认，取消不执行](screenshots/2.1.5-mac/install-confirmation.png)

Mac 沿用本地签名，未 Apple 公证。源码仓 GitHub 说明检查因账户付款／支出限制未启动；作者已明确批准本次 Mac 2.1.5 例外发布；本地通过不冒称远端 CI 通过。详见[本轮验收](VERIFICATION-2.1.5-MAC.md)及[新用户依赖步骤](SYSTEM_PREREQUISITES_2.1.5.md)。

[下载 Mac 2.2.1 安装包（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg)


## 历史候选记录：Mac 2.1.4 候选：一键补齐运行环境（待发布）

2026-10-25 候选修订增加运行环境暂停、待办恢复与显式继续，Splash 暂停保留原权重分片；下载、断点续传、使用缓存安装、卸载和缓存清理按实际状态显示。小文件与后台任务使用真实字节单位，暂停后撤下旧速度。官方约 25 MB 归档的准确偏移续传、完整校验、离线复用和清理已实测，未下载大模型。见[使用方式和验收边界](DOWNLOAD_CONTROLS_2.1.4.md)。下图为独立交互预览，安装/卸载明确模拟，清理后恢复下载按钮。正式安装包仍为 2.1.3。

![下载控制交互预览](screenshots/2.1.4-runtime-download-clean-preview.png)

「设置 → 运行环境与诊断」只列模型引擎、多媒体、安全工具、离线数据及系统服务五组，内置文档、网页工具与 Harness 内核随软件更新，不再显示维护行。点「一键安装缺少组件」，确认依赖清单后自动补齐，跳过已就绪内容；专用容器上线后回读并复用已有镜像、数据库，失败后只重试仍缺少的项目。也可选择单项安装、更新与校验。

仅确认已安装的受管组件显示卸载，未安装、部分安装、外部和离线未知状态不提供删除；没有可卸载选择时不出现批量删除按钮。固定版本归档支持保留断流缓存、范围校验续传和完整 SHA-256 校验。系统依赖在现有官方包管理器支持范围内一键准备，系统许可、管理员确认与重启要求保留；已就绪系统服务不再显示多余安装说明。

![一键补齐及模型环境预览](screenshots/2.1.4-runtime-models-oneclick-preview.jpg)

![未就绪安全工具只显示安装入口](screenshots/2.1.4-runtime-security-oneclick-preview.jpg)

两张是同一生产组件的布局预览，使用只读库存和明确模拟的变更。修订包已安装，12,995 项文件及链接一致，签名与镜像检查通过；系统原生捕获仍失败，原生点选、全量容器准备与真实卸载未列为通过。见[验收边界](VERIFICATION-2.1.4-MAC.md)及[环境管理说明](RUNTIME_CENTER.md)。模型权重、外部工具、会话、报告与虚拟机保留。内嵌 Harness 仍为 0.2.0-rc.2。安装包仍待发布；Windows/Linux 保留 2.1.3。

Windows/Linux 2.1.3 已公开发布：Windows 修复版及 WSL2 Debian 已安装，Debian/AppImage 的资源、包内 DSH、20秒启动和53条DSH测试通过，三个安装包更新签名已验证。作者已明确批准本批源码 CI 账户限制例外；不冒称远端 CI 通过。Linux 裸机GPU和完整DSH图片/工具任务未验收，PolyStrata 35B的8K桌面超窗仍未解决。见[本批验收与待解决项](VERIFICATION-2.1.3-WIN-LINUX.md)和[正式下载](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)。下方先前本机候选与单平台初发段落为历史记录，当前平台状态以本节为准。

## Windows 本机修复与 DSH 接入边界（2026-10-24）

接入页顶部已补回“一键恢复接入”，可集中撤销 Harness 完整接入与 Codex、Claude Code 的受管 MCP；各客户端分别报告锁定、冲突和无恢复点，保留原有配置。Windows 2.1.3 修复包已在本机安装，公开下载状态以下方分平台表为准。Linux 新包独立构建与验收，不借用 Windows 结果。

用户已确认 **Qwen3.8-2B-Distill Q4_K_M 在 DSH 的基础文本使用可用**。本机服务实际报告262144 token窗口，与导出配置一致；这不代表已验证填满后的速度、内存与长文质量，也不等于工具调用、多轮任务全部通过。当前2B端点不支持看图；图片理解、MCP图片显示与视觉模型接入需要分开验收。

**PolyStrata 35B 的完整 DSH 桌面请求在8K窗口仍会超限。** 截图显示系统提示约1.5K、工具定义约7.4K，两项已超过8K，另一次请求输入12728 token。仅压缩对话或降低输出上限不足以解决固定开销；需要按任务精简工具，或另测更大窗口。这是上下文预算问题，不能据此认定显存不足。此前适配器短请求通过，只证明连接与模型路由，不是完整桌面代理验收。

[待解决问题与验收边界](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/KNOWN-ISSUES-DSH-LOCAL-MODELS.md)。GitHub 源码 CI 仍受账户限制，本地检查不冒充线上通过。

<!-- windows-performance:start -->
## Windows 2.0.1：小窗口任务与运行速度

针对本地模型的8K上下文，工具说明按需加载，短片段不反复摘要；压缩检查点附加真实工具回执的短记录，帮助模型识别已完成步骤。普通请求不增加常驻提示，原始记录保留，成果效果仍由用户判断。

2026-10-20，本机RTX 4070 Laptop 8GB显存、32GB内存，PolyStrata运行Qwen3.6-35B-A3B UD Q3_K_M：最近日志常见解码速度约75～90 token/秒，包含思考，不等于屏幕文字速度。以下是只读合成工具任务的单次耗时：

| 场景 | 旧版2.0.0 | 2.0.1（历史样本） |
| --- | --- | --- |
| 同轮双工具读取，未压缩 | 8.38秒 | 7.91秒 |
| 顺序读取，含一次压缩 | 未做同条件对照 | 19.70秒 |
| 失败后压缩、重试并结束，含两次压缩 | 未做同条件对照 | 31.66秒 |

这不是多轮性能基准；2.0.0也已包含部分优化，不能据此宣称相对未优化版稳定提速6%。压缩本身有耗时，最近一次摘要约5秒；减少重复执行可能节省整项任务时间，但尚未量化。五类真实模型回归及47条引擎测试通过，不代表所有任务都能完成，也不是原12题重测。见[测试方法与限制](PERFORMANCE-2.0.1-WINDOWS.md)。

以上为2026-10-20的历史测试样本；当前安装包与更新清单以上方/下方最新下载区为准。
<!-- windows-performance:end -->

<!-- evergreen:demos:start -->
## ▶ 使用演示

**本地模型启动、长任务与实际交付**

| Bilibili | YouTube |
| :---: | :---: |
| [![B 站观看](https://img.shields.io/badge/Bilibili-00a1d6?style=for-the-badge&logo=bilibili&logoColor=white)](https://www.bilibili.com/video/BV11Xab6GEjy/) | [![YouTube 观看](https://img.shields.io/badge/YouTube-ff0033?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=A6nRwKU8fao) |

视频演示的是拍摄时的版本；安装包与当前功能以本页正式发行信息为准。视频为中文讲解。
<!-- evergreen:demos:end -->

## 最新下载 · Windows 2.5.8 · Mac 2.5.8 · Linux 2.5.8

以下 2.1.3 为历史工具接入验收记录。

Mac 2.1.3 恢复 Codex、Claude Code 的 MCP 一键工具接入，保留 DeepSeek Harness，不恢复 OpenCode。进入「集成」，按客户端复制、写入或单独撤销；只操作方寸智匣工具，保留模型、提供方、其它 MCP 和项目设置。配置默认收起，写入后在客户端新会话生效；桌面客户端运行时会提示先结束任务再退出，不自动关闭客户端。

已完成本机安装、12,995 个文件及链接一致性、签名及更新包独立验签，安装版 MCP 自检 26/26。Codex 实际调用文档工具通过；Claude Code 因登录凭据已撤销，按作者要求停测，不列为实际调用通过。Mac 使用临时签名、未 Apple 公证。GitHub 说明同步作业因账户限制未启动，作者明确授权本次 Mac 例外发布，本地通过不冒称线上 CI 通过。[本轮验收与限制](VERIFICATION-2.1.3-MAC.md)。Windows/Linux 继续使用 2.1.2，保留其原有验收。

以下 Mac 2.1.2 段落保留当时修复与验收记录。

Mac 2.1.2 已正式发布：修复只读程序资源引起的 MCP 安装失败，改为向受管 Python 环境注册并验证资源路径；每轮结束仅显示「赞助开发」文字，点击才展开二维码。网络安全名单全宽，连接与工具默认收起；按目标及连接类型显示表单，不再宣称 HTB 已支持。接入仅保留 DeepSeek Harness，另修复短任务耗时显示无穷倍数。已完成本轮本地回归、安装版针对性验收，以及 12,995 个文件与链接的一致性核对。GitHub 检查因账户付款／支出限制未启动，作者明确授权本次仅 Mac 例外发布，不将本地通过冒称线上 CI 通过。Windows/Linux 已补齐 2.1.2，详见下方验收。真实 HTB 闭环、原生安全执行批准及含待办操作的重启恢复仍未验收。[验收记录与限制](VERIFICATION-2.1.2-MAC.md)。

Mac 1.9.9修复下载终态及Sushi启动错误提示，包括状态刷新遮蔽内存原因的问题。最终安装版已验证真实预检拒绝、恢复32K后完整常驻加载与中文响应；同权重常驻／32 GiB精确SSD分别驻留44.20／31.21 GiB。模式手动选择，保存并重启生效，不自动降级。见[最终安装与实测范围](VERIFICATION-1.9.9-MAC.md)。下方1.9.8段落保留其当时验收边界。




2.0.8新增模型设置路径校验修复与网页CTF基础。网页传输6项在Windows/Linux通过，但生产隔离浏览器、原生批准和真实模型CTF完整链路仍未验收；须本平台隔离验证通过才能执行。[机制与限制](SECURITY-WEB-CTF.md)。


Windows/Linux 2.1.2 已补齐只读资源注册修复和本版界面改进。Windows 原生真实模型聊天、文件写入与压缩续答通过，已安装且配置哈希未变；Linux Debian/AppImage 的包内宿主、资源及 WSL2 启动检查通过，Debian 已安装。Linux 裸机/GPU及真实 HTB 未验收，特殊引擎不随应用隐式升级。 [2.1.2 verification](VERIFICATION-2.1.2-WIN-LINUX.md).

作者已批准本批 Windows/Linux 2.1.2 例外发布。GitHub 源码检查因账户付款／额度限制未启动，本地通过不冒充线上CI通过。

| 平台 | 安装包与状态 |
| --- | --- |
| Apple Silicon Mac 2.5.8 | [DMG](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · 本机构建签名通过。临时签名，未经 Apple 公证。 |
| Windows x64 | [Installer](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · 2.5.8 · CI 静默安装与 `/health` 启动校验通过。 |
| Linux x64 | [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · 2.5.8 · Ubuntu 桌面环境安装与 `/health` 启动校验通过。 |

[发行说明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校验文件](SHA256SUMS-2.5.8.txt) · [构建记录](BUILD-2.5.8.json)

Mac 拖入「应用程序」；Debian 或 Ubuntu 可运行 `sudo apt install ./LocalBrain_2.5.8_amd64.deb`。

以下Windows 2.0.1及更早段落保留其发布时的历史状态；当前平台版本以上方下载表为准。

本次更新 **Windows 2.0.1**：压缩检查点附加最近3条程序原始回执短记录，帮助识别已完成操作；普通请求不增加常驻提示。有效压缩后，只有完整输出额度仍可容纳时才越过提前整理目标。真实模型故障注入、明确重做、失败重试、批量调用及最终包聊天/联网回归通过，本机已安装。摘要仍有损。见[验收与限制](VERIFICATION-2.0.1.md)。Mac保留1.9.9，Linux既有包不变。

以下为 1.9.1 的历史验收说明： 本轮上下文整理、技能与记忆的行为、实测与限制见 [1.9.1 验收记录](VERIFICATION-1.9.1.md)。原文与摘要分开保存，恢复不重执行已完成工具；摘要仍有损，可能遗漏事实。历史媒体实测见 [1.8.0 验收记录](VERIFICATION-1.8.0.md)，保留其语音、编辑、音乐和实验视频的问题说明。Windows、Linux Debian 已于 2026-10-17 从同一主分支提交补齐 1.9.1，启用原生工具引擎。Windows 包结构和更新签名通过；Linux 完成 WSL 安装及 20 秒启动检查。完整界面、模型和自动/手动摘要交互尚未在两平台实机验收；Linux 需手动安装 Debian 包，AppImage 自动更新保留 1.7.2。GitHub账户付款或支出限制使远端作业未启动，本地检查不冒充远端CI通过。

Mac 1.9.8 新增可选受管Sushi1.2.4：设置显式安装约71MB独立环境，发现页下载或挂载Qwen3.8 Flash Next 2.6位专用包。默认32K与完整常驻，可手动配置精确SSD预算；不依赖Homebrew，启动不更新引擎、不改系统代理和GPU内存限制。架构、分片和真实加载状态核对后才显示可用。本轮未重下125B权重，不把环境安装及跨域测试当作完整生成、速度或工具生成验收。见[使用说明](SUSHI_RUNTIME.md)与[Mac验收边界](VERIFICATION-1.9.8-MAC-SUSHI.md)。Windows1.9.8原有修复与验收保留，Linux发行不变。

## 安全能力与限制（2.0.7）

- 能做什么：在你显式授权的目标上，本地模型独立完成连接/响应头检查、网页暴露规则检测、服务识别、注入探测、TLS审计、目录发现与自写PoC验证，并导出逐字节可校验的检查报告。
- 授权约束：逐目标显式授权（单地址、最多8个端口、1–60分钟、内网单独确认）；模型不能建/扩授权，工具执行逐次原生确认，退出应用授权即失效。
- 破坏力接近零：每任务零路由内部网络，唯一出口是锁定授权端口的代理；容器降权只读无挂载；破坏性类别一律拒绝；改状态脚本二次确认。
- 不具备：漏洞利用框架、反向shell、提权、内网横向、完整CTF/HTB攻坚；需要VPN隧道的目标不可达；Windows/Linux隔离未实测、同样默认禁用。
- 法律边界在你：扫描任何不属于自己的系统须先获书面授权。

全文：[安全能力与限制说明](SECURITY-CAPABILITIES.md)


<!-- evergreen:screenshots:start -->
## 实际界面

下面沿用仓库中已公开的 1.4.6 版 macOS 截图，展示模型管理与工具接入布局；不是最新版本截图，模型与内存数字仅代表拍摄时的状态。

![方寸智匣本地 AI 模型管理工作台，历史版本 1.4.6](screenshots/zh-CN/home.png)

![方寸智匣本地工具与 AI 客户端接入，历史版本 1.4.6](screenshots/zh-CN/integrations.png)
<!-- evergreen:screenshots:end -->

## 2.1.3 安装版工具接入

三客户端分别管理工具，示例默认收起；MCP 自检用于协议和工具发现，不代表每个媒体模型都已完成生成实测。截图来自最终安装版，顶部系统自动操作栏已裁除，原图留存本地。

![2.1.3 安装版 Codex、Claude Code、DeepSeek Harness 工具接入](screenshots/2.1.3-mac/mcp-clients.png)

![2.1.3 安装版 MCP 协议与工具发现自检 26/26](screenshots/2.1.3-mac/mcp-selfcheck.png)

## 2.1.2 安装版网络安全页面

名单使用全宽，下方「连接与工具」默认收起；截图来自最终安装版，未添加测试目标，不代表真实 HTB 已连通。

![2.1.2 安装版全宽名单与按需连接工具](screenshots/2.1.2-mac/security-workbench.png)


## 1.8.0 实际对话与下载页

以下为本机安装版实拍，顶部控制条已裁除；原始运行记录保留。下载页沿用同轮Wuli安装验收截图，对话为本轮媒体实测。

![1.8.0 实际对话与下载页](screenshots/1.8.0-media-chat.png)

![Wuli MiniMax-H3-Turbo](screenshots/1.8.0-wuli-download.png)

<!-- evergreen:capabilities:start -->
## 功能和使用

本地模型下载、导入、启停；流式对话、附件、思考控制、硬件感知上下文预算与任务恢复；已授权文件、项目构建测试、文档和网页工具；已集成模型的语音、图片、视频、音乐工作台；MCP、本地模型接口、存储管理和三语界面。媒体详细参数依模型能力，不保证所有模型支持笑声、精确停顿或多参考图。

1. 启动支持工具调用的模型，进入设置的网络安全入口。
2. 选择内置练习靶场、自己的主机或服务、自己的容器。
3. 选择目标和模型检查／直接检查，核对范围并确认。
4. 环境自动准备，模型以原生批准调用工具并读取证据；维护默认折叠。

只检查自己拥有或明确获授权目标。主机授权绑定实际地址和端口，不扩展至其他目标；覆盖连接与响应头、网页暴露规则、服务识别、注入探测、TLS审计、目录发现与授权自写脚本，不是无限制漏洞扫描或自动利用平台。项目工作目录限制不等于系统沙箱，镜像审计不等于运行中应用的完整评估。

## 平台与隐私

Mac支持已集成MLX、Metal llama.cpp、Splash与Prism；Windows使用适配llama.cpp/Prism，不支持MLX/Splash。Linux近期新增预览，受管llama.cpp/Prism下载未完整接入，不支持MLX/Splash。构建成功不代替真机验收。

本地推理不要求对话上传云端；下载、依赖、更新、网页与外部服务仍可能联网。应用不捆绑模型权重，模型许可证独立。
<!-- evergreen:capabilities:end -->

## SHA-256

| 文件 | 散列 |
| --- | --- |
| Mac DMG | `47723f13f004cc70ad7ae02845ad9658f8dde6c581997bc19ded08b4bb1e276e` |
| Windows安装程序 | `d042d18f032977621fd3cd5f76744c2eba3ac8d262b0124c86b35d033487622d` |
| Linux AppImage | `44dbbd26df8e01992c009af4dec18f370335914d326489bbd2997015029b3f3f` |
| Linux Debian包 | `1bb92c05fa35d28427a6ec4605f9866b4bfea2a5442f1d5bd9906e757bce619a` |

本仓提供安装包与说明，不是开发源码目录。专有软件，© HyphenTech · 黑粉科技。

<!-- evergreen:use-cases:start -->
## 适合哪些人

| 需求 | 方寸智匣怎样帮助你 |
| --- | --- |
| 在 Mac 上部署本地大模型 | 集中管理已集成引擎和模型，不必分别维护多个桌面入口 |
| 让 AI 处理本地文件 | 选择支持工具调用的模型，授权工作范围，核对执行回执 |
| 用 AI 做办公与媒体任务 | 文件、文档、语音、图片、视频和音乐工作台按已集成模型能力使用 |
| 把本地模型接入其他工具 | 使用本地模型接口与 MCP 集成，兼容性以客户端和模型能力为准 |

## 第一次使用

1. 按系统下载安装包，打开后选择适合硬件的模型与引擎。
2. 下载或导入模型并启动，先完成一次普通对话。
3. 处理文件时选择支持工具调用的模型，明确授权范围，再核对真实结果。

模型权重需要另行下载，安装包不包含模型。语音、图片和视频功能取决于已集成模型，不能把一个模型的能力套用到所有模型。

## 常见问题

**本地 AI 能离线使用吗？** 已准备好运行环境和模型后，本地推理可以留在电脑上；下载、依赖、更新、网页及主动连接外部服务仍需要网络。

**Windows 和 Linux 也能运行 MLX 吗？** 当前 MLX 与 Splash 集成为 Mac 专属；Windows 使用适配的 llama.cpp / Prism，Linux 为预览支持。安装包构建通过不等于对应系统已完成所有实机验收。

**能代替办公排版验收吗？** 可以读取、编辑并预览已支持的文件；完整模型主导办公任务仍待验收，公式重算需要相应环境，渲染截图也不能代替人工排版检查。

**安装遇到提示怎么办？** Mac 包未完成苹果公证，请核对官方来源与校验值后按系统提示允许打开；Windows、Linux 按对应安装包说明操作。
<!-- evergreen:use-cases:end -->

<!-- evergreen:discovery:start -->
## 黑粉科技自制软件

按需求选用，也可以组合使用：本地模型交给方寸智匣，云端接口交给黑粉盒子，录制教程用黑粉录屏，影视英语学习用光影词库。

| 软件 | 适合解决的问题 | 官方下载 |
| --- | --- | --- |
| 方寸智匣 LocalBrain | 本地大模型、文件与媒体工作台 | [下载方寸智匣](https://github.com/HackerChi-Hub/localbrain-releases) |
| 黑粉录屏 HyphenScreen | 屏幕录制、教程剪辑、字幕与动画 | [下载黑粉录屏](https://github.com/HackerChi-Hub/HyphenScreen-Releases) |
| 光影词库 ScreenLex | 看电影学英语、字幕查词、生词复习 | [下载光影词库](https://github.com/HackerChi-Hub/screenlex-download) |
| 黑粉盒子 HyphenBox | 免费 AI API 发现、模型核验与统一接口 | [下载黑粉盒子](https://github.com/HackerChi-Hub/hyphenbox-release) |

## 分享与反馈

分享给朋友时，请复制本仓库首页或[官方网站](https://hyphentech.top)，让对方按自己的系统下载当前安装包。欢迎收藏仓库、点亮 Star，或在本仓库 Issues 提交使用体验、需求和脱敏问题。

关注[哔哩哔哩「黑粉科技」](https://space.bilibili.com/1846717524)、[YouTube 黑粉科技频道](https://www.youtube.com/@hyphentech_top)；公众号和视频号搜索「黑粉科技」，查看实际演示与使用教程。
<!-- evergreen:discovery:end -->
