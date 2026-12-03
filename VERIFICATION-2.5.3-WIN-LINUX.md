# LocalBrain 2.5.3 · Windows / Linux

外部导入的单文件 Inkling GGUF 缺少 DSpark 草稿时可直接启动。受管模型包仍检查必要文件，未完成的草稿也会提示补齐。

- Windows x64 完成覆盖安装。受管 Inkling Q2 通过 CUDA 工具往返，只有主权重的外部 Inkling Q2 通过启动和问答。
- Linux amd64 的 Debian 与 AppImage 在 WSL2 Ubuntu 22.04 通过启动检查，包内 DSH 宿主也通过。Linux 裸机 GPU 和新模型推理待实测。
- Windows 的 Inkling 定向 Rust 测试 3 项通过。TypeScript 三组通过 1,732 项，跳过 2 项。DSH 60 项通过。
- 源码提交 98286a3 的 GitHub README 同步检查通过。Apple Silicon 继续使用已发布的 Mac 2.5.3 安装包。

安装包附 Tauri 更新器签名。构建来源和三个安装包的哈希见 BUILD 与 SHA256SUMS。
