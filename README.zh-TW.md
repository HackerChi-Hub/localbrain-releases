<!-- evergreen:intro:start -->
![LocalBrain · HyphenTech](screenshots/readme-hero.svg)

# 方寸智匣 LocalBrain · 本機 AI 大模型與檔案、媒體工作台

在一個桌面應用中管理本機模型、授權檔案與語音、圖片、影片、音樂工作。由黑粉科技開發，模型規劃任務並呼叫工具，程式保留真實執行回執。Apple Silicon Mac 整合 MLX、Metal llama.cpp、Splash 與 Prism；Windows 使用適配的 llama.cpp / Prism；Linux 為預覽支援。


<p align="center"><a href="README.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.en.md">English</a></p>

<p align="center"><a href="https://github.com/HackerChi-Hub/localbrain-releases/releases/latest"><img alt="立即下載" src="https://img.shields.io/badge/立即下載-18181b?style=for-the-badge&amp;logo=github" /></a> <a href="https://hyphentech.top"><img alt="官網" src="https://img.shields.io/badge/官網-334155?style=for-the-badge" /></a></p>
<!-- evergreen:intro:end -->

<!-- recent-features:start -->
## 近期新增與改進（最近 5 項）

- **2.5.8** · 2.5.8 全平台（Mac / Windows / Linux）全面升級智能體核心至 DeepSeek Harness 0.3.0-rc.1（Node.js 24.24.0 LTS，支援前綴快取無損提醒注入與舊版工作階段零重放恢復）並同步升級 llama.cpp b13171、mlx-serve 26.12.3、Sushi 1.9.3（解鎖 qwen4_moe 並排除 38.15 GiB SSD N-gram 虛佔記憶體）、Splash 1.8.1、Prism b12368 與 Trivy 0.77.0；正式上線 Cohere Transcribe 2（2B / 450M Nano 零幻覺極速語音識別）、Nanbeige4.3-3B（2.14 GB 端側推論）、Swift-Qwen4-35B-A3B（GGUF + MLX oQ4e-mtp 低思考開銷雙版）、Qwen4 Unbound v1.4、Qwen4 Sushi STQ 4bpw/3bpw 與 ACE-Music-V1-Flash（8bit/4bit 本地音樂生成），並重新整理 unsloth/Qwen4 1207 MTP 修訂版。
- **2.5.7** · 2.5.7 全平台（Mac / Windows / Linux）正式上線 MiniCPM5-15B-A2.5B 官方 DSpark 加速版（M5 Pro 實測 117.4–122.8 tok/s）與去審查版、MiniCPM5-1B 極速端側 GGUF（0.69 GB）、MiniCPM5-2B Apple 原生 MLX（1.43 GB）、Google MedGemma 2（26B-A4B MoE / E4B 醫學多模態，非臨床科研用）及 AtomicChat Qwen4-35B-A3B 單檔案去審查 GGUF（24.0–44.6 GB），同步升級 mlx-serve 26.12.2 與 llama.cpp b13024 並修復 *-DSpark.gguf 附屬權重識別。
- **2.5.6** · 2.5.6 全平台（Mac / Windows / Linux）上線 Qwen4-35B-A3B 優選去審查雙通道整包：Apple Silicon 原生 MLX oQ4e-mtp（dsif2012/Qwen4-35B-A3B-Uncensored-oQ4e-mtp，免 Python 遠端程式碼、常駐約 20.9 GiB、含 BF16 視覺與內建 MTP）與跨平台 Unsloth Dynamic 同構雙分片 GGUF（SC117/Qwen4-35B-A3B-abliterated-UD-GGUF 全 5 檔，中英雙模正交消融零降智、內嵌跨平台 MTP 且 20B N-gram 免佔獨顯顯存）。
- **2.5.5** · 2.5.5 全平台（Mac / Windows / Linux）升級 DocFactory 深度文章引擎（新增 article/editorial 現代排版預設、分色段落提示框、斑馬紋跨頁表頭表格與去機器腔深度成文規約，修復 lxml 表格邊框崩潰），修復多子代理唯讀工具名失配以真正打通並行聯網檢索與檔案讀取，並為 WebMiner 新增 Bing News / Google News 雙 RSS 國際新聞時效源。
- **2.5.4** · Mac 2.5.4 上線阿里開源 Qwen4-35B-A3B（MLX oQ4e-mtp 原生視覺 + Unsloth 動態 GGUF + 官方 GGUF），新增免 Python 單執行檔 mlx-serve 26.12.1 引擎並升級主線 llama.cpp 至 b12977；M5 Pro 64GB 實測 SSD mmap 卸載 20B N-gram 詞表讓 32.8 GiB 權重僅佔 21.0 GiB 空載實體記憶體（峰值 27.0 GiB），程式碼生成 77.9–82.0 tok/s、6 題 71 分看圖滿分零幻覺（89.8–100.7 tok/s）。
<!-- recent-features:end -->

## 2.5.8 · Mac / Windows / Linux 三平台同步發行

2.5.8 全平台全面升級嵌入式智能體核心至 `DeepSeek Harness 0.3.0-rc.1`（捆綁 `Node.js 24.24.0 LTS` 安全修補版，接入獨立工作階段儲存與原生工具註冊表、支援前綴快取無損 `<system-reminder>` 動態規則注入與舊版檢查點零重放恢復），同步升級五大受管推論執行環境與安全掃描器（`llama.cpp b13171`、`mlx-serve 26.12.3`、`Sushi 1.9.3` 解鎖 `qwen4_moe` 並排除 `38.15 GiB` 純 SSD N-gram 詞表虛佔記憶體、`Splash 1.8.1`、`PrismML prism-b12368-cefef7c` 與 `Trivy 0.77.0`）；正式隨包上線 `Cohere Transcribe 2`（`2B` / `450M Nano` 零幻覺極速 Apple MLX 語音識別）、`Nanbeige/Nanbeige4.3-3B-GGUF`（`2.14 GB` 端側推論）、`Swift-Qwen4-35B-A3B` 低思考開銷雙版（`ukisai` GGUF + `mlx-community` MLX `oQ4e-mtp`）、`nokeepai/Qwen4-35B-A3B-Unbound-GGUF`（`Unbound v1.4` 含 `RCO-IQ3`）、`beamster/Qwen4-35B-A3B-Sushi-STQ-4bpw`（及 `3bpw`）與 `mlx-community/ACE-Music-V1-Flash-8bit`（及 `4bit` 本機音樂生成），並重新整理 `unsloth/Qwen4-35B-A3B-GGUF` `1207` 新版 MTP 修訂。

[Mac DMG (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.8)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校驗](SHA256SUMS-2.5.8.txt) · [建置紀錄](BUILD-2.5.8.json)

## 2.5.7 · Mac / Windows / Linux 三平台同步發行

2.5.7 全平台正式上線 `MiniCPM5` 端側智能體家族（`openbmb/MiniCPM5-15B-A2.5B-GGUF` 配套官方 `DSpark` 草稿頭在 M5 Pro 64GB 實測提速至 `117.4–122.8 tok/s`、`AtomicChat/MiniCPM5-15B-A2.5B-Uncensored-GGUF` 五檔、`0.69 GB` 超輕量 `MiniCPM5-1B-GGUF` 與 `1.43 GB` Apple 原生 `MiniCPM5-2B-MLX`），新增 Google `MedGemma 2`（`26B-A4B MoE` / `E4B` 醫學多模態，僅供非臨床科研與學習）與單檔案免分片 `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF`（`24.0–44.6 GB` 六檔 + 內嵌 MTP + BF16 視覺），同步升級 `mlx-serve 26.12.2` 與 `llama.cpp b13024` 並修復後綴命名 `*-DSpark.gguf` 草稿檔案識別。

[Mac DMG (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.7)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校驗](SHA256SUMS-2.5.8.txt) · [建置紀錄](BUILD-2.5.7.json)

## 2.5.6 · Mac / Windows / Linux 三平台同步發行

2.5.6 全平台同步上線 `Qwen4-35B-A3B` 優選去審查雙通道整包：Apple Silicon 原生 MLX `oQ4e-mtp`（`dsif2012/Qwen4-35B-A3B-Uncensored-oQ4e-mtp`，由原生單執行檔 `mlx-serve 26.12.1` 直接承載、免 Python 遠端程式碼風險，SSD `mmap` 卸載 20B N-gram 詞表後常駐約 `20.9 GiB`，保留 BF16 原生視覺與內建 MTP 草稿頭）與跨平台 Unsloth Dynamic 同構雙分片 GGUF（`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` 全 5 檔 + 官方 `mmproj-BF16`，中英雙語×雙模正交消融零降智、內嵌跨平台 MTP 投機加速且分片 2 免佔獨顯顯存）。

[Mac DMG (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.6)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校驗](SHA256SUMS-2.5.8.txt) · [建置紀錄](BUILD-2.5.6.json)

## 2.5.5 · Mac / Windows / Linux 三平台同步發行

2.5.5 全平台同步升級 DocFactory 深度文章/專欄排版引擎（預設 `article` / `editorial` 現代版式、分色左描邊提示框、跨頁重複表頭斑馬紋表格與深度成文規約，修復新版 `lxml` 表格邊框崩潰），修復多子代理（Subagents）唯讀工具名失配以打通並行聯網檢索與檔案審閱，並為內建 `WebMiner` 新增 Bing News + Google News 雙 RSS 國際/國內即時新聞檢索；同步包含 2.5.4 接入的 `Qwen4-35B-A3B`（MLX `oQ4e-mtp` + Unsloth / 官方 GGUF）及 `mlx-serve 26.12.1`、`llama.cpp b12977` 升級。

