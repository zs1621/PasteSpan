# PasteSpan · 跨贴

[English](README.md) | **简体中文**

在一台设备复制，在另一台设备粘贴。也可以只在本机搜索和管理以前复制的文字。

PasteSpan 是一款面向 Windows、macOS 和 Android 的剪贴板历史与端到端加密文本同步工具，客户端闭源。剪贴板内容只在本机历史中明文保存；设备配对后通过 Noise XX 加密同步，中继只转发加密帧，不保存剪贴板内容。

## 当前进度

- **macOS（Apple Silicon）**：0.1.0 Beta 1 预发布已发布（[v0.1.0-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/v0.1.0-beta.1)），提供菜单栏应用、纯文本历史搜索/过滤/置顶/删除、焦点恢复回贴、Keychain 保存身份密钥、多设备配对与全局快捷键。
- **Windows 10/11 x64**：0.1.0 Beta 2 预发布已发布（[windows-v0.1.0-beta.2](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2)），提供解压即用的便携版（未做代码签名）、系统托盘、全局快捷键、剪贴板文本历史与可选的 PNG 图片历史/缩略图及图片同步（默认关闭）、筛选、配对链接/TOML 导入、v2 多设备加密同步、KeyMismatch 自助恢复与 DPAPI 保存身份密钥。
- **Android**：0.2.1 Beta 预发布已发布（[android-v0.2.1-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1)），提供本机历史与搜索过滤、纯文本加密同步、配对链接/二维码导入、KeyMismatch 自助恢复，以及可选实验性 ADB 后台监听（需电脑启动辅助进程，手机重启后需重新启动）。
- **中继**：独立 MIT 开源项目 [PasteSpanRelay](https://github.com/zs1621/PasteSpanRelay)，支持自部署管理台、Docker Compose + Caddy 自动 HTTPS，以及 v1/v2 多设备配对。预构建 Docker 镜像（GHCR 多架构与归档）、Linux/macOS 二进制以及 EC2 / 阿里云 ECS / Kubernetes Helm 一键部署模板已发布：[PasteSpan Relay 0.2.0 自部署服务端](https://github.com/zs1621/PasteSpan/releases/tag/relay-v0.2.0)。配对流程见[三步配对指南](https://github.com/zs1621/PasteSpanRelay/blob/main/docs/PAIRING.md)。

客户端仍在测试阶段：macOS Apple Silicon 0.1.0 Beta 1、Windows 10/11 x64 0.1.0 Beta 2 与 Android 0.2.1 Beta 预发布已可从 [Releases](https://github.com/zs1621/PasteSpan/releases) 下载；Intel Mac 与 iOS 客户端尚未在公开仓库发布安装包。本仓库提供产品说明、macOS/Windows/Android 下载及问题反馈入口。

## 下载与安装（macOS 测试版）

1. 从 [v0.1.0-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/v0.1.0-beta.1) 下载 `PasteSpan-0.1.0-beta.1-macos-arm64.zip` 和 `SHA256SUMS.txt`，放在同一目录运行 `shasum -a 256 -c SHA256SUMS.txt`，确认显示 `OK`。
2. 解压后将 `PasteSpan.app` 拖入「应用程序」。
3. 本测试版仅做本机 ad-hoc 签名，**未经 Apple 公证**，macOS Gatekeeper 可能阻止打开。请确认来源并校验后，在「系统设置 → 隐私与安全性」允许打开，或右键应用选择「打开」。请仅从本仓库 Releases 下载；参阅 [Apple 安全说明](https://support.apple.com/zh-cn/102445)。
4. 首次使用按需授予辅助功能权限；未授权时选择历史记录后会留在剪贴板，请手动按 Command + V。

当前公开测试版提供 macOS Apple Silicon（arm64）、Windows 10/11 x64 与 Android 版本；macOS 与 Android 仅同步 UTF-8 纯文本，Windows 另支持需手动开启的 PNG 图片历史与同步（默认关闭）。历史默认保留 10,000 条、最长 90 天（置顶条目不受清理影响），macOS 与 Windows 可在 `settings.json` 调整。

## 下载与安装（Windows 测试版）

1. 从 [windows-v0.1.0-beta.2](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2) 下载 `PasteSpan-windows-0.1.0-beta.2-x64-portable.zip` 和 `SHA256SUMS.txt`，放在同一目录运行 `shasum -a 256 -c SHA256SUMS.txt`（Linux/WSL 可用 `sha256sum -c`，PowerShell 可用 `Get-FileHash`），确认显示 `OK`。
2. 解压到任意可写目录（如 `D:\Tools\PasteSpan\`），得到顶层 `PasteSpan` 文件夹，直接运行其中的 `pastespan.exe`。要求 Windows 10/11 x64，便携版无需安装、服务或注册表项；包内另含 `使用说明.txt`、`VERSION.txt`、`README.md`、`LICENSE.txt` 与 `examples/` 局域网直连配置模板（仅占位值，使用前替换）。
3. 本测试版 exe **未做 Authenticode 代码签名**，且未内嵌 Windows 文件版本资源（版本见 `VERSION.txt`、Release 标题与标签）；首次运行可能被 Microsoft Defender SmartScreen 拦截，确认来源并校验 SHA-256 后点击「更多信息 → 仍要运行」。请仅从本仓库 Releases 下载并核验校验和。
4. 启动后默认驻留系统托盘，按 **Ctrl+`（反引号）** 或点击托盘菜单打开历史；托盘菜单可暂停/继续同步或退出。应用为单实例，重复启动会直接退出。
5. 图片同步默认关闭；可在历史窗口点击 **图片同步** 按钮开启（仅 PNG；单图 ≤4 MiB、边长 ≤8192 px、总像素 ≤1600 万；配额默认 500 MB）。图片行显示缩略图，**全部 / 文本 / 图片 / 置顶** 筛选按钮可与搜索框组合；自由文本搜索只匹配文本行，图片不做 OCR 搜索。
6. 数据目录优先为 exe 旁的 `PasteSpanData`（可用 `PASTESPAN_DATA_DIR` 覆盖），不可写时自动回退到 `%LOCALAPPDATA%\PasteSpan`，窗口底部显示实际数据目录。本发布包不内嵌任何配对文件、设备令牌或私钥。可在历史窗口点击 **导入配对** 粘贴 `pastespan://pair?...` 配对链接或 TOML 文本，或用 `--pair-link "<链接>"` 启动，或将 `pairing.toml` 放入 `PasteSpanData\pairing.toml`（或用 `--config` 指定）；配对链接与配对文件含设备令牌，请勿分享。
7. exe 尚未在真实 Windows 机器上完成 GUI/剪贴板/热键/托盘/DPAPI/回贴/图片的人工验收；本版经 CI 构建与 headless 测试，详见 [Release 说明](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2)。

## 下载与安装（Android 测试版）

1. 从 [android-v0.2.1-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1) 下载 `PasteSpan-android-0.2.1-beta.1.apk` 和 `SHA256SUMS.txt`，放在同一目录运行 `shasum -a 256 -c SHA256SUMS.txt`，确认显示 `OK`。
2. 将 APK 复制到 Android 设备，在文件管理器中按提示允许「安装未知应用」后安装。要求 Android 8.0（API 26）及以上；当前未上架 Google Play 等应用商店，请仅从本仓库 Releases 下载。包名 `io.github.zs1621.pastespan`，版本 0.2.1（versionCode 3）。
3. 本发布包**不内嵌任何配对文件或令牌**，首次使用需自行配对：先在自部署的 [PasteSpan Relay 0.2.0](https://github.com/zs1621/PasteSpan/releases/tag/relay-v0.2.0) 管理台创建房间，取得本机设备的 `pairing.toml` 或 `pastespan://pair?...` 配对链接/二维码，再在应用内点击 **导入配对** 粘贴，或直接打开配对链接。配对文件含房间与设备令牌，请勿分享。
4. 发布 APK 由 CI 构建并使用固定 release 证书签名（证书 SHA-256：`0e88d3fb8c05dd12d833de7bbf6a67b5dbf1febf6cf10bd5e910ae5f80ad70cf`）；发布包尚未在真机/模拟器上完成安装与交互验收，详见 [Release 说明](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1)。

## 使用说明

- 桌面端按 **Control + 反引号（`）** 打开或隐藏剪贴板历史。用方向键选择记录，按 Enter 回贴，按 Esc 收起；`Ctrl+P`（macOS 为 `Cmd+P`）置顶/取消置顶，`Delete` 删除选中项，`Ctrl/Cmd+1…9` 快速粘贴对应可见行。历史列表在独立滚动区域内滚动，不遮挡底部状态行。
- macOS 自动回贴需要在「系统设置 → 隐私与安全性 → 辅助功能」允许 PasteSpan；Windows 回贴会先校验原窗口焦点与模拟按键注入，原窗口已关闭、焦点未恢复、目标窗口权限更高或系统阻止输入时，会将文本留在剪贴板并提示手动按 `Ctrl+V` 粘贴。
- 搜索支持 Unicode，并可按来源应用、设备、置顶状态过滤。历史可置顶、删除或清空。Windows 托盘菜单可暂停/继续同步或退出。
- Android 版在搜索框输入关键词或 `type:text`、`app:<子串>`、`device:<子串>`、`is:pinned` 过滤历史；点击记录复制，长按可置顶/取消置顶，顶部操作条提供 **发送剪贴板**、清空历史与暂停/继续同步。受 Android 10+ 系统限制，应用在后台无法主动读取剪贴板，仅在 PasteSpan 位于前台或恢复前台时自动采集，也可通过其他应用的系统「分享」或 **发送剪贴板** 手动发送；远端收到的文本仍会在后台写入剪贴板与历史。

## 配对与同步

- 未配对时仅在本机记录，不联网也能使用历史搜索和粘贴。
- 支持自部署中继和局域网直连；推荐使用自部署中继配合 HTTPS/WSS。
- Windows 便携版与 macOS 版不内嵌配对配置：请通过中继管理台生成本机设备配对。Windows 可将 `pairing.toml` 放到 `PasteSpanData\pairing.toml`（或用 `--config` 指定），也可在历史窗口点击 **导入配对** 粘贴 `pastespan://pair?...` 配对链接或 TOML 文本（或使用 `--pair-link "<链接>"`）；macOS 将 `pairing.toml` 放到 `~/Library/Application Support/PasteSpan/pairing.toml` 后重启。配对链接与配对文件含设备令牌，请勿分享。Windows 与 macOS 均显示各对端状态（已确认、待确认、握手中、离线、公钥不匹配），v2 模式即使暂无在线对端也会显示「relay 已连接」。
- Android 版不内嵌配对配置，必须在应用内自行导入配对 TOML 或 `pastespan://pair?...` 配对链接/二维码。
- v2 配对支持 2–32 台设备。首次配对时，两台设备会显示相同的 16 位核对码；请通过可信渠道核对一致，再在两端分别确认。确认后会固定对端公钥，重连时自动校验；发现公钥变化会阻止该设备同步并提示 `KeyMismatch`，可在历史窗口或 Android 端对应操作中选择「解除旧公钥并重新配对」后重新核对。同一房间重新导入配对（含令牌轮换）会保留仍在对端名单中的公钥，切换房间才清除旧公钥。
- 中继不提供离线消息存储：接收设备离线时消息不会排队。没有明文回退，配对文件、令牌和设备私钥不要分享给他人。
- 处理密码、验证码等敏感内容前请暂停同步；系统敏感标记和来源过滤不能识别所有隐私内容。

## 数据与隐私

- 本地历史以明文形式存储在各设备的数据目录中；默认保留最近 10,000 条、最长 90 天（置顶条目豁免清理），复制敏感内容前请暂停记录；桌面端需要保护本机账户和设备安全。
- 本机设备私钥和对端公钥固定记录由系统密钥存储保护：macOS 使用 Keychain，Windows 使用 DPAPI（绑定当前 Windows 用户，换用户或换机器后无法直接沿用），Android 使用 Android Keystore（AES-256-GCM）。Windows 的 `history.sqlite3`、`settings.json` 与 `pairing.toml`（含本机访问令牌）位于 `PasteSpanData` 或回退目录 `%LOCALAPPDATA%\PasteSpan`，为本地明文；Android 的 SQLite 历史与配对文件位于应用私有目录，明文保存。
- 中继只做二进制 WebSocket 透明转发，不记录剪贴板载荷或访问令牌；卡住的连接、超长帧和异常频率会被限流或关闭。
- macOS 与 Android 当前仅同步纯文本（UTF-8）；Windows 同步文本，并在显式开启后支持 PNG 图片（单图 ≤4 MiB、边长 ≤8192 px、总像素 ≤1600 万；不做 OCR 搜索；不离线排队）。文件、富文本及其他格式暂不支持；图片与缩略图文件与历史一样在本机明文保存。

## 反馈

请在 [Issues](https://github.com/zs1621/PasteSpan/issues) 提供操作系统版本、设备型号、应用版本和复现步骤；Android 反馈请注明设备型号、Android 版本与版本号 0.2.1，Windows 反馈请注明 Windows 版本与版本号 0.1.0 Beta 2。

请勿上传剪贴板原文、配对文件、访问令牌、本地历史数据库或设备密钥文件（Windows 包括 `identity.dpapi`、`peer_pin.dpapi` 与 `history.sqlite3`）。如涉及同步连接问题，提供错误提示和大致发生时间即可。
