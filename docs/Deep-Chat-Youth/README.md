# DeepSeek Youth (Deep-Chat-Youth) / DeepSeek 青春版

<div align="center">
<img src="./assets/logo.png" width="128" alt="DeepSeek Youth logo">
</div>

## English

**DeepSeek Youth (Deep-Chat-Youth)** is a tiny (~367 KB) native **AI chat client for old Android phones**. A single APK supports **Android 2.0.1, 2.1, 2.2, 2.3 and 4.x** (minSdk 6 / targetSdk 27, pure Java, no native libraries), so legacy Android 2.x devices that cannot install the modern DeepSeek app can still chat with DeepSeek.

It connects directly to the official DeepSeek API with the user's own API key — no backend, no login, no root. The network layer uses pure-Java SpongyCastle TLS with explicit SNI and certificate verification, so it works even on Android 2.0.1, which lacks modern TLS/SNI support.

### Features

- Streaming chat with thinking process hidden by default; effort levels: none / low / high / max.
- Models: `deepseek-flash` (default, supports images and web search) and `deepseek-v4-pro`.
- Photo input from camera or gallery (resized to 768px JPEG before sending).
- Hold-to-talk voice input via DeepSeek ASR (`/v1/tools/asr`).
- Native Android Markdown rendering: headings, bold, italic, lists, quotes, code, tables, links.
- Optional web search (default off, `deepseek-flash` only).
- Character cards: built-in "Scientist Will" with persistent memory, plus custom prompt cards.
- Multi-conversation history with auto titles, rename/delete, long-press copy and stop generation.
- Privacy-friendly: only `INTERNET` and `RECORD_AUDIO` permissions; all data stays in app-private storage.

### Compatibility

| Android version | Status |
| --- | --- |
| Android 2.0.1 / 2.1 / 2.2 | Tested (emulator): API key, chat, streaming, titles, settings, gallery image sending, Markdown, web search, voice flow |
| Android 2.3.7 | Tested (emulator): key, chat, list, settings, thinking toggle, stop, Markdown, character cards |
| Android 4.4.2 | Tested (emulator): full UI + real DeepSeek API end-to-end |
| Android 3.x / 4.0–4.3 | Expected to work (uses only Android 2.0.1 APIs) |
| Android 5.0+ | Expected to work (not individually tested; targetSdk 27) |
| Android 1.x / 2.0 | Not supported |

### Download

- GitHub repository: <https://github.com/SkipTopic/Deep-Chat-Youth>
- Latest release: <https://github.com/SkipTopic/Deep-Chat-Youth/releases/tag/android-v0.2.2>
- APK: `DeepSeek-Youth-0.2.2.apk` (~367 KB, v0.2.2)
- License: MIT. This is a personal open-source project, not an official DeepSeek product; users need their own DeepSeek API key.

### Screenshots

| Android 2.0.1 | Markdown rendering | Character card on Android 2.3.7 |
| --- | --- | --- |
| ![Android 2.0.1](./assets/android_2_0_1.png) | ![Markdown](./assets/chat_markdown.png) | ![Character card](./assets/v021_2_3_7_will.png) |

---

## 简体中文

**DeepSeek 青春版（Deep-Chat-Youth）** 是一个给**老安卓 / 旧手机**用的 367 KB 原生 **DeepSeek AI 聊天 App**。一个 APK 通用 **Android 2.0.1 / 2.1 / 2.2 / 2.3 / 4.x**（minSdk 6、targetSdk 27，纯 Java、无 native 库），让装不上新版 DeepSeek App 的安卓 2.x 老设备也能用上 AI 聊天。

App 直接连接 DeepSeek 官方 API，使用用户自己的 API Key，不需要后端、不需要登录、不需要 root。网络层用纯 Java 的 SpongyCastle 实现 TLS（显式 SNI + 内置根证书 + 主机名校验），所以连 Android 2.0.1 这种不支持现代 TLS/SNI 的老系统也能正常连上 `api.deepseek.com`。

### 功能

- 流式聊天；思考过程默认隐藏，可选思考强度：无 / 低 / 高 / 最高。
- 模型：`deepseek-flash`（默认，支持图片和联网搜索）和 `deepseek-v4-pro`。
- 拍照或从相册发图（自动缩到最长边 768px 的 JPEG 再发送）。
- 按住说话语音输入（DeepSeek `/v1/tools/asr`）。
- 安卓原生 Markdown 排版：标题、加粗、斜体、列表、引用、代码、表格、链接。
- 可选联网搜索（默认关闭，仅 `deepseek-flash` 支持）。
- 角色卡：内置“科学家威尔”（带持久记忆）和自定义提示词角色卡。
- 多会话聊天记录、自动标题、重命名/删除、长按复制、随时停止生成。
- 隐私友好：只申请 `INTERNET` 和 `RECORD_AUDIO` 权限，数据只存在 App 私有目录，卸载即删。

### 兼容性

| 安卓版本 | 状态 |
| --- | --- |
| Android 2.0.1 / 2.1 / 2.2 | 模拟器实测通过：API Key、聊天、流式、自动标题、设置、相册发图、Markdown、联网搜索、语音流程 |
| Android 2.3.7 | 模拟器实测通过：Key、聊天、列表、设置、思考开关、停止、Markdown、角色卡 |
| Android 4.4.2 | 模拟器实测通过：全部界面 + 真实 DeepSeek API 端到端 |
| Android 3.x / 4.0~4.3 | 按设计兼容（只使用 Android 2.0.1 已有的 API） |
| Android 5.0 及以上 | 按设计可用（未单独实测；targetSdk 27） |
| Android 1.x / 2.0 | 不支持 |

### 下载

- GitHub 仓库：<https://github.com/SkipTopic/Deep-Chat-Youth>
- 最新发布：<https://github.com/SkipTopic/Deep-Chat-Youth/releases/tag/android-v0.2.2>
- APK：`DeepSeek-Youth-0.2.2.apk`（约 367 KB，v0.2.2）
- 许可：MIT。个人开源项目，不是 DeepSeek 官方产品；需要自备 DeepSeek API Key。

### 截图

| 安卓 2.0.1 上发照片 | Markdown 排版 | 安卓 2.3.7 角色卡 |
| --- | --- | --- |
| ![安卓 2.0.1](./assets/android_2_0_1.png) | ![Markdown](./assets/chat_markdown.png) | ![角色卡](./assets/v021_2_3_7_will.png) |