[Mac DMG (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [Windows x64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage amd64 (2.5.5)](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校驗](SHA256SUMS-2.5.8.txt) · [建置紀錄](BUILD-2.5.6.json)

## Windows / Linux 2.5.3 · 外部 Inkling GGUF 啟動修復

外部匯入的單檔 Inkling GGUF 缺少 DSpark 草稿時，可以直接啟動。受管模型套件和未完成草稿仍執行完整性檢查。Windows 實測受管 Inkling Q2 工具往返，以及外部單檔啟動和問答。Linux Debian 和 AppImage 在 WSL2 Ubuntu 22.04 啟動通過，Linux 裸機 GPU 和新模型推論待實測。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256 校驗](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.3-win-linux/SHA256SUMS-2.5.8.txt)

## Windows / Linux 2.5.1

Windows/Linux 2.5.1 已完成本機安裝、技能卡統一記憶與原生 CUDA 工具往返驗收：「技能與記憶」升級為統一技能卡工作台，置頂內建「個人長期記憶（`personal-memory`）」核心卡，並與官方任務技能卡及自訂技能卡統一維護 `card_memories/<card>/*.md` 標準 YAML + Markdown 帳本；載入技能卡時依 `1800` 字元預算自動附帶本卡記憶與置頂個人記憶，內建純 CPU 中英混合（ASCII + CJK 2-gram/3-gram + BM25）檢索（零顯存佔用）；聊天新增 `/remember` 快捷指令與原生代理 `localbrain_skill_remember` 工具（單條 `500` 字上限、SHA-256 去重、不遞增 `policy.revision`），網頁讀取後自動進入「待確認技能卡記憶」防注入隔離佇列；並唯讀相容同步 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、DSH、Cursor（`.mdc`）、Windsurf、Cline、Continue 與 MCP `memory.jsonl`。Windows x64 覆蓋安裝（13,994 項檔案一致）、技能卡記憶寫入/網頁防注入隔離審批/無空格中文 BM25 檢索、`Unsloth b12651` CUDA 12.8 自檢與原生 GGUF Q2 工具往返驗收通過；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安裝啟動（14,020 項資源）與 ext4 包內 DSH 宿主校驗通過。`Atomic Engine` 冷專家串流與 `oMLX 0.8.3` 僅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推論、Unbound v2.1 權重及 Linux 模型推論尚未在本機實測；原始碼 CI 受 GitHub 帳單／額度限制未執行，本機測試（Rust 511、TS 全套、DSH 60）與遠端 CI 分開記錄。Mac 2.5.1 原包保留，三平台 `latest.json` 統一對齊至 2.5.1。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [驗收紀錄](VERIFICATION-2.5.1-WIN-LINUX.md)

## Windows / Linux 2.5.0

Windows/Linux 2.5.0 已完成本機安裝、對話頁「超級權限」全鏈路與原生 CUDA 工具往返驗收：對話頁輸入框右側（`[附件]` 與 `[停止]` / `[傳送]` 旁）上線對話級 `[超級權限]` 獨立按鈕（`54px` 等高對齊，支援閒置與 `產生中...` 即時切換），開啟前強制彈出後果擔責確認視窗（`使用者須對一切後果負全部責任`）並常駐警示橫幅與一鍵 `[退出超級權限]` 入口；依 `sessionId` 嚴格記憶體隔離（新建或切換對話預設關閉），開啟後解鎖原生 `run_shell_command`（Windows 採用 `PowerShell -NoProfile -NonInteractive -ExecutionPolicy Bypass` 與標準磁碟機路徑正規化、Linux 採用 `bash`）、`write_any_file` 與 `remove_path`（內建 `/`、`~`、Windows `C:\Windows`·`C:\Users`·`C:\Program Files` 及 Linux `/usr`·`/etc`·`/home` 系統根目錄防誤刪硬保護），同步解除本對話 `system` / `network` 目錄與指令白名單及逐次確認彈窗。Windows x64 覆蓋安裝（13,994 項檔案一致）、超級權限彈窗/對話隔離/PowerShell 執行/系統根目錄攔截、`Unsloth b12651` CUDA 12.8 自檢與原生 GGUF Q2 工具往返驗收通過；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安裝啟動（14,020 項資源）與 ext4 包內 DSH 宿主校驗通過。`Atomic Engine` 冷專家串流與 `oMLX 0.8.3` 僅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推論、Unbound v2.1 權重及 Linux 模型推論尚未在本機實測；原始碼 CI 受 GitHub 帳單／額度限制未執行，本機測試（Rust 508、TS 全套、DSH 60）與遠端 CI 分開記錄。Mac 2.5.0 原包保留，三平台 `latest.json` 統一對齊至 2.5.0。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [驗收紀錄](VERIFICATION-2.5.0-WIN-LINUX.md)

## Windows / Linux 2.4.9

Windows/Linux 2.4.9 已完成本機安裝、引擎升級與多配置掛載驗收：跨平台獨立 `inkling-gguf` 升級至 `Unsloth b12651-mix-c7059d6`（Windows CUDA 12.8 / Vulkan、Linux Vulkan），同時相容 `inkling2` 與主線 `inkling2_loop` 並解鎖 `Q8_0` KV 快取；發現頁上線 `nokeepai/Inkling-2-Mini-Unbound-GGUF`（`v2.1` `IQ2_M / IQ3_M / Q4_K_M` + `mmproj-Q8_0` + `DSpark`）、主線 `unsloth/Inkling-2-Mini-GGUF` 與 `RX5950XT/Inkling-2-Mini-Uncensored-Strata`（`SQ-10/15/20` + `Vision.strata`），合併獨立單檔案 `.gguf` 掛載、軟連結外部目錄防環掃描、`.localbrain-reference.json` 路徑載入授權及對話原生看圖統一判定。Windows x64 覆蓋安裝、`Unsloth b12651` CUDA 12.8 探針、原生 GGUF Q2 工具往返、新舊卡片隔離及單檔案 `.gguf` 掛載/移除驗收通過；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安裝啟動與 ext4 包內 DSH 宿主校驗通過。`Atomic Engine` 冷專家串流與 `oMLX 0.8.3` 僅限 Apple Silicon Mac；Strata 在 Windows/Linux 上的推論、Unbound v2.1 權重及 Linux 模型推論尚未在本機實測；原始碼 CI 受 GitHub 帳單／額度限制未執行，本機測試（Rust 505、TS 1720+、DSH 60）與遠端 CI 分開記錄。Mac 2.4.9 原包保留，三平台 `latest.json` 統一對齊至 2.4.9。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [驗收紀錄](VERIFICATION-2.4.9-WIN-LINUX.md)

## Windows / Linux 2.4.8

Windows/Linux 2.4.8 已完成本機安裝與真實模型目錄介面驗收：徹底解決新上架模型下載完畢仍顯示未完成、重開發現頁錯落到未安裝量化檔位、跨檔位虛報快取位元組與外部模型目錄無法移除的問題。統一量化子目錄（如 `Q2_K_XL/` + 根部共享 `dspark`/`mmproj`）與外部庫辨識、預設聚焦已安裝檔位、依主權重隔離斷點快取，並打通 `managed` / `library` / `reference` 三類來源的移除目標路徑與確認提示，補齊涵蓋全量 `CURATED_MODELS` 的跨配置回歸門禁。Windows x64 安裝核對（13,994 項）、CUDA 執行環境校驗、GGUF Q2 工具往返及本機 `Q2_K_XL` / `Strata SQ-10` 狀態與外部庫移除驗收通過；Linux Debian/AppImage 在 WSL2 Ubuntu 22.04 安裝啟動與 ext4 包內 DSH 宿主校驗通過。Strata 在 Windows/Linux 上的推論及 Linux 模型推論尚未實測；原始碼 CI 受 GitHub 帳單／額度限制未執行，本機測試（Rust 501、TS 1695、DSH 60）與遠端 CI 分開記錄。Mac 2.4.8 已在 Apple Silicon 本機完成實盤建置與安裝驗收並同步上線。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [SHA-256](SHA256SUMS-2.5.8.txt) · [驗收紀錄](VERIFICATION-2.4.8-WIN-LINUX.md)

## Windows / Linux 2.4.7

Windows/Linux 2.4.7 已完成本機安裝驗收，首頁模型統一顯示，移除 PolyStrata 獨立說明卡片，安裝與接入收進「新增模型」。Windows GGUF Q2、CUDA 引擎與工具往返通過；Linux Debian/AppImage 在 WSL2 Ubuntu22.04 安裝啟動、宿主檢查通過。Strata Windows/Linux 推論未實測，Locals 限 Apple Silicon。Python 全套未通過：Mac Locals 測試缺少 locals 依賴，畫布變化斷言連續複測失敗；這兩項不列為已驗證能力。原始碼 CI 因帳單／額度限制未執行，作者已授權先發布已驗證範圍。Mac 原包保留。

[Windows x64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian amd64](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage)


## Windows/Linux 2.4.3 · Inkling GGUF 與 DSpark

三檔量化下載與獨立固定引擎；預設 DSpark。Windows 已安裝並通過原生 Q2、工具往返與記憶體標籤檢查；Linux 已在 WSL2 Ubuntu22.04 安裝、啟動並檢查包內引擎。Q3/Q4及Linux模型推論未實測，小輸出額度仍可能被思考耗盡。原始碼CI因帳戶額度／付款限制未執行，本機測試不冒充遠端CI。Mac保留2.4.3。



## Windows / Linux 2.3.7：FLUX 3 Image Klein 可用，GGUF 圖像引擎依驅動選後端

Windows x64 與 Linux amd64 現在能下載、啟動並實際生圖與改圖。GGUF 圖像引擎（`stable-diffusion.cpp` `master-1106-532d2c1`）依驅動選包：Windows 驅動 ≥570.26 安裝 CUDA 12.8 版，低於該門檻的 NVIDIA 安裝同版本 Vulkan 版（仍走顯示卡），沒有 NVIDIA 才安裝 CPU 版；Linux 使用同一提交在 Ubuntu 22.04（glibc 2.35）上建置的 CPU 包，避開上游包對 glibc 2.43 的要求。所選封存檔與 6.30 GiB 三件套都先核對 SHA-256，安裝回執記錄實際後端。

RTX 4070 Laptop 8GB、驅動 546.26 實測（應用內受管鏈路，自動選 Vulkan）：`1024×1024` 十六步文生圖伺服端 32–59 秒、顯存峰值 5.3–7.1 GiB；單參考圖加座標框編輯 72–84 秒、顯存峰值 6.3–7.1 GiB。Ubuntu 22.04 WSL2（32 執行緒 CPU）`512×512` 十六步 190.4 秒；Linux 本批只有 CPU 後端。CUDA 12.8 分支需要 NVIDIA 570.26 以上，本機驅動 546.26 未實測該分支。`--auto-fit` 不是命令列參數，而是引擎依即時可用顯存自動規劃。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [完整驗收](VERIFICATION-2.3.7-WIN-LINUX.md)


## 2.3.4 · Mac 生圖與改圖

方寸智匣 2.3.4 提供 Mac、Windows 和 Linux 安裝套件。MiniMax H3-Image 可在 Apple Silicon 與 macOS 26 以上使用。進入「對話 → 本機多媒體工具」即可生圖或編輯參考圖，也可選擇已有的官方提示詞擴寫模型。Mac 實測通過原生 4096×4096 生圖與參考圖編輯。

[發行說明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校驗檔](SHA256SUMS-2.5.8.txt) · [驗收紀錄](VERIFICATION-2.3.4.md)

## Mac 2.3.3：受管 Splash 1.6.0

Mac 受管 Splash 的新裝基準升至 1.6.0。既有使用者可到「設定 → 執行環境與診斷」檢查環境更新，確認 Splash 版本後升級。程式驗證官方封存檔與服務介面，保留上一版供回復，繼續使用既有模型權重。

上游這版集中改善記憶體受限時的請求排程、快取回收和異常復原，並強化分片 GGUF 支援。速度仍受模型、草稿配對和並行負載影響。

安裝版沿用 Qwen3.8-27B-4bit，在 256K 服務視窗下通過中文回覆、串流輸出和嚴格工具參數往返。實際切換過 1.5.0 → 1.6.0 → 1.5.0 → 1.6.0。256K 是服務視窗，回覆驗收使用短輸入。

Mac 安裝包為 75,350,839 位元組，使用本機臨時簽章，未經 Apple 公證。Windows 和 Linux 正式版為 2.3.2。安裝包的 SHA-256 為 `50755c412ccacccbe1350aab9026aa561b137e8d7c0d161fdce8344adc8d1983`。

[下載 Mac 2.5.8](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [發行說明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校驗檔](SHA256SUMS-2.5.8.txt) · [實測範圍](VERIFICATION-2.3.3-MAC.md) · [官方發行說明](https://github.com/incoai/splash/releases/tag/1.6.0)

## Windows / Linux 2.3.2：線上建置與簽章

2026-11-06，原始碼 `b7eb0eb`。Windows x64 NSIS、Linux amd64 Debian 與 AppImage 由 GitHub Actions 線上建置；更新器簽章由本機私鑰對 CI 產物產生。**只完成建置、簽章與雜湊核對，未在 Windows / Linux 上安裝執行**；功能驗收在 macOS 2.3.2 完成。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [完整驗收](VERIFICATION-2.3.2-WIN-LINUX.md)

SHA-256：exe `d3ac974d4b912d9aab2a57e2f49cde2ee4ed4dfcc39d4da72d40b28108eaeaab`、deb `bac2cbdaa804dc70057b6418d072593533b00ae108c6c43b7a4f8faf931e3d12`、AppImage `853f0a49e3a78e5bd260ddba5f188d4cdc7cb98ea43e8bc42c59e85ba494ce2b`。

## Mac 2.3.0：Drama 3 本人聲音複製、長稿配音與分段修改

這次把 Fish Audio Drama 3 放進同一套配音流程：選好模型與本人參考聲，輸入全文；生成後若只想改時間、數字或語氣，可在工程中選一段重新生成，其餘音訊沿用原檔，完整新版本另存，原稿與原音訊均保留。

Mac 使用 [Drama 3 的 MLX 4bit 社群轉換版](https://huggingface.co/mlx-community/fish-audio-drama-3-4bit)，不是 Fish Audio 官方 Mac 發行版；[官方原模型與說明](https://huggingface.co/fishaudio/drama-3)另列。既有完整權重可匯入，不必重新下載。Drama 3 使用獨立語音環境，不升級原有語言模型、語音或轉寫環境。下載及商用前，請分別閱讀原模型與轉換倉庫的現行授權條款。

### 本人聲音怎麼用

1. 在「發現」找到 Drama 3，下載或匯入既有模型，只補缺少檔案。需要準備環境時，到「設定→執行環境與診斷」安裝或驗證 Drama 3 語音環境。
2. 在「設定→語音合成」選擇本人參考錄音，填入與錄音一致的準確轉寫。參考聲與轉寫是一組，更換錄音時一起核對。
3. 從首頁或「對話→本機多媒體工具→配音」進入，選擇 Drama 3，輸入正文並生成。配音入口共用所選模型與參考聲，完成後可播放及開啟輸出檔案。

### 情緒怎樣控制

「語氣補充」可寫「輕快自然，帶一點笑意」或「平靜地解釋」。程式會轉成模型實際接受的方括號表達標籤；正文亦可在相應位置寫 `[laughs]`、`[sighs]`、`[whispers]`。先用一小段試聽，再套用至長稿；不同文本與參考聲的表現會有差異。

目前沒有精確語速、強制語言或精確毫秒停頓控制；不支援的參數會明確提示。也不將所有自然語言描述宣稱為穩定、可量化的情緒強度控制。

### 長稿怎樣儲存及繼續改

輸入完整稿件後直接生成。模型原生分塊時攜帶首段與前一段上下文，程式保留全文、分段音訊、完整 WAV、工程、設定及日誌，不自動刪字或壓縮時長。生成後開啟配音工程，選擇要修改的段落，改詞或調整情緒，再點「僅重生成這一段」；新版本儲存後可與舊版對照試聽。

局部修改的範圍是**一個完整分段**。其他段落逐位元組保留，所選段重新生成並無損拼接，原版本不覆蓋；這與取樣級音訊填補或官方伺服器端的歷史 VQ 延續介面不同。修改後的語速、段長及接縫自然度仍須試聽。既有生成任務執行時，新請求提示佔用，不停止目前任務。

### 已安裝版本實際核對了什麼

獨立 HTTP 測試輸入211字，生成3個原生段、45.929秒音訊；只修改中間段後另存36.409秒版本，另外兩段逐位元組一致。安裝版原生介面另生成2段、24.335秒配音，把首段「三點」改成「四點」並調整情緒後儲存24.102秒新版本，第二段位元組保持；獨立轉寫讀回「明天下午4點」。音色相似度、情緒自然度及拼接聽感留待試聽，不以轉寫分數代替音質評分。

15,655項安裝檔案、權限與連結和建構一致；應用程式簽章、更新套件驗章與 DMG 校驗通過，為本機簽章、未經 Apple 公證。前端1671項、Rust478項、受管 Python399條案例通過，另有跳過或忽略項。長稿鏈路已測試，數小時成品及新機器線上從零安裝環境未單獨驗收。

[下載 Mac 2.3.2（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [發行與更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [完整驗收](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/VERIFICATION-2.3.0-MAC.md)

安裝包75,327,316位元組，約75.3MB。SHA-256：`47723f13f004cc70ad7ae02845ad9658f8dde6c581997bc19ded08b4bb1e276e`。本次同時提供 Windows/Linux 2.3.2 線上建置包（見上方小節，未在對應平台安裝執行）；2.2.9 原包與分平台清單保留。既有模型、環境、資料及任務不作變動。下方舊文、舊圖及各版記錄保留原日期與驗收範圍，目前下載以本節及下載表為準。

## Windows / Linux 2.2.9：分開顯示已安裝環境與容器離線

設定→執行環境與診斷現在只將確認缺少或檔案不完整的元件計入「一鍵安裝缺少元件」。容器服務尚未連接時，既有工具不再一併顯示為需要重裝；映像與資料卷標為待核實，先啟動容器服務，再重新整理狀態。查詢失敗會保留具體原因，不用空清單代替失敗。既有外部工具的受管副本仍須單獨選擇。

執行環境頁面會在維護結束、重新進入及視窗恢復時重新讀取清單，減少舊狀態停留。Windows x64 提供安裝程式，Linux amd64 提供 Debian 與 AppImage；本輪 Linux 安裝與啟動驗收使用 Ubuntu 22.04 WSL2/Xvfb，不作為裸機 GPU 驗收。

Mac 端已獨立發布 2.2.9，本批保留其正式安裝資產及更新清單；H3、LTX、Pika 影片後端仍限 Apple Silicon Mac。本批未接入先前調查的新模型，也未升級使用者驅動、模型權重或特殊推理引擎。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [Verification](VERIFICATION-2.2.9-WIN-LINUX.md)

## Mac 2.2.9：分開顯示安裝狀態與服務連線

工具已安裝，卻被統計成「缺少13項」，本次修復這項誤判。容器服務連線失效時，軟體無法確認其中的工具；現在顯示「狀態待核實」，先恢復連線再讀取清單，不將查詢失敗計為檔案遺失。

進入「設定→執行環境與診斷」，頂部只統計確認缺少或不完整的元件。已安裝元件不重複安裝；既有容器服務、套件管理器及構建工具保留原版本，單項不提供解除安裝。前景每30秒自動偵測，返回視窗立即重新整理，維護期間暫停輪詢。

容器啟動會等待實際服務回應，單獨一條「已經執行」日誌不再代替就緒結果。歷史維護失敗仍可展開；目前已恢復時顯示「上次維護未完成；目前偵測已就緒」。連線失效時保留原磁碟、映像與資料，不自動重新啟動或重建虛擬機。

11月5日實際安裝版識別27項受管元件及3項既有系統依賴，缺少0項、待核實0項；單選Sushi、系統依賴按鈕、舊錯誤詳細資訊與手動重新整理均已實際點選核實。15,653項安裝子項目、權限及連結一致，模型與執行環境目錄、設定及影片資料庫摘要保持。應用程式及更新套件驗簽、DMG校驗與掛載核對通過；本機簽章，未Apple公證。本輪未重新生成影片，原有影片實測與截圖保留各自日期。

[下載 Mac 2.2.9（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [發行與更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [完整驗收](VERIFICATION-2.2.9-MAC.md)

套件為75,310,516位元組，約75.3MB。SHA-256：`8323c521ec6d0fb39fcd838a1c38636e775381559c9211213ec24ead39dc342a`。Windows/Linux繼續使用既有2.2.8原套件、簽章及獨立更新清單；下方舊文、舊圖與歷史驗收保留，現行下載以本節及下載表為準。

## Mac 2.2.8：影片尺寸提前校驗，同步封存安全修復

Mac正式套件補齊後續安全修復，並公開先前候選的解析度設定。先選模型，再選常用解析度預設或自訂畫幅；即時顯示合法尺寸、對齊、邊長與面積限制。不合法值保留原輸入，使用者主動選取後才變更，不自動縮圖、截短或降低畫質。

![自訂尺寸即時提示，11月2日安裝版驗收](screenshots/2.2.8-mac/resolution-validation.png)

記憶體提示區分引擎預算與目前可用記憶體；未知峰值只作提示，實際執行保留原參數並受引擎預算約束，像素與影格相對規模不冒充精確預測。

![LTX解析度與記憶體提示，11月2日安裝版驗收](screenshots/2.2.8-mac/ltx-resolution-memory.png)

原始碼解壓前同時檢查兩套系統路徑規則，拒絕絕對路徑、磁碟機、目錄穿越、符號連結、硬連結及特殊檔案。合法原始碼正常解壓，既有原始碼直接復用；保留模型、環境、正式設定與錄製素材，不必清空模型重裝。

11月3日新套件已安裝：15,653項檔案、權限及連結一致，應用程式、更新套件及可信簽註驗簽與DMG校驗通過；本機簽章、未Apple公證。安裝套件實際解壓實作8項回歸及系統MCP檔案讀寫通過；前端主測試1668、Rust474、Python395條單元用例及兩項腳本、DSH53項通過，另有明確略過項。原生輔助功能讀回2.2.8、既有模型與0項服務執行中；原生操作工具服務不可用，本輪未重做全部點選或生成新影片。11月2日六段影片與尺寸驗收保留為先前獨立記錄。

[下載 Mac 2.2.8（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [正式發行與更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [本輪驗收](VERIFICATION-2.2.8-MAC.md)

DMG為75,294,743位元組，SHA-256：`4b66333e2778a637291e069fd2bd7cd7836b3e07f3877cf4bd3795e3ca2e2481`。Windows/Linux保留獨立發布2.2.8的原套件、簽章及清單。下方各版保留當時狀態，現行下載以本節和下載表為準。

## Windows / Linux 2.2.8：同步最新資源，補齊跨平台解壓校驗

Windows與Linux本批同步至2.2.8，內部工具套件隨主程式升級。原始碼封存解壓同時檢查POSIX與Windows路徑，拒絕絕對路徑、磁碟機、上層目錄穿越與連結，保留既有原始碼及執行環境。

Windows安裝版核對五個適用模組從2.2.4遷移並保留回退、既有Qwen3.8 2B請求、文件讀寫與維護狀態；Linux分別驗收Debian及AppImage的資源、宿主初始化與WSL2/Xvfb啟動。模型請求和文件工具為獨立檢查，不代表自主完成複雜任務。

H3、LTX、Pika及影片增強仍僅適配Apple Silicon Mac，本批未啟用Windows/Linux影片後端。近期調查的Bonsai、LFM3與低顯示記憶體圖片方案尚未接入，不列為已可用模型。Mac正式下載保持2.2.7，Mac2.2.8六段影片屬獨立候選驗收，不借用為兩平台成績。保留使用者模型、驅動程式、特殊引擎及既有設定。

[Windows](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · [Verification](VERIFICATION-2.2.8-WIN-LINUX.md)

## Mac 2.2.7：選好模型，再選影片功能

影片增強現在共用同一流程：先於探索頁準備模型與可選功能，進入對話後選模型、生成方式、增強和參數，最後點「產生影片」。H3四步、八步加速放在MiniMax H3八位模型下；Transition首尾影格過渡、Layout預演轉成片放在LTX-2.5下。一般生成保留，H3加速預設關閉。

![探索頁 H3 加速](screenshots/2.2.7-mac/discover-h3.jpg)

![探索頁 LTX 功能](screenshots/2.2.7-mac/discover-ltx.jpg)

四項功能重用兩個基礎模型。已有完整H3八位轉換檔時，可跳過約41.4GB原始骨幹。先選擇模型目錄或使用既有檔案；新使用者先核對安裝清單中缺少的共用檔案、適配器及環境。模型、轉換、快取與影片隨所選目錄保存，支援外接磁碟、暫停、續傳及固定摘要校驗；安裝不會自動生成。

1. 在探索頁連接MiniMax H3八位或LTX-2.5既有目錄，安裝或啟用需要的功能。
2. 點「前往使用」，於統一工作台先選模型；H3選一般取樣、四步或八步，LTX選一般文字、首尾影格過渡或預演轉成片。
3. Transition提供首尾兩圖；Layout提供24影格/秒、等長預演及同構圖外觀圖，再設定畫幅、影格數與種子。
4. 生成完成後預覽、定位檔案或引用到對話，並由回執核對實際參數、用時及日誌。

Layout需要官方存取權及本機Hugging Face權杖，軟體不代為同意帳號資訊共享條款。匯入檔案只建立引用，關閉增強保留檔案；解除安裝僅處理軟體下載且登記的適配器，保留共用基模、環境、輸入與影片。既有工作占用時不自動停止其他模型。不重下載Pika，不暗自降低畫幅或解碼精度。

### 四項安裝版短片實測

M5 Pro、64GB，從安裝版2.2.7原生介面逐項生成，同一句玩具小車提示詞、種子22704、24影格/秒。約一秒小樣確認呼叫，不代表五秒720P速度；MLX峰值為活動配置，不是整機記憶體。

|功能|實際輸出|用時|MLX活動峰值|
|---|---|---:|---:|
|H3四步|256×256，22影格，約0.92秒|21.56秒|25.63 GiB|
|H3八步|256×256，22影格，約0.92秒|25.96秒|25.63 GiB|
|Transition|384×256，25影格，約1.04秒|27.61秒|21.81 GiB|
|Layout|384×256，25影格，約1.04秒|33.28秒|24.57 GiB|

![H3 四步實測影格](screenshots/2.2.7-mac/h3-4-contact.jpg)

![H3 八步實測影格](screenshots/2.2.7-mac/h3-8-contact.jpg)

H3分別執行四次、八次真實前向計算，208層匹配，完整32位影片解碼。減少取樣計算不保證所有內容細節都等同一般取樣。

![Transition 實測影格](screenshots/2.2.7-mac/transition-contact.jpg)

Transition採2.3適配器搭配2.5八位蒸餾基模的相容配方，576對匹配，非原生2.3全功能驗收。

![Layout 實測影格](screenshots/2.2.7-mac/layout-contact.jpg)

Layout使用明確準備的25影格預演，保留原81影格素材；480對適配層匹配，完成兩階段控制。輸入須與請求等長，不自動截短或變速。四段影片及音訊解碼、畫幅與影格數核對通過，保留原音軌；有音軌不等於聲量、台詞和音畫同步已完成聽感驗收。高解析度、長片與複雜場景仍需另測。

### 下載與安裝核對

Apple Silicon Mac2.2.7 DMG為92,790,171位元組，約92.8MB。構建、映像及安裝的15,652項檔案、權限與連結一致，應用程式、更新簽章及映像校驗通過；本機簽章，未Apple公證。Rust474項、前端1660項通過，另有明確略過項；Python49檔通過。未重下載全部大型基模驗收全新機器，亦未在Windows/Linux驗收影片推論。

[下載 Mac 2.2.7（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · [完整下載與更新](https://github.com/HackerChi-Hub/localbrain-releases/releases/latest) · [驗收記錄](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/VERIFICATION-2.2.7-MAC.md)

SHA-256：`a0eea9853c6f5c8f8ff142749257c6ae4e5b426bb1a75f0646c21a9f3523c89f`。

本輪只更新Mac，Windows/Linux保持2.2.4。下文保留各版當時說明與舊圖，不將歷史條件當成本輪新成績。

## Windows / Linux 2.2.4：保留啟動錯誤原因，修正內部工具升級

模型啟動失敗保留真實錯誤，程序回收後仍可診斷。內部工具版本跟隨宿主，避免固定1.0.0跳過更新；自訂外掛安裝仍關閉。

Windows隔離驗收由2.2.2應用的1.0.0模組升到2.2.4，保留舊模組回退；貼上副本、維護回執、既有2B請求與真實文件讀寫分別驗收。

Pika H3 Flex目前僅Apple Silicon/MLX適用；Windows/Linux顯示不適用，不借用Mac影片成績或下載Pika權重。

兩平台DSH各53通過，Windows Rust454通過/37略過，前端1650通過/2略過、介面卡14、佇列7通過，Python46檔（44個單元檔375用例及兩個腳本）與安全7項通過。背景任務首輪400毫秒等待失敗，改為有界就緒輪詢與斷言前清理，完整重跑通過。Linux限Ubuntu22.04 WSL2/Xvfb，非裸機GPU或媒體推理。CI限制與發布狀態見驗收。

[Verification](VERIFICATION-2.2.4-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac段落保留首次發布時的獨立驗收範圍，Windows/Linux本批以上文為準。

## Mac 2.2.4：Pika H3 Flex 文字與首幀有聲影片

Pika H3 Flex 已合併到方寸智匣主專案：可用文字描述產生短片，也可用一張本機圖片作為首幀。目前管線固定六步、124 幀、每秒 24 幀，輸出約 5.17 秒有聲影片；尾幀、多參考圖及自動續段尚未接入。它使用 Pika 專用適配器，不會將 Wuli 或一般 H3 權重當成 Pika 執行。

需要 Apple Silicon Mac、macOS 26 或更新系統，建議 64 GB 統一記憶體。原始檔案約 78.2 GB，Q8 轉換及適配器另需約 23 GB，下載前請預留足夠磁碟空間。既有完整檔案及有效下載片段會沿用。模型原件、轉換檔、快取與回執留在軟體受管目錄，Pika 使用獨立執行環境，保留其他模型及環境。產生影片前，請先確認其他大型模型任務結束並釋放相應記憶體。

使用步驟：

1. 在「發現」準備 Pika H3 Flex；既有檔案可直接沿用。
2. 在「設定 → 執行環境與診斷」安裝或校驗 Pika 專用環境。
3. 在「設定 → 多媒體後端 → 影片產生」選取既有 Pika 模型並儲存。
4. 在對話頁選擇影片工具，使用「純文字產生」或「首幀參考（圖生影片）」。先用 256×256 或 448×256、六步、124 幀測試。

同一天先前的開發驗收，在 M5 Pro、64 GB、256×256、六步及固定種子條件下，文字產生耗時 63.71 秒，首幀產生 64.12 秒；引擎觀測峰值分別為 25.658 GiB 及 26.540 GiB。先前安裝版的真實 MCP 呼叫產生 448×256 樣片耗時 102.90 秒。三份樣片均有 124 幀及 32 kHz 雙聲道音軌，完成解碼及非靜音檢查；這些是本機小樣，不是跨裝置速度承諾，音軌檢查也沒有代替人耳聽感評測。

![先前 Pika 文字產生樣片：首、中、末幀](screenshots/2.2.4-mac/pika-text-contact.jpg)

![先前 Pika 首幀產生樣片：首、中、末幀](screenshots/2.2.4-mac/pika-first-frame-contact.jpg)

本次由合併後的主專案重新封裝安裝，15,401 項檔案、權限及連結與映像和更新封存檔一致，應用程式及更新包簽章通過，尚未 Apple 公證。Pika 與媒體介面的 13 項針對性測試通過；合併階段另有 Rust 467 項及前端 1,650 項通過的記錄。本次重新封裝沒有重下載模型，也未執行影片產生，文字與首幀效果依作者要求留待本人驗收。內部工具包隨宿主版本更新，活動任務占用時延後切換；修正舊工具包因相同版號而跳過升級，以及未設為預設的媒體模型被過濾的問題。

本次僅提供 Mac 新包。Windows/Linux 繼續使用獨立發布的 2.2.2，Mac 的 Pika 結果不代表其他平台已適配。[查看本輪核對及實際驗收範圍](VERIFICATION-2.2.4-MAC.md)。

[Mac 2.5.8 發行頁](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [下載 Mac 2.2.4（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg)

Mac DMG SHA-256：`63f040f7ea65df5afe4a28b8e7d9b64c4686db0ed2772ee81b6b70dd3a8495a0`。


## Mac 2.2.3：啟動失敗顯示實際原因

Mac 2.2.3修復模型啟動時誤報「後端已被移除」的問題。狀態重新整理先回收退出程序後，啟動呼叫仍保留本次退出狀態與日誌；Sushi駐留預算與上下文快取超限時顯示引擎報告的實際數值。模型與執行環境保留，不自動修改參數、不提高系統記憶體上限，也不重新下載權重。參數超限時，請到設定→執行環境與診斷手動降低駐留預算或上下文再重試。

本機安裝版已從首頁按啟動並讀回真實預檢失敗原因，失敗後按鈕恢復，模型卡仍在；15,639項檔案、權限與連結一致，設定校驗值未變。Rust回歸462通過、39略過，應用簽章、更新封存檔驗簽與映像校驗通過，未做Apple公證。作者於2026-10-31明確批准本次原始碼說明CI計費限制例外，本機檢查通過不冒稱遠端CI通過。Windows/Linux保持獨立發布的2.2.2。

[Mac 2.2.3](VERIFICATION-2.2.3-MAC.md)



## Windows / Linux 2.2.2：環境維護回執與貼上附件

設定→執行環境與診斷統一安裝、更新、校驗、回滾、卸載與快取操作，維護結果按元件保存。明確檢查官方更新，模型啟動不更新引擎；Windows/Linux獨立更新通道目前僅支援Trivy，llama.cpp與Prism保留已驗證多資源安裝器，不借用Mac六引擎成績。貼上建立檔案或圖片草稿，手動傳送後讀取；影片與未知二進位僅引用，不宣稱已理解。DSH固定0.2.1-rc.5，Node22.23.4依官方散列準備。Windows安裝版驗證原檔引用、貼上副本建立及刪除、Torch實際校驗回執、既有2B請求及DOCX/Markdown。Linux限WSL2/Xvfb啟動和宿主初始化，不代表裸機GPU、媒體生成或系統剪貼簿實際手勢驗收。Windows Rust445通過/37略過，前端1650通過/2略過，介面卡14、佇列7、兩平台DSH各53通過；Python43檔371用例與兩個腳本分別通過，安全7通過。瀏覽器畫布首輪失敗，單獨重跑通過，保留不穩定性記錄。本批CI帳戶限制及作者例外批准見驗收。

[Verification](VERIFICATION-2.2.2-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac段落保留首次发布时的独立范围，Windows/Linux当前批次以上文为准。

## Mac 2.2.2：統一環境維護與對話貼上

Mac 2.2.2 已完成本機安裝驗收並正式發布。作者於2026-10-31批准本輪原始碼CI計費限制例外；本機檢查通過，不冒稱遠端CI通過。安裝版已驗證統一按鈕、六個獨立引擎升級、資料庫結果回報與 Trivy 雙向回滾；既有 Splash 1.5 模型完成一般回覆和圖片理解。圖片、文字和影片可貼入對話，手動傳送後才讀取，影片目前只引用位置。內嵌 Harness 適配到 0.2.1-rc.5。Mac 本機簽章、未 Apple 公證；Windows/Linux 維持 2.2.1，由作者另行打包。

[Mac 2.5.8 詳細驗收](VERIFICATION-2.2.2-MAC.md)。以下舊版段落保留當時範圍，目前平台狀態以下載表為準。



## Windows / Linux 2.2.1：維護階段清楚顯示，完成及時更新

Windows及WSL2 Debian已建置安裝2.2.1，另提供AppImage；保留Mac2.2.1原有安裝包。設定→執行環境與診斷僅在有效下載位元組與總量齊全時顯示百分比；準備、安裝、解壓縮、校驗與卸載顯示階段，切換時清除舊數字。主漏洞庫與Java索引庫分別說明快取、下載來源及校驗；完成、失敗或暫停先結束維護提示，再更新真實清單。Windows原生Torch校驗、既有2B模型請求、35項MCP清單與真實DOCX/Markdown通過；受控介面另驗證37.5%位元組樣本與慢更新，不冒稱Windows真實下載。Windows Rust435通過/36略過，前端1641通過/2略過，介面卡14與佇列3項通過，兩平台DSH各53通過，完整Python45檔與額外安全7項通過。Linux限Ubuntu22.04 WSL2/Xvfb；不擴大為裸機GPU、媒體生成或完整Harness8K任務已通過。作者已明確批准本批Windows/Linux2.2.1以本地驗收例外發布，並記錄原始碼CI帳戶限制；本地通過不冒稱線上原始碼CI通過。

[Windows/Linux verification](VERIFICATION-2.2.1-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

以下Mac 2.2.1段落保留2026-10-30首次發布時的獨立範圍；Windows/Linux本批狀態以上文為準。

## Mac 2.2.1：維護階段與真實下載進度

維護不再固定顯示0%。開啟「設定 → 執行環境與診斷」：只有取得有效下載位元組與總量才顯示百分比；準備、解壓縮、相依套件安裝、校驗及解除安裝顯示具體階段。容器漏洞庫分別說明主庫與Java索引庫的有效期檢查、快取重用、下載來源及提交；完成後立即結束維護提示，再更新真實狀態與回執。

本機已安裝並完成真實49.0MB工具下載與容器漏洞庫快取維護驗收：下載完成後自動改為已安裝；兩份有效資料庫保留原下載時間，本次核對時間自動更新。沒有清庫製造重新下載，也沒有下載大型模型。Mac為本機簽章、更新包獨立驗簽通過，未Apple公證。Windows/Linux維持2.2.0並保留舊發行物；完整範圍與發布檢查邊界見[本輪核對](VERIFICATION-2.2.1-MAC.md)。

![安裝版真實下載位元組、速度與百分比](screenshots/2.2.1-mac/measured-download.png)

![安裝版未知總量只顯示具體校驗階段](screenshots/2.2.1-mac/maintenance-stage.png)

![維護完成後保留有效快取並更新本次核對時間](screenshots/2.2.1-mac/completed-receipt.png)

## Windows / Linux 2.2.0：內部模組與文件呼叫驗收

Windows及WSL2 Debian已安裝2.2.0，另提供Linux AppImage，保留既有Mac2.2.0安裝包。八類工具包隨軟體交付；Windows/Linux目前適用五類，安裝版全部1.0.0就緒，自訂外掛安裝入口與命令仍關閉。模型、頁面與執行環境共用能力登錄，壓縮前後統一核心計量並包含摘要包裝；保留Windows圖像環境狀態修正。既有2B模型完成真實請求，五類隨包MCP的35個工具清單一致，真實DOCX建立/讀取與Markdown匯出通過；模型請求和MCP呼叫分別驗收，不冒稱完整自主任務鏈。首次文件失敗定位到舊打包原始碼副本，最終兩平台採用2.2.0提交內文件實作重新建置。Rust435通過/36略過，兩項真實模組測試通過，TypeScript1638通過/2略過、介面卡14通過，兩平台DSH各53通過，完整Python45檔與額外安全7項、打包2項通過。Linux僅WSL2/Xvfb；Windows媒體生成、完整外部Harness8K任務與真實HTB邊界保留。本批CI限制與批准狀態見驗收記錄，下方Mac段落保留其獨立驗收範圍。

[Windows/Linux verification](VERIFICATION-2.2.0-WIN-LINUX.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

## Mac 2.2.0：內部模組化與上下文計量修正

2026-10-26已正式發布並完成本機安裝。作者明確批准本批原始碼CI付款／支出限制例外；本機檢查、簽章及實際安裝核對通過，不冒稱線上原始碼CI通過。

八類工具納入內部版本套件，模型後端、頁面與執行環境共用能力註冊；核心繼續管理工作、權限、上下文、技能、記憶及使用者資料。自訂外掛安裝仍不開放，既有執行環境的一鍵安裝與維護繼續可用。模組更新先校驗，工作占用時延後，失敗保留原實作。

「立即壓縮」前後統一使用核心計量，包含摘要包裝；保留原始訊息，恢復不重放已執行工具。下圖取自同源2.2.0真實功能驗收，已裁去控制列及無關會話，不代表安全靶場完整工作通過。

![2.2.0上下文壓縮與原文保留](screenshots/2.2.0-mac/context-compaction.png)

![2.2.0執行環境與診斷](screenshots/2.2.0-mac/runtime-center.png)

既有快取完成具代表性的對話、文件與多媒體實際呼叫；網頁、SSH、本機憑證VPN適配器獨立測試通過。三輪原生模型靶場工作最終逾時，尚無模型標記核驗、模型報告匯出及修復後模型複測；真實HTB未驗收。實驗材料僅留本機，不隨軟體散布。[安裝與發布核對](VERIFICATION-2.2.0-MAC.md)。本批僅更新Mac，Windows/Linux維持2.1.7；下方版本段落保留歷史狀態，目前下載以平台表為準。

## Windows / Linux 2.1.7：修正 Windows 圖像環境誤報

圖像生成安裝成功後仍顯示「部分安裝 · 待修復」，原因是狀態偵測漏查 Windows 的 Lib/site-packages。本版修正該路徑，保留 Linux/macOS 的目錄辨識；不重裝已就緒環境，不升級模型、CUDA 或驅動。Windows 安裝包已核對原生狀態：既有 Torch/Diffusers 顯示已安裝且不提供重複安裝。既有環境兩個圖像流水線與 Torchvision 可匯入、CUDA 可用；不以匯入成功冒稱真實出圖通過。Windows 與 WSL2 Debian 已安裝，Linux Debian/AppImage 已完成 WSL2+Xvfb 啟動與資源檢查，Mac 保留 2.1.6。目前原始碼 CI 付款/額度限制與本批發布狀態見驗收記錄；既有外部 Harness 8K 超窗問題仍保留。

[Verification](VERIFICATION-2.1.7-WIN-LINUX.md) · [Windows/Linux downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

## Windows / Linux 2.1.6 已發布

Windows及WSL2 Debian已升級安裝。新版包含執行環境管理、下載暫停/續傳及固定0.2.1-rc.3 DSH核心；保留Node22.23.3、模型與驅動。Windows原生環境中心渲染及既有PolyStrata35B的真實唯讀工具往返通過；兩平台各53項DSH回歸及舊會話不重放遷移通過。Windows Rust427通過/34略過，TypeScript1632通過/2略過、介面卡14通過，完整Python45檔及額外安全7項通過。三個安裝包更新簽章已驗證。作者已明確批准本批原始碼CI付款/額度限制例外，不冒稱線上原始碼CI通過。Linux僅WSL2/Xvfb驗收，完整外部Harness8K超限及圖片/工具任務邊界仍見已知問題。

[Windows/Linux verification](VERIFICATION-2.1.6-WIN-LINUX.md) · [Known issues](KNOWN-ISSUES-DSH-LOCAL-MODELS.md) · [Downloads](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)

下方Mac首次發布與舊Windows/Linux段落保留當時記錄，目前平台狀態以本節及下載表為準。

## Mac 2.1.6：更新 Harness 核心，修正重複安裝與移除提示

Mac 2.1.6 已正式發布並完成本機安裝；Windows/Linux 保留已發布的 2.1.3，由作者另行封裝。內嵌 DSH 從 0.2.0-rc.2 適配至官方目前候選版 **0.2.1-rc.3**，精確固定相依版本與鎖定檔。它隨方寸智匣更新，不修改獨立 Harness 用戶端、帳戶或既有模型設定。

這次修正「已經全部安裝，單獨勾選後卻還能安裝」的矛盾。在「設定 → 執行環境與診斷」，已就緒一般元件不再有個別安裝入口，勾選後也不會啟用批次安裝。缺少的元件仍可一鍵補齊；離線資料庫保留明確的「更新並校驗」。

![安裝版：已安裝項目不啟用安裝](screenshots/2.1.6-mac/installed-selection.png)

移除也會立即說明原因。只選 Python 而未選依賴它的環境時，原生提示會列出全部未選相依項，本輪實測為四項；程式不擅自代選或直接刪除。Docker 等系統程式仍先偵測本機：已有環境重用，離線時提供啟動，缺少才準備安裝。共用系統元件保留原版本，不提供移除。

![安裝版移除相依提示](screenshots/2.1.6-mac/uninstall-blocker.png)

核心更新的實際相容差異是技能外掛新增工作目錄服務。適配後只傳遞宿主已選目錄身分，工具仍回到方寸智匣的授權執行器。技能隨需讀取、完全關閉、中文增量摘要與舊會話恢復繼續保留。

安裝版使用既有 Splash 模型完成兩輪、一次唯讀安全能力查詢，實際讀回 phase=2、dockerInstalled=true，未掃描目標。之後按「立即壓縮」，持久記錄保留精簡中文摘要、可信使用者原文與真實回執，原始日誌保留。另以舊版產生的會話升級恢復，驗證工具只執行一次、不完整尾端記錄可恢復；隨包 Node 的 53 項核心回歸、1632 項 TypeScript 及 14 項適配器測試通過，另有 2 項略過。

![安裝版：工具呼叫與上下文壓縮](screenshots/2.1.6-mac/compaction-final.png)

建置包、DMG、更新封存與已安裝程式的 13,984 個檔案、權限及連結一致，應用程式與更新簽章通過，四處正式設定校驗值未變。本輪未下載模型，也未解除安裝環境模擬新機。原生按鈕、實際工具結果及壓縮終態均已讀回；臨時驗收會話與原始副本已移出正式資料庫，證據僅留本機。Mac 仍採本機簽章、未 Apple 公證；全新 Mac、Windows/Linux 與真實 HTB 不屬本輪實測。

![共用系統服務保留既有版本](screenshots/2.1.6-mac/system-services.png)

GitHub 原始碼說明檢查因帳戶付款／支出限制未啟動；作者已於 2026-10-25 明確批准本次 Mac 2.1.6 例外發布。本機檢查通過，不冒稱遠端 CI 通過。


[本輪驗收與限制](VERIFICATION-2.1.6-MAC.md)。


## Mac 2.1.5：統一準備新使用者相依環境與容器服務

Mac 2.1.5 已正式發布，完成封裝、安裝及本輪原生介面驗收；Windows/Linux 保留各自已發布的 2.1.3，由作者另行封裝。

新使用者打開「設定 → 執行環境與診斷」，按「一鍵安裝缺少元件」，核對清單再開始。程式先準備缺少的系統套件管理器、建置工具與容器服務，再準備相依環境。一項失敗就停止後續，修正後重新補齊；已就緒項目會略過。容器連線成功才標記就緒，已安裝但離線時提供啟動入口。

![2.1.5 安裝版執行環境管理](screenshots/2.1.5-mac/runtime-overview.png)

優先重用既有本機 Docker Desktop 或 Colima，保留預設連線、虛擬機資源與現有容器。系統共用元件不提供解除安裝；Python、FFmpeg、模型引擎及工具仍使用各自受管環境。Mac 缺少 Homebrew 時下載校驗官方套件，再交給系統安裝程式；首次條款、管理員授權及重新啟動仍需使用者確認。

![系統共用相依項目保留原版本](screenshots/2.1.5-mac/system-services.png)

下載可暫停並保留分片，恢復後手動繼續；解壓縮、pip 或容器步驟完成目前元件後才暫停後續。無快取顯示下載、有分片顯示續傳、完整封存顯示使用快取安裝；僅確認已安裝的受管元件提供移除，有快取才顯示清理。內建文件、網頁工具與 Harness 核心隨軟體更新，不再個別列出。

![篩選、批次選取與條件按鈕](screenshots/2.1.5-mac/filter-selection.png)

本輪安裝版核對五類元件、缺少項 0、三項系統依賴無移除按鈕、篩選、批次選取、安裝範圍確認與取消；取消後未執行安裝。建置、映像、更新封存與安裝應用程式的 12,995 項檔案及連結一致，應用與更新簽章通過；既有環境重用、官方套件下載/簽章/快取重用通過。無 Homebrew 全新 Mac、Windows/Linux 首次系統安裝尚待實裝，未移除既有環境模擬新機，亦未下載模型或停止容器。

![確認安裝範圍，取消不執行](screenshots/2.1.5-mac/install-confirmation.png)

Mac 沿用本機簽章，未 Apple 公證。GitHub 原始碼說明檢查因帳戶付款／支出限制未啟動，作者已明確批准本次 Mac 2.1.5 例外發布；本機通過不冒稱遠端 CI 通過。詳見[本輪驗收](VERIFICATION-2.1.5-MAC.md)及[新使用者相依步驟](SYSTEM_PREREQUISITES_2.1.5.md)。

[下載 Mac 2.2.1 安裝包（Apple Silicon DMG）](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg)


## 歷史候選紀錄：Mac 2.1.4 候選：一鍵補齊執行環境（待發布）

2026-10-25 候選修訂增加執行環境暫停、待辦恢復與明確繼續，Splash 暫停保留原權重分片；下載、斷點續傳、快取安裝、解除安裝及清理依實際狀態顯示。小檔案與背景任務使用實際位元組單位，暫停撤下舊速度。官方約 25 MB 封存檔已實測準確偏移續傳、完整校驗、離線重用與清理，未下載大型模型。見[用法及驗收邊界](DOWNLOAD_CONTROLS_2.1.4.md)。下圖為獨立互動預覽，安裝/移除明確模擬，清理後恢復下載按鈕。正式安裝包仍為 2.1.3。

![下載控制互動預覽](screenshots/2.1.4-runtime-download-clean-preview.png)

「設定 → 執行環境與診斷」僅列模型引擎、多媒體、安全工具、離線資料及系統服務五組，內建文件、網頁工具與 Harness 核心隨軟體更新，不再顯示維護列。點「一鍵安裝缺少元件」，確認相依清單後補齊，跳過已就緒內容；專用容器連線後重讀並重用既有映像與資料庫，失敗重試只處理仍缺少項目。保留單項安裝、更新與校驗。

只有確認已安裝受管元件顯示解除安裝；未安裝、部分、外部與離線未知狀態不可刪除，沒有可移除選取時不顯示批次刪除按鈕。固定封存支援斷流快取、範圍核對續傳及完整 SHA-256 校驗。系統相依套件在既有官方管理器支援範圍內一鍵準備，系統條款、管理員確認及重新啟動要求保留；已就緒服務不顯示多餘安裝說明。

![一鍵補齊與模型環境預覽](screenshots/2.1.4-runtime-models-oneclick-preview.jpg)

![未就緒安全工具僅顯示安裝入口](screenshots/2.1.4-runtime-security-oneclick-preview.jpg)

兩張為同一正式元件預覽，使用唯讀清單及明確模擬的變更。修訂包已安裝，12,995 項檔案及連結一致，簽章與映像檢查通過；系統原生擷取仍失敗，原生點選、完整容器準備及真實移除未列為通過。見[驗收邊界](VERIFICATION-2.1.4-MAC.md)及[環境管理說明](RUNTIME_CENTER.md)。保留模型權重、外部工具、會話、報告與虛擬機。Harness 核心仍為 0.2.0-rc.2。安裝包仍待發布；Windows/Linux 保留 2.1.3。

Windows/Linux 2.1.3 已公開發布：Windows修復版及WSL2 Debian已安裝，Debian/AppImage的資源、包內DSH、20秒啟動及53條DSH測試通過，三個安裝包更新簽章已驗證。作者已明確批准本批原始碼CI帳戶限制例外，不冒稱遠端CI通過。Linux裸機GPU與完整DSH圖片/工具任務未驗收，PolyStrata 35B的8K桌面超窗仍未解決。見[本批驗收與待解項目](VERIFICATION-2.1.3-WIN-LINUX.md)及[正式下載](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8)。下方先前本機候選與單平台初發段落保留歷史狀態，目前平台狀態以本節為準。

## Windows 本機修復與 DSH 接入邊界（2026-10-24）

接入頁頂部已補回「一鍵恢復接入」，可集中撤銷 Harness 完整接入及 Codex、Claude Code 的受管 MCP；各用戶端分別回報鎖定、衝突及無恢復點，保留原有設定。Windows 2.1.3 修復包已於本機安裝，公開下載狀態以下方分平台表為準。Linux 新包獨立建置及驗收，不沿用 Windows 結果。

使用者已確認 **Qwen3.8-2B-Distill Q4_K_M 在 DSH 的基本文字使用可用**。本機服務實際回報262144 token視窗，與匯出設定一致；不代表已驗證填滿後的速度、記憶體及長文品質，也不等於工具呼叫、多輪任務全部通過。目前2B端點不支援看圖；圖片理解、MCP圖片顯示與視覺模型接入須分別驗收。

**PolyStrata 35B 的完整 DSH 桌面請求在8K視窗仍會超限。** 截圖顯示系統提示約1.5K、工具定義約7.4K，兩項已超過8K，另一次請求輸入12728 token。只壓縮對話或降低輸出上限不足以解決固定開銷；需要按任務精簡工具，或另測較大視窗。這是上下文預算問題，不能據此判定顯示記憶體不足。先前介面卡短請求通過，只證明連線與模型路由，並非完整桌面代理驗收。

[待解問題與驗收邊界](https://github.com/HackerChi-Hub/localbrain-releases/blob/main/KNOWN-ISSUES-DSH-LOCAL-MODELS.md)。GitHub 原始碼 CI 仍受帳戶限制，本機檢查不冒稱線上通過。

<!-- windows-performance:start -->
## Windows 2.0.1：小視窗任務與執行速度

針對本地模型的8K上下文，工具說明按需載入，短片段不反覆摘要；壓縮檢查點附加真實工具回執的短記錄，協助模型辨識已完成步驟。一般請求不增加常駐提示，原始記錄保留，成果效果仍由使用者判斷。

2026-10-20，本機RTX 4070 Laptop 8GB顯示記憶體、32GB記憶體，PolyStrata執行Qwen3.6-35B-A3B UD Q3_K_M：最近日誌常見解碼速度約75～90 token/秒，包含思考，不等於畫面文字速度。以下為唯讀合成工具任務的單次耗時：

| 情境 | 舊版2.0.0 | 2.0.1（歷史樣本） |
| --- | --- | --- |
| 同輪雙工具讀取，未壓縮 | 8.38秒 | 7.91秒 |
| 依序讀取，含一次壓縮 | 未做同條件對照 | 19.70秒 |
| 失敗後壓縮、重試並結束，含兩次壓縮 | 未做同條件對照 | 31.66秒 |

這不是多輪效能基準；2.0.0也已包含部分最佳化，不能據此宣稱相對未最佳化版穩定加速6%。壓縮本身有耗時，最近一次摘要約5秒；減少重複執行可能節省整項任務時間，但尚未量化。五類真實模型回歸及47條引擎測試通過，不代表所有任務均能完成，也不是原12題重測。見[測試方法與限制](PERFORMANCE-2.0.1-WINDOWS.md)。

以上為2026-10-20的歷史測試樣本；目前安裝套件與更新清單以最新下載區為準。
<!-- windows-performance:end -->

<!-- evergreen:demos:start -->
## ▶ 使用示範

**本機模型啟動、長任務與實際交付**

| Bilibili | YouTube |
| :---: | :---: |
| [![B 站觀看](https://img.shields.io/badge/Bilibili-00a1d6?style=for-the-badge&logo=bilibili&logoColor=white)](https://www.bilibili.com/video/BV11Xab6GEjy/) | [![YouTube 觀看](https://img.shields.io/badge/YouTube-ff0033?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=A6nRwKU8fao) |

影片示範的是拍攝時的版本；安裝套件與目前功能以本頁正式發行資訊為準。影片以中文講解。
<!-- evergreen:demos:end -->

## 最新下載 · Windows 2.5.8 · Mac 2.5.8 · Linux 2.5.8

以下 2.1.3 為歷史工具接入驗收紀錄。

Mac 2.1.3 恢復 Codex、Claude Code 的 MCP 一鍵工具接入，保留 DeepSeek Harness，不恢復 OpenCode。進入「集成」，按用戶端複製、寫入或個別撤銷；僅操作方寸智匣工具，保留模型、提供方、其他 MCP 與專案設定。設定預設收起，寫入後新會話生效；桌面用戶端執行時要求先結束工作再退出，不自動關閉用戶端。

已完成本機安裝、12,995 個檔案及連結一致性、簽章檢查與更新套件獨立驗章，安裝版 MCP 自檢 26/26。Codex 實際呼叫文件工具通過；Claude Code 因登入憑證已撤銷，依作者要求停測，不列為實際呼叫通過。Mac 為臨時簽章、未 Apple 公證。GitHub 說明同步作業因帳戶限制未啟動，作者明確授權本次 Mac 例外發布，本機通過不冒稱線上 CI 通過。[本輪驗收與限制](VERIFICATION-2.1.3-MAC.md)。Windows/Linux 保留 2.1.2 及原有驗收。

以下 Mac 2.1.2 段落保留當時修正與驗收紀錄。

Mac 2.1.2 已正式發布：修正唯讀程式資源引起的 MCP 安裝失敗，改為向受管 Python 環境註冊並驗證資源路徑；每輪結束僅顯示「贊助開發」文字，點擊才展開 QR 碼。網路安全名單佔用全寬，連線與工具預設收起；按目標及連線類型顯示表單，不再宣稱已支援 HTB。接入僅保留 DeepSeek Harness，另修正短任務耗時顯示無窮倍數。已完成本輪本機回歸、安裝版針對性驗收，以及 12,995 個檔案與連結的一致性核對。GitHub 檢查因帳戶付款／支出限制未啟動，作者明確授權本次僅 Mac 例外發布，不將本機通過冒稱線上 CI 通過。Windows/Linux 已补齐 2.1.2，详见下方验收。真實 HTB 閉環、原生安全執行批准及含待辦操作的重啟復原仍未驗收。[驗收紀錄與限制](VERIFICATION-2.1.2-MAC.md)。

Mac 1.9.9修復下載終態及Sushi啟動錯誤提示，包括狀態重新整理遮蔽記憶體原因的問題。最終安裝版已驗證真實預檢拒絕、恢復32K後完整常駐載入與中文回應；同權重常駐／32 GiB精確SSD分別駐留44.20／31.21 GiB。模式手動選擇，儲存並重啟生效，不自動降級。見[最終安裝與實測範圍](VERIFICATION-1.9.9-MAC.md)。下方1.9.8段落保留當時驗收邊界。




2.0.8新增模型設定路徑驗證修復與網頁CTF基礎。網頁傳輸6項在Windows/Linux通過，但正式隔離瀏覽器、原生批准及真實模型CTF完整鏈路仍未驗收；須本平台隔離驗證通過才能執行。[機制與限制](SECURITY-WEB-CTF.md)。


Windows/Linux 2.1.2 已補齊唯讀資源註冊修正與本版介面改進。Windows 原生真實模型聊天、檔案寫入及壓縮續答通過，已安裝且設定雜湊未變；Linux Debian/AppImage 的套件內宿主、資源及 WSL2 啟動檢查通過，Debian 已安裝。Linux 裸機/GPU及真實 HTB 未驗收，特殊引擎不隨應用程式隱式升級。 [2.1.2 verification](VERIFICATION-2.1.2-WIN-LINUX.md).

作者已批准本批 Windows/Linux 2.1.2 例外發布。GitHub 原始碼檢查因帳戶付款／額度限制未啟動，本機通過不冒充線上CI通過。

| 平台 | 安裝包與狀態 |
| --- | --- |
| Apple Silicon Mac 2.5.8 | [DMG](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_aarch64.dmg) · 本機建置簽章通過。臨時簽章，未經 Apple 公證。 |
| Windows x64 | [Installer](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_x64-setup.exe) · 2.5.8 · CI 靜默安裝與 `/health` 啟動驗證通過。 |
| Linux x64 | [Debian](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.deb) · [AppImage](https://github.com/HackerChi-Hub/localbrain-releases/releases/download/v2.5.8/LocalBrain_2.5.8_amd64.AppImage) · 2.5.8 · Ubuntu 桌面環境安裝及 `/health` 啟動驗證通過。 |

[發行說明](https://github.com/HackerChi-Hub/localbrain-releases/releases/tag/v2.5.8) · [SHA-256 校驗檔](SHA256SUMS-2.5.8.txt) · [建置紀錄](BUILD-2.5.8.json)

Mac 拖入「應用程式」；Debian 或 Ubuntu 可執行 `sudo apt install ./LocalBrain_2.5.8_amd64.deb`。

以下Windows 2.0.1及更早段落保留發布時的歷史狀態；目前平台版本以上方下載表為準。

本次更新 **Windows 2.0.1**：壓縮檢查點附加最近3筆程式原始回執短記錄，協助辨識已完成操作；一般請求不增加常駐提示。有效壓縮後，僅完整輸出額度仍可容納時才越過提前整理目標。真實模型故障注入、明確重做、失敗重試、批次呼叫及最終套件聊天/連網回歸通過，本機已安裝。摘要仍有損。見[驗收及限制](VERIFICATION-2.0.1.md)。Mac保留1.9.9，Linux既有套件不變。

以下為 1.9.1 的歷史驗收說明： 本輪上下文整理、技能與記憶的行為、實測與限制見 [1.9.1 驗收記錄](VERIFICATION-1.9.1.md)。原文與摘要分開保存，還原不重新執行已完成工具；摘要仍有損，可能遺漏事實。歷史媒體實測見 [1.8.0 驗收記錄](VERIFICATION-1.8.0.md)，保留其語音、編輯、音樂與實驗影片的問題說明。Windows、Linux Debian 已於 2026-10-17 從同一主分支提交補齊 1.9.1，啟用原生工具引擎。Windows 套件結構與更新簽章通過；Linux 完成 WSL 安裝及 20 秒啟動檢查。完整介面、模型與自動／手動摘要互動尚未於兩平台實機驗收；Linux 須手動安裝 Debian 包，AppImage 自動更新保留 1.7.2。GitHub帳戶付款或支出限制使遠端作業未啟動，本機檢查不冒充遠端CI通過。

Mac 1.9.8 新增可選受管Sushi1.2.4：設定顯式安裝約71MB獨立環境，發現頁下載或掛載Qwen3.8 Flash Next 2.6位專用包。預設32K與完整常駐，可手動設定精確SSD預算；不依賴Homebrew，啟動不更新引擎、不改系統代理與GPU記憶體限制。架構、分片及真實載入狀態檢查後才顯示可用。本輪未重新下載125B權重，不把環境安裝與跨域測試當作完整生成、速度或工具生成驗收。見[使用說明](SUSHI_RUNTIME.md)與[Mac驗收邊界](VERIFICATION-1.9.8-MAC-SUSHI.md)。Windows1.9.8既有修復及驗收保留，Linux發行不變。

## 安全能力與限制（2.0.7）

- 能做什麼：在你明確授權的目標上，本地模型獨立完成連接/回應標頭檢查、網頁暴露規則檢測、服務識別、注入探測、TLS稽核、目錄發現與自寫PoC驗證，並匯出逐位元組可校驗的檢查報告。
- 授權約束：逐目標明確授權（單一位址、最多8個連接埠、1–60分鐘、內網單獨確認）；模型不能建/擴授權，工具執行逐次原生確認，退出應用授權即失效。
- 破壞力接近零：每任務零路由內部網路，唯一出口是鎖定授權連接埠的代理；容器降權唯讀無掛載；破壞性類別一律拒絕；改狀態腳本二次確認。
- 不具備：漏洞利用框架、反向shell、提權、內網橫向、完整CTF/HTB攻堅；需要VPN隧道的目標不可達；Windows/Linux隔離未實測、同樣預設禁用。
- 法律邊界在你：掃描任何不屬於自己的系統須先獲書面授權。

全文：[安全能力與限制說明](SECURITY-CAPABILITIES.md)


<!-- evergreen:screenshots:start -->
## 實際介面

沿用倉庫已公開的 1.4.6 版 macOS 簡體中文截圖，展示模型管理與工具接入；不是最新版截圖，模型與記憶體數字僅代表拍攝時狀態。

![方寸智匣本機模型工作台，歷史版本 1.4.6](screenshots/zh-CN/home.png)

![方寸智匣本機工具與 AI 客戶端接入，歷史版本 1.4.6](screenshots/zh-CN/integrations.png)
<!-- evergreen:screenshots:end -->

## 2.1.3 安裝版工具接入

三個用戶端個別管理工具，範例預設收起；MCP 自檢驗證協定及工具發現，不代表每個媒體模型都已完成生成實測。截圖取自最終安裝版，僅裁除系統自動操作控制列，原圖留存本機；介面為簡體中文。

![2.1.3 安裝版三用戶端工具接入](screenshots/2.1.3-mac/mcp-clients.png)

![2.1.3 安裝版 MCP 協定與工具發現自檢 26/26](screenshots/2.1.3-mac/mcp-selfcheck.png)

## 2.1.2 安裝版網路安全頁面

名單佔用全寬，下方「連線與工具」預設收起；截圖來自最終安裝版，未新增測試目標，不代表真實 HTB 已連通。

![2.1.2 安裝版全寬名單與按需連線工具](screenshots/2.1.2-mac/security-workbench.png)


## 1.8.0 實際對話與下載頁

以下為本機安裝版實拍，頂部控制列已裁除；原始執行記錄保留。下載頁沿用同輪Wuli安裝驗收截圖，對話為本輪媒體實測。

![1.8.0 實際對話與下載頁](screenshots/1.8.0-media-chat.png)

![Wuli MiniMax-H3-Turbo](screenshots/1.8.0-wuli-download.png)

<!-- evergreen:capabilities:start -->
## 功能和操作

本機模型下載、匯入與啟停；串流對話、附件、思考控制、硬體感知上下文預算與工作恢復；授權檔案、專案測試、文件及網頁工具；媒體工作台、MCP、本機模型介面、儲存管理與三語介面。媒體控制依模型，不保證所有模型支援笑聲、精確停頓或多參考圖。

1. 啟動支援工具的模型，進入設定的網路安全入口。
2. 選擇內建練習靶場、自己的主機或服務、自己的容器。
3. 選擇目標及模型檢查／直接檢查，核對範圍並確認。
4. 自動準備環境，模型以原生批准呼叫工具並讀取證據；維護預設摺疊。

只檢查自己擁有或明確獲授權目標。主機授權綁定實際位址與埠，不擴大至其他目標；覆蓋連接與回應標頭、網頁暴露規則、服務識別、注入探測、TLS稽核、目錄發現與授權自寫腳本，不是無限制漏洞掃描或自動利用平台。工作目錄限制不是系統沙箱，鏡像審計不等於執行中應用的完整評估。

## 平台與隱私

Mac支援已整合MLX、Metal llama.cpp、Splash與Prism；Windows使用適配llama.cpp/Prism，不支援MLX/Splash。Linux近期新增預覽，受管llama.cpp/Prism下載未完整接入，不支援MLX/Splash。建置成功不替代實機驗收。

本機推論不要求對話傳雲端；下載、依賴、更新、網頁與外部服務仍可能聯網。應用不捆綁模型權重，模型授權各自獨立。
<!-- evergreen:capabilities:end -->

## SHA-256

| 檔案 | 散列 |
| --- | --- |
| Mac DMG | `47723f13f004cc70ad7ae02845ad9658f8dde6c581997bc19ded08b4bb1e276e` |
| Windows安裝程式 | `d042d18f032977621fd3cd5f76744c2eba3ac8d262b0124c86b35d033487622d` |
| Linux AppImage | `44dbbd26df8e01992c009af4dec18f370335914d326489bbd2997015029b3f3f` |
| Linux Debian包 | `1bb92c05fa35d28427a6ec4605f9866b4bfea2a5442f1d5bd9906e757bce619a` |

本倉提供安裝包與說明，不是開發原始碼目錄。專有軟體，© HyphenTech · 黑粉科技。

<!-- evergreen:use-cases:start -->
## 常見問題

**本機 AI 可以不把對話傳到雲端嗎？** 本機推理可以留在電腦上；下載、更新、網頁工具與外部服務仍可能連網。

**任何模型都能處理檔案和辦公任務嗎？** 不是。請選擇支援所需工具的模型，檢查執行回執與產出的檔案；模型說「完成」不能代替結果驗證。

**所有平台功能相同嗎？** 不是。請參考上方平台差異和發行驗收狀態，Linux 仍為預覽支援。

**怎樣和其他黑粉科技軟體搭配？** 方寸智匣執行本機模型，黑粉盒子管理平台 API，光影詞庫用影視學英語，黑粉錄屏錄製與剪輯教學。
<!-- evergreen:use-cases:end -->

<!-- evergreen:discovery:start -->
## 更多黑粉科技自製軟體

本機模型：[方寸智匣](https://github.com/HackerChi-Hub/localbrain-releases)。錄製教學：[黑粉錄屏](https://github.com/HackerChi-Hub/HyphenScreen-Releases)。影視英語：[光影詞庫](https://github.com/HackerChi-Hub/screenlex-download)。介面發現與路由：[黑粉盒子](https://github.com/HackerChi-Hub/hyphenbox-release)。分享倉庫首頁，讓朋友按系統選擇最新安裝包。
<!-- evergreen:discovery:end -->
