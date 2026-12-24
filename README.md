# PasteSpan

**English** | [简体中文](README.zh-CN.md)

Copy on one device, paste on another. You can also search and manage previously copied text locally.

PasteSpan is a clipboard history and end-to-end encrypted text sync tool for Windows, macOS, and Android. The clients are closed source. Clipboard content is stored in plaintext only in the local history on each device; paired devices sync through Noise XX encryption, and the relay only forwards encrypted frames without storing clipboard content.

## Current status

- **macOS (Apple Silicon)**: 0.1.0 Beta 1 prerelease is available ([v0.1.0-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/v0.1.0-beta.1)). It provides a menu bar app, plain-text history search/filter/pin/delete, focus restoration to paste back, Keychain storage for identity keys, multi-device pairing, and global shortcuts.
- **Windows 10/11 x64**: 0.1.0 Beta 2 prerelease is available ([windows-v0.1.0-beta.2](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2)). It provides an extract-and-run portable build (not code-signed), a system tray, a global shortcut, clipboard text history plus opt-in PNG image history/thumbnails and image sync (off by default), filters, pairing link/TOML import, v2 multi-device encrypted sync, KeyMismatch self-service recovery, and DPAPI storage for identity keys.
- **Android**: 0.2.1 Beta prerelease is available ([android-v0.2.1-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1)). It provides local history and search/filter, plain-text encrypted sync, pairing link/QR code import, KeyMismatch self-service recovery, and an optional experimental ADB background listener (requires a helper process started on a computer; it must be restarted after the phone reboots).
- **Relay**: standalone MIT-licensed open-source project [PasteSpanRelay](https://github.com/zs1621/PasteSpanRelay), supporting a self-hosted admin console, Docker Compose + Caddy automatic HTTPS, and v1/v2 multi-device pairing. Prebuilt Docker images (multi-arch GHCR and archives), Linux/macOS binaries, and one-click EC2 / Aliyun ECS / Kubernetes Helm deployment templates have been released: [PasteSpan Relay 0.2.0 self-hosted server](https://github.com/zs1621/PasteSpan/releases/tag/relay-v0.2.0). For the pairing flow, see the [three-step pairing guide](https://github.com/zs1621/PasteSpanRelay/blob/main/docs/PAIRING.md) (currently in Chinese).

Clients are still in testing: macOS Apple Silicon 0.1.0 Beta 1, Windows 10/11 x64 0.1.0 Beta 2, and Android 0.2.1 Beta prereleases are available from [Releases](https://github.com/zs1621/PasteSpan/releases); Intel Mac and iOS clients do not yet have installers published in this public repository. This repository provides the product overview, macOS/Windows/Android downloads, and an issue tracker.

## Download and install (macOS beta)

1. Download `PasteSpan-0.1.0-beta.1-macos-arm64.zip` and `SHA256SUMS.txt` from [v0.1.0-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/v0.1.0-beta.1). Place them in the same directory and run `shasum -a 256 -c SHA256SUMS.txt`; confirm it reports `OK`.
2. Unzip the archive and drag `PasteSpan.app` into Applications.
3. This beta is only ad-hoc signed locally and is **not notarized by Apple**, so macOS Gatekeeper may block it from opening. After confirming the source and verifying the checksum, allow it to open in "System Settings → Privacy & Security", or right-click the app and choose "Open". Download only from this repository's Releases; see [Apple's security documentation](https://support.apple.com/zh-cn/102445).
4. On first use, grant Accessibility permission as needed; without it, selecting a history entry leaves it on the clipboard—press Command + V manually.

The current public beta provides macOS Apple Silicon (arm64), Windows 10/11 x64, and Android versions. macOS and Android sync UTF-8 plain text only; Windows also supports opt-in PNG image history and sync (disabled by default). History retains 10,000 entries for up to 90 days by default (pinned entries are exempt from cleanup); on macOS and Windows these limits can be adjusted in `settings.json`.

## Download and install (Windows beta)

1. Download `PasteSpan-windows-0.1.0-beta.2-x64-portable.zip` and `SHA256SUMS.txt` from [windows-v0.1.0-beta.2](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2). Place them in the same directory and run `shasum -a 256 -c SHA256SUMS.txt` (on Linux/WSL use `sha256sum -c`; in PowerShell use `Get-FileHash`); confirm it reports `OK`.
2. Extract to any writable directory (for example `D:\Tools\PasteSpan\`); you will get a top-level `PasteSpan` folder. Run `pastespan.exe` from it. Requires Windows 10/11 x64. The portable build needs no installation, service, or registry entries. The package also includes `使用说明.txt` (usage notes), `VERSION.txt`, `README.md`, `LICENSE.txt`, and the `examples/` LAN direct-connect configuration templates (placeholder values only; replace before use).
3. This beta exe is **not Authenticode code-signed** and does not embed Windows file version resources (see `VERSION.txt`, the Release title, and the tag for the version). On first run, Microsoft Defender SmartScreen may block it; after confirming the source and verifying the SHA-256 checksum, click "More info → Run anyway". Download only from this repository's Releases and verify the checksum.
4. After launch, the app stays in the system tray by default. Press **Ctrl+` (backtick)** or click the tray menu to open history; the tray menu can pause/resume sync or quit. The app is single-instance; launching it again exits immediately.
5. Image sync is off by default; enable it with the **图片同步** button in the history window (PNG only; 4 MiB / 8192 px side / 16 MP per image; 500 MB quota by default). Image rows show thumbnails, and the **全部 / 文本 / 图片 / 置顶** filter chips combine with search; free-text search matches text rows only and images are not OCR-searched.
6. The data directory prefers `PasteSpanData` next to the exe (override with `PASTESPAN_DATA_DIR`), and falls back to `%LOCALAPPDATA%\PasteSpan` if that is not writable; the bottom of the window shows the actual data directory. This release package does not embed any pairing file, device token, or private key. Click **导入配对** in the history window to paste a `pastespan://pair?...` pairing link or TOML text, launch with `--pair-link "<link>"`, or put `pairing.toml` in `PasteSpanData\pairing.toml` (or specify it with `--config`). Pairing links and files contain device tokens; never share them.
7. The exe has not yet completed manual acceptance testing of GUI/clipboard/hotkey/tray/DPAPI/paste-back/images on a real Windows machine; this build was built and headless-tested in CI. See the [Release notes](https://github.com/zs1621/PasteSpan/releases/tag/windows-v0.1.0-beta.2) for details.

## Download and install (Android beta)

1. Download `PasteSpan-android-0.2.1-beta.1.apk` and `SHA256SUMS.txt` from [android-v0.2.1-beta.1](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1). Place them in the same directory and run `shasum -a 256 -c SHA256SUMS.txt`; confirm it reports `OK`.
2. Copy the APK to your Android device, allow "Install unknown apps" in the file manager when prompted, and install it. Requires Android 8.0 (API 26) or later; it is not currently listed on Google Play or other app stores, so download only from this repository's Releases. Package name `io.github.zs1621.pastespan`, version 0.2.1 (versionCode 3).
3. This release package **does not embed any pairing file or token**; you need to pair it yourself on first use: first create a room in the admin console of your self-hosted [PasteSpan Relay 0.2.0](https://github.com/zs1621/PasteSpan/releases/tag/relay-v0.2.0), obtain this device's `pairing.toml` or `pastespan://pair?...` pairing link/QR code, then tap **导入配对** (Import pairing) in the app and paste it, or open the pairing link directly. Pairing files contain room and device tokens; do not share them.
4. Release APKs are built by CI and signed with a fixed release certificate (certificate SHA-256: `0e88d3fb8c05dd12d833de7bbf6a67b5dbf1febf6cf10bd5e910ae5f80ad70cf`); the release package has not yet completed installation and interaction acceptance testing on physical devices/emulators. See the [Release notes](https://github.com/zs1621/PasteSpan/releases/tag/android-v0.2.1-beta.1) for details.

## Usage

- On desktop, press **Control + backtick (`)** to open or hide clipboard history. Use the arrow keys to select an entry, press Enter to paste it back, and press Esc to collapse. `Ctrl+P` (`Cmd+P` on macOS) pins/unpins, `Delete` deletes the selected item, and `Ctrl/Cmd+1…9` quickly pastes the corresponding visible row. The history list scrolls in its own scrollable area and does not cover the bottom status line.
- Automatic paste-back on macOS requires allowing PasteSpan in System Settings → Privacy & Security → Accessibility. On Windows, paste-back first verifies the original window's focus and simulated key injection; if the original window has closed, focus has not been restored, the target window has higher privileges, or the system blocks input, the text is left on the clipboard and the app prompts you to press `Ctrl+V` manually.
- Search supports Unicode and can filter by source app, device, and pinned status. History entries can be pinned, deleted, or cleared. The Windows tray menu can pause/resume sync or quit.
- On Android, enter keywords or `type:text`, `app:<substring>`, `device:<substring>`, `is:pinned` in the search box to filter history; tap an entry to copy it, and long-press to pin/unpin it. The top action bar provides **发送剪贴板** (Send clipboard), clear history, and pause/resume sync. Due to Android 10+ system restrictions, the app cannot actively read the clipboard in the background; it only collects automatically when PasteSpan is in the foreground or returns to the foreground, and you can also send manually via other apps' system Share or **发送剪贴板**. Text received from peers is still written to the clipboard and history in the background.

## Pairing and sync

- When unpaired, everything is recorded locally only; history search and paste work without a network connection.
- Supports a self-hosted relay and LAN direct connections; a self-hosted relay with HTTPS/WSS is recommended.
- The Windows portable build and macOS build do not embed pairing configuration: generate this device's pairing via the relay admin console. On Windows, place `pairing.toml` in `PasteSpanData\pairing.toml` (or the path specified with `--config`), or import a `pastespan://pair?...` pairing link or TOML text via **导入配对** in the history window (or `--pair-link "<link>"`); on macOS, place `pairing.toml` in `~/Library/Application Support/PasteSpan/pairing.toml`, then restart. Pairing links and files contain device tokens; never share them. Both Windows and macOS show each peer's status (confirmed, pending confirmation, handshaking, offline, public key mismatch); in v2 mode, "relay connected" is shown even when no peer is online.
- The Android build does not embed pairing configuration; you must import the pairing TOML or the `pastespan://pair?...` pairing link/QR code yourself in the app.
- v2 pairing supports 2–32 devices. On first pairing, the two devices display the same 16-digit verification code; compare it over a trusted channel, then confirm on each device separately. After confirmation, the peer's public key is pinned and verified automatically on reconnect. If the public key changes, sync with that device is blocked and `KeyMismatch` is shown; you can choose "remove old public key and re-pair" in the history window or the corresponding Android action, then verify again. Re-importing pairing for the same room (including token rotation) keeps the public keys of peers still in the peer list; only switching rooms clears old public keys.
- The relay does not provide offline message storage: messages are not queued when the receiving device is offline. There is no plaintext fallback; do not share pairing files, tokens, or device private keys.
- Pause sync before handling sensitive content such as passwords or verification codes; system sensitivity flags and source filtering cannot identify all private content.

## Data and privacy

- Local history is stored in plaintext in each device's data directory; by default it keeps the latest 10,000 entries for up to 90 days (pinned entries are exempt from cleanup). Pause recording before copying sensitive content; desktop users need to protect their local account and device.
- The local device private key and pinned peer public keys are protected by the system keystore: macOS uses Keychain, Windows uses DPAPI (bound to the current Windows user; it cannot be reused directly after switching users or machines), and Android uses Android Keystore (AES-256-GCM). On Windows, `history.sqlite3`, `settings.json`, and `pairing.toml` (including local access tokens) are in `PasteSpanData` or the fallback `%LOCALAPPDATA%\PasteSpan` and are stored in plaintext locally; on Android, the SQLite history and pairing file are in the app's private directory and stored in plaintext.
- The relay only transparently forwards binary WebSocket frames and does not record clipboard payloads or access tokens; stuck connections, oversized frames, and abnormal rates are rate-limited or closed.
- macOS and Android currently sync only plain text (UTF-8); Windows syncs text and, only when explicitly enabled, PNG images (4 MiB / 8192 px side / 16 MP per image; no OCR search; no offline image queue). Files, rich text, and other formats are not yet supported. Image and thumbnail files are stored locally in plaintext like history.

## Feedback

Please provide your OS version, device model, app version, and reproduction steps in [Issues](https://github.com/zs1621/PasteSpan/issues). For Android feedback, include the device model, Android version, and version number 0.2.1; for Windows feedback, include the Windows version and version number 0.1.0 Beta 2.

Please do not upload raw clipboard contents, pairing files, access tokens, local history databases, or device key files (on Windows: `identity.dpapi`, `peer_pin.dpapi`, and `history.sqlite3`). For sync connection issues, the error message and approximate time of occurrence are enough.
